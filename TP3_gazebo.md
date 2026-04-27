# TP3 - Simulation Gazebo Harmonic (~3h)

L'objectif est d'integrer le robot dans Gazebo Harmonic via `gz_ros2_control`.
Les controleurs `ros2_control` des capteurs et des roues sont identiques au mode mockup :
seul le hardware interface change.

---

## Architecture Gazebo pour simplebot

```
gz_ros2_control (Controller Manager integre dans Gazebo)
  |
  ├── GazeboSimSystem (roues)
  |     joints left_wheel / right_wheel
  |     -> joint_state_broadcaster -> /joint_states -> robot_state_publisher (RViz)
  |     -> diff_drive_controller  -> /diff_drive_controller/odom
  |
  └── GazeboSharpSimSystem (x3)
        souscrit /sharp_left_gz, /sharp_right_gz, /sharp_center_gz
        -> state interface sharp_*/range
        -> range_sensor_broadcaster_* -> /range_sensor_broadcaster_*/range

ros_gz_bridge :
  /clock (Gazebo -> ROS)
  /sharp_*_gz (Gazebo -> ROS, LaserScan) remappes vers /sharp_*

Locomotion : /diff_drive_controller/cmd_vel  (geometry_msgs/TwistStamped)
Odometrie  : /diff_drive_controller/odom
```

💡 Avec `gz_ros2_control`, le Controller Manager est embarque dans le processus Gazebo.
Il n'y a **pas** de noeud `ros2_control_node` separe. Toutes les interfaces hardware
(roues et capteurs) passent par `gz_ros2_control::GazeboSimSystemInterface`.

⚠️ `gz_ros2_control` exige que tous les plugins hardware implementent
`gz_ros2_control::GazeboSimSystemInterface`. Le plugin `GazeboSharpHardwareInterface`
(qui derive de `hardware_interface::SensorInterface`) est **incompatible** avec cette
architecture. Le plugin `GazeboSharpSimSystem` (derive de `GazeboSimSystemInterface`)
est utilise a sa place.

⚠️ En ROS2 Jazzy, `diff_drive_controller` utilise **toujours** `geometry_msgs/TwistStamped`
pour `cmd_vel`. Le parametre `use_stamped_vel` a ete supprime.

---

## Taches ✏️

### 1. Bloc ros2_control_gazebo.urdf.xacro

Creer `urdf/ros2_control_gazebo.urdf.xacro`. Ce fichier contient trois parties :

**a) Plugin gz_ros2_control** (remplace le plugin DiffDrive natif de Gazebo) :

```xml
<ros2_control name="GazeboSystem" type="system">
  <hardware>
    <plugin>gz_ros2_control/GazeboSimSystem</plugin>
  </hardware>
  <!-- Roues gauche et droite -->
  <joint name="left_wheel_joint">
    <command_interface name="velocity"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
  </joint>
  <joint name="right_wheel_joint">
    <command_interface name="velocity"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
  </joint>
</ros2_control>
```

**b) Blocs ros2_control pour les trois capteurs** (type `"system"`, pas `"sensor"`) :

```xml
<ros2_control name="SharpLeft" type="system">
  <hardware>
    <plugin>rangingrob_hardware/GazeboSharpSimSystem</plugin>
    <param name="lidar_topic">/sharp_left</param>
  </hardware>
  <sensor name="sharp_left">
    <state_interface name="range"/>
  </sensor>
</ros2_control>
```

Repeter pour `SharpRight` (`/sharp_right`) et `SharpCenter` (`/sharp_center`).

💡 Le type `"system"` (et non `"sensor"`) est impose par `GazeboSimSystemInterface`,
qui etend `SystemInterface`. Cela n'empeche pas d'utiliser un `sensor` a l'interieur.

**c) Capteurs gpu_lidar dans les frames Gazebo** :

```xml
<gazebo reference="sharp_left_frame">
  <sensor name="sharp_left_sensor" type="gpu_lidar">
    <topic>/sharp_left_gz</topic>
    <always_on>true</always_on>
    <update_rate>50</update_rate>
    <lidar>
      <scan>
        <horizontal>
          <samples>1</samples>
          <min_angle>0.0</min_angle>
          <max_angle>0.0</max_angle>
        </horizontal>
      </scan>
      <range><min>0.02</min><max>0.15</max></range>
    </lidar>
  </sensor>
</gazebo>
```

⚠️ Le type `lidar` (CPU) n'existe pas dans gz-sim 8. **Toujours utiliser `gpu_lidar`.**
Sans le plugin `gz-sim-sensors-system` dans le monde SDF, le topic existe mais ne publie rien.

### 2. Ajouter les materiaux Gazebo

URDF et Gazebo ont des systemes de materiaux distincts.
Les couleurs definies dans `<material>` URDF ne sont **pas prises en compte** par Gazebo.
Ajouter dans `ros2_control_gazebo.urdf.xacro` :

```xml
<gazebo reference="base_link">
  <material>
    <ambient>0.75 0.75 0.75 1</ambient>
    <diffuse>0.75 0.75 0.75 1</diffuse>
  </material>
</gazebo>
<gazebo reference="left_wheel">
  <surface>
    <friction><ode><mu>0.8</mu><mu2>0.8</mu2></ode></friction>
  </surface>
</gazebo>
```

💡 Le coefficient de friction de la roulette doit etre faible (mu=0.01) pour qu'elle
glisse librement. Une friction trop elevee fait "tomber" le robot.

### 3. Monde Gazebo (simplebot_world.sdf)

Creer `worlds/simplebot_world.sdf`. Points cles :

