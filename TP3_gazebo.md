# TP3 - Simulation Gazebo Harmonic (~4h)

L'objectif est d'intégrer le robot dans Gazebo Harmonic via `gz_ros2_control`.
Les contrôleurs `ros2_control` des capteurs et des roues sont identiques au mode mockup :
seul le hardware interface change.

---

## Architecture Gazebo pour simplebot

```mermaid
flowchart LR
    CMD["/diff_drive_controller/cmd_vel\nTwistStamped"]

    subgraph GZ["Gazebo Harmonic"]
        LIDAR(["gpu_lidar ×3"])

        subgraph CM["gz_ros2_control — Controller Manager"]
            GSS["GazeboSimSystem\n(roues)"]
            GSHS["GazeboSharpSimSystem ×3\n(capteurs)"]
            DDC["diff_drive_controller"]
            JSB["joint_state_broadcaster"]
            RSB["RangeSensorBroadcaster ×3"]
        end
    end

    BRIDGE["ros_gz_bridge"]
    RSP["robot_state_publisher → RViz"]

    CMD --> DDC --> GSS
    GSS --> JSB --> RSP
    DDC --> ODOM["/diff_drive_controller/odom"]
    LIDAR --> BRIDGE --> GSHS --> RSB --> RANGE["/range_sensor_broadcaster_*/range"]
```

💡 Avec `gz_ros2_control`, le Controller Manager est embarqué dans le processus Gazebo.
Il n'y a **pas** de nœud `ros2_control_node` séparé. Toutes les interfaces hardware
(roues et capteurs) passent par `gz_ros2_control::GazeboSimSystemInterface`.

⚠️ `gz_ros2_control` exige que tous les plugins hardware implémentent
`gz_ros2_control::GazeboSimSystemInterface`. Le plugin `GazeboSharpHardwareInterface`
(qui dérive de `hardware_interface::SensorInterface`) est **incompatible** avec cette
architecture. Le plugin `GazeboSharpSimSystem` (dérivé de `GazeboSimSystemInterface`)
est utilisé à sa place.

⚠️ En ROS2 Jazzy, `diff_drive_controller` utilise **toujours** `geometry_msgs/TwistStamped`
pour `cmd_vel`. Le paramètre `use_stamped_vel` a été supprimé.

---

## Tâches ✏️

### 1. Bloc ros2_control_gazebo.urdf.xacro

Créer `urdf/ros2_control_gazebo.urdf.xacro`. Ce fichier contient trois parties :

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

Répéter pour `SharpRight` (`/sharp_right`) et `SharpCenter` (`/sharp_center`).

💡 Le type `"system"` (et non `"sensor"`) est imposé par `GazeboSimSystemInterface`,
qui étend `SystemInterface`. Cela n'empêche pas d'utiliser un `sensor` à l'intérieur.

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

### 2. Ajouter les matériaux Gazebo

URDF et Gazebo ont des systèmes de matériaux distincts.
Les couleurs définies dans `<material>` URDF ne sont **pas prises en compte** par Gazebo.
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

💡 Le coefficient de friction de la roulette doit être faible (mu=0.01) pour qu'elle
glisse librement. Une friction trop élevée fait "tomber" le robot.

### 3. Monde Gazebo (simplebot_world.sdf)

Créer `worlds/simplebot_world.sdf`. Points clés :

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

💡 Le chemin vers `controllers.yaml` est passé ici **ou** via le paramètre `ros2_control_config_file`
dans le launch file. Voir la tâche suivante pour la méthode recommandée.

Placer trois obstacles colorés à environ 10 cm devant chaque capteur.
Les capteurs gauche et droit sont en diagonale à 45 degrés :
(0.707, +0.707) pour le gauche, (0.707, -0.707) pour le droit, (1, 0) pour le centre.

⚠️ Ne pas mettre de section `<gui>` dans le SDF. Sur les machines Optimus (NVIDIA + Intel),
MinimalScene avec ogre2 provoque un écran blanc. Laisser Gazebo utiliser sa config GUI par défaut.

### 4. Launch file Gazebo

Créer `launch/gazebo.launch.py`. Différences avec `mockup.launch.py` :

**a) Variables d'environnement** (à mettre en premier dans LaunchDescription) :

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

# Attendre que Gazebo soit prêt avant de spawner le robot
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
publiés directement par `ros2_control` (diff_drive_controller et joint_state_broadcaster).

**d) Spawners des contrôleurs** (sans `controller_manager` externe) :

Le CM est embarqué dans Gazebo. On attend qu'il soit prêt avec un `TimerAction` :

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

⚠️ Pas de `RegisterEventHandler(OnProcessStart(...))` ici : le CM n'est pas un nœud ROS
indépendant mais un composant interne de Gazebo. On utilise un `TimerAction` à la place.

### 5. Compiler et tester

```bash
colcon build --packages-select simplebot_description simplebot_bringup rangingrob_hardware
source install/setup.bash
ros2 launch simplebot_bringup gazebo.launch.py
```

Vérifier que les contrôleurs sont actifs :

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

Vérifier les capteurs :

```bash
ros2 topic echo /range_sensor_broadcaster_left/range
gz topic --echo --topic /sharp_left_gz   # depuis Gazebo directement
```

📝 Déplacer le robot dans Gazebo pour faire varier la distance aux obstacles.
Quand le robot s'éloigne, que se passe-t-il sur la valeur affichée ? Pourquoi ?

📝 Comparer `ros2 control list_hardware_interfaces` entre le mode mockup et le mode Gazebo.
Qu'est-ce qui change ? Qu'est-ce qui reste identique du côté des contrôleurs ?

📝 Dans le mode mockup, le `controller_manager` est un nœud ROS indépendant.
Dans le mode Gazebo avec `gz_ros2_control`, il est embarqué dans Gazebo.
Quelle est la conséquence sur la synchronisation entre la simulation et les contrôleurs ?