```xml
<!-- Plugin requis pour gpu_lidar -->
<plugin filename="gz-sim-sensors-system" name="gz::sim::systems::Sensors">
  <render_engine>ogre2</render_engine>
</plugin>
<plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
<plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
<plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
<!-- Plugin requis pour gz_ros2_control -->
<plugin filename="gz-sim-ros2-control-system"
        name="gz_ros2_control::GazeboSimROS2ControlPlugin">
  <parameters>/path/to/controllers.yaml</parameters>
</plugin>
```

💡 Le chemin vers `controllers.yaml` est passe ici **ou** via le parametre `ros2_control_config_file`
dans le launch file. Voir la tache suivante pour la methode recommandee.

Placer trois obstacles colores a environ 10 cm devant chaque capteur.
Les capteurs gauche et droit sont en diagonale a 45 deg :
(0.707, +0.707) pour le gauche, (0.707, -0.707) pour le droit, (1, 0) pour le centre.

⚠️ Ne pas mettre de section `<gui>` dans le SDF. Sur les machines Optimus (NVIDIA + Intel),
MinimalScene avec ogre2 provoque un ecran blanc. Laisser Gazebo utiliser sa config GUI par defaut.

### 4. Launch file Gazebo

Creer `launch/gazebo.launch.py`. Differences avec `mockup.launch.py` :

**a) Variables d'environnement** (a mettre en premier dans LaunchDescription) :

```python
# Mesh du robot (package://) : Gazebo cherche dans GZ_SIM_RESOURCE_PATH
gz_resource_path = os.path.dirname(get_package_share_directory("rangingrob_description"))
SetEnvironmentVariable("GZ_SIM_RESOURCE_PATH", gz_resource_path),

# Fix EGL sur portables Optimus (NVIDIA + Intel via Mesa)
SetEnvironmentVariable(
    "__EGL_VENDOR_LIBRARY_FILENAMES",
    "/usr/share/glvnd/egl_vendor.d/50_mesa.json",
),
```

**b) Lancement Gazebo** :

```python
gz_sim = IncludeLaunchDescription(
    PythonLaunchDescriptionSource([...FindPackageShare("ros_gz_sim")..., "gz_sim.launch.py"]),
    launch_arguments={"gz_args": ["-r ", world_sdf]}.items(),
)

# Attendre que Gazebo soit pret avant de spawner le robot
TimerAction(period=3.0, actions=[spawn_robot])
```

**c) Bridge ROS-Gazebo** (minimal — pas de cmd_vel ni odom ni joint_states) :

```python
gz_bridge = Node(
    package="ros_gz_bridge",
    executable="parameter_bridge",
    arguments=[
        "/clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock",
        "/sharp_left_gz@sensor_msgs/msg/LaserScan[gz.msgs.LaserScan",
        "/sharp_right_gz@sensor_msgs/msg/LaserScan[gz.msgs.LaserScan",
        "/sharp_center_gz@sensor_msgs/msg/LaserScan[gz.msgs.LaserScan",
    ],
    remappings=[
        ("/sharp_left_gz",   "/sharp_left"),
        ("/sharp_right_gz",  "/sharp_right"),
        ("/sharp_center_gz", "/sharp_center"),
    ],
)
```

💡 La syntaxe `[` indique une direction Gazebo -> ROS.
`cmd_vel`, `odom` et `joint_states` ne passent **pas** par le bridge : ils sont
publies directement par `ros2_control` (diff_drive_controller et joint_state_broadcaster).

**d) Spawners des controllers** (sans `controller_manager` externe) :

Le CM est embarque dans Gazebo. On attend qu'il soit pret avec un `TimerAction` :

```python
def spawner(name):
    return Node(
        package="controller_manager",
        executable="spawner",
        arguments=[name, "--param-file", controllers_yaml],
        output="screen",
    )

spawn_controllers = TimerAction(
    period=8.0,
    actions=[
        spawner("joint_state_broadcaster"),
        spawner("diff_drive_controller"),
        spawner("range_sensor_broadcaster_left"),
        spawner("range_sensor_broadcaster_right"),
        spawner("range_sensor_broadcaster_center"),
    ],
)
```

⚠️ Pas de `RegisterEventHandler(OnProcessStart(...))` ici : le CM n'est pas un noeud ROS
independant mais un composant interne de Gazebo. On utilise un `TimerAction` a la place.

### 5. Compiler et tester

```bash
colcon build --packages-select simplebot_description simplebot_bringup rangingrob_hardware
source install/setup.bash
ros2 launch simplebot_bringup gazebo.launch.py
```

Verifier que les controllers sont actifs :

```bash
ros2 control list_controllers
# attendu : joint_state_broadcaster [active]
#           diff_drive_controller   [active]
#           range_sensor_broadcaster_left/right/center [active]
```

Tester la locomotion :

```bash
# Avancer tout droit
ros2 topic pub /diff_drive_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: 'base_link'}, twist: {linear: {x: 0.1}}}"

# Tourner sur place
ros2 topic pub /diff_drive_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: 'base_link'}, twist: {angular: {z: 0.5}}}"
```

Verifier les capteurs :

```bash
ros2 topic echo /range_sensor_broadcaster_left/range
gz topic --echo --topic /sharp_left_gz   # depuis Gazebo directement
```

📝 Deplacer le robot dans Gazebo pour faire varier la distance aux obstacles.
Quand le robot s'eloigne, que se passe-t-il sur la valeur affichee ? Pourquoi ?

📝 Comparer `ros2 control list_hardware_interfaces` entre le mode mockup et le mode Gazebo.
Qu'est-ce qui change ? Qu'est-ce qui reste identique du cote des controllers ?

📝 Dans le mode mockup, le `controller_manager` est un noeud ROS independant.
Dans le mode Gazebo avec `gz_ros2_control`, il est embarque dans Gazebo.
Quelle est la consequence sur la synchronisation entre la simulation et les controllers ?
