# TP3 - Simulation Gazebo Harmonic (~4h)

Une erreur sur le vrai robot coûte cher : on valide d'abord le comportement en simulation.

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

Créer `urdf/ros2_control_gazebo.urdf.xacro` :

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <!-- a) Plugin : charge le controller_manager dans le processus Gazebo -->
  <gazebo>
    <plugin filename="gz_ros2_control-system"
            name="gz_ros2_control::GazeboSimROS2ControlPlugin">
      <parameters>$(find simplebot_bringup)/config/controllers.yaml</parameters>
    </plugin>
  </gazebo>

  <!-- b) Roues -->
  <ros2_control name="GazeboSystem" type="system">
    <hardware>
      <plugin>gz_ros2_control/GazeboSimSystem</plugin>
    </hardware>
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

  <!-- c) Un bloc ros2_control et un gpu_lidar par capteur -->
  <xacro:macro name="sharp_gazebo" params="name component">
    <ros2_control name="${component}" type="system">
      <hardware>
        <plugin>rangingrob_hardware/GazeboSharpSimSystem</plugin>
        <param name="lidar_topic">/${name}</param>
      </hardware>
      <sensor name="${name}">
        <state_interface name="range"/>
      </sensor>
    </ros2_control>

    <gazebo reference="${name}_frame">
      <sensor name="${name}_sensor" type="gpu_lidar">
        <topic>/${name}_gz</topic>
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
          <noise><type>gaussian</type><mean>0.0</mean><stddev>0.003</stddev></noise>
        </lidar>
      </sensor>
    </gazebo>
  </xacro:macro>

  <xacro:sharp_gazebo name="sharp_left" component="SharpLeft"/>
  <xacro:sharp_gazebo name="sharp_right" component="SharpRight"/>
  <xacro:sharp_gazebo name="sharp_center" component="SharpCenter"/>

  <!-- d) Friction : forte sur les roues, faible sur la roulette -->
  <gazebo reference="left_wheel"><mu1>0.8</mu1><mu2>0.8</mu2></gazebo>
  <gazebo reference="right_wheel"><mu1>0.8</mu1><mu2>0.8</mu2></gazebo>
  <gazebo reference="caster_link"><mu1>0.01</mu1><mu2>0.01</mu2></gazebo>

</robot>
```

💡 Le type `"system"` (et non `"sensor"`) est imposé par `GazeboSimSystemInterface`,
qui étend `SystemInterface`. Cela n'empêche pas d'utiliser un `sensor` à l'intérieur.

⚠️ Le type `lidar` (CPU) n'existe pas dans gz-sim 8. **Toujours utiliser `gpu_lidar`.**
Sans le plugin `gz-sim-sensors-system` dans le monde SDF, le topic existe mais ne publie rien.

⚠️ Pour Gazebo, la friction s'écrit `<mu1>` et `<mu2>` directement sous `<gazebo reference>`.
Un bloc `<surface>` à cet endroit est ignoré par la physique : le vérifier avec `gz sdf -p`.

### 2. Déclarer les nouvelles dépendances

Dans `simplebot_bringup` :

```xml
<exec_depend>rangingrob_hardware</exec_depend>
<exec_depend>gz_ros2_control</exec_depend>
<exec_depend>ros_gz_sim</exec_depend>
<exec_depend>ros_gz_bridge</exec_depend>
```

Ajouter `worlds` à l'installation :

```cmake
install(DIRECTORY config launch rviz worlds
  DESTINATION share/${PROJECT_NAME}
)
```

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
```

Placer trois obstacles colorés à environ 10 cm devant chaque capteur.
Les capteurs latéraux sont orientés à ±60 degrés :
(0.5, +0.866) pour le gauche, (0.5, -0.866) pour le droit, (1, 0) pour le centre.

⚠️ Ne pas mettre de section `<gui>` dans le SDF. Sur les machines Optimus (NVIDIA + Intel),
MinimalScene avec ogre2 provoque un écran blanc. Laisser Gazebo utiliser sa config GUI par défaut.

### 4. Launch file Gazebo

Créer `launch/gazebo.launch.py` :

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import (AppendEnvironmentVariable, DeclareLaunchArgument,
                            IncludeLaunchDescription, RegisterEventHandler,
                            SetEnvironmentVariable)
from launch.conditions import IfCondition
from launch.event_handlers import OnProcessExit
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import (Command, FindExecutable, LaunchConfiguration,
                                  PathJoinSubstitution)
from launch_ros.actions import Node
from launch_ros.parameter_descriptions import ParameterValue
from launch_ros.substitutions import FindPackageShare


def generate_launch_description():
    pkg_bringup = get_package_share_directory("simplebot_bringup")
    controllers_yaml = os.path.join(pkg_bringup, "config", "controllers.yaml")
    # Gazebo cherche les mesh package:// dans GZ_SIM_RESOURCE_PATH
    gz_resource_path = os.path.dirname(get_package_share_directory("rangingrob_description"))

    robot_description_content = Command([
        FindExecutable(name="xacro"), " ",
        PathJoinSubstitution([
            FindPackageShare("simplebot_description"), "urdf", "simplebot.urdf.xacro"
        ]),
        " hardware_type:=gazebo",
    ])

    gz_sim = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(PathJoinSubstitution([
            FindPackageShare("ros_gz_sim"), "launch", "gz_sim.launch.py"
        ])),
        launch_arguments={"gz_args": ["-r ", LaunchConfiguration("world")]}.items(),
    )

    robot_state_publisher = Node(
        package="robot_state_publisher",
        executable="robot_state_publisher",
        parameters=[{
            "robot_description": ParameterValue(robot_description_content, value_type=str),
            "use_sim_time": True,
        }],
        output="screen",
    )

    spawn_robot = Node(
        package="ros_gz_sim",
        executable="create",
        arguments=["-topic", "/robot_description", "-name", "simplebot", "-z", "0.01"],
        output="screen",
    )

    # "[" indique la direction Gazebo -> ROS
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
            ("/sharp_left_gz", "/sharp_left"),
            ("/sharp_right_gz", "/sharp_right"),
            ("/sharp_center_gz", "/sharp_center"),
        ],
        output="screen",
    )

    spawner = Node(
        package="controller_manager",
        executable="spawner",
        arguments=[
            "joint_state_broadcaster",
            "diff_drive_controller",
            "range_sensor_broadcaster_left",
            "range_sensor_broadcaster_right",
            "range_sensor_broadcaster_center",
            "--param-file", controllers_yaml,
        ],
        output="screen",
    )

    rviz = Node(
        package="rviz2",
        executable="rviz2",
        arguments=["-d", os.path.join(pkg_bringup, "rviz", "simplebot.rviz")],
        parameters=[{"use_sim_time": True}],
        condition=IfCondition(LaunchConfiguration("rviz")),
        output="screen",
    )

    return LaunchDescription([
        DeclareLaunchArgument(
            "world", default_value=os.path.join(pkg_bringup, "worlds", "simplebot_world.sdf")),
        DeclareLaunchArgument("rviz", default_value="true"),
        DeclareLaunchArgument(
            "force_mesa_egl", default_value="false",
            description="true sur les portables Optimus si Gazebo ne démarre pas"),
        AppendEnvironmentVariable("GZ_SIM_RESOURCE_PATH", gz_resource_path),
        SetEnvironmentVariable(
            "__EGL_VENDOR_LIBRARY_FILENAMES",
            "/usr/share/glvnd/egl_vendor.d/50_mesa.json",
            condition=IfCondition(LaunchConfiguration("force_mesa_egl")),
        ),
        gz_sim,
        robot_state_publisher,
        gz_bridge,
        spawn_robot,
        # Les contrôleurs ont besoin du robot : on les charge quand il est créé
        RegisterEventHandler(OnProcessExit(target_action=spawn_robot, on_exit=[spawner])),
        rviz,
    ])
```

💡 Dans le bridge, `cmd_vel`, `odom` et `joint_states` n'apparaissent pas : ils sont publiés
directement par `ros2_control`.

⚠️ Toute la chaîne doit suivre l'horloge de Gazebo. `use_sim_time` est activé automatiquement
pour le `controller_manager` embarqué, mais il faut le demander pour `robot_state_publisher` et
RViz, sinon les TF sont datées différemment.

### 5. Compiler et tester

```bash
cd ~/student_ws
colcon build --packages-select simplebot_description simplebot_bringup rangingrob_hardware
source install/setup.bash
ros2 launch simplebot_bringup gazebo.launch.py
```

Si Gazebo ne démarre pas sur un portable Optimus, ajouter `force_mesa_egl:=true`.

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
ros2 topic pub -r 10 /diff_drive_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: 'base_link'}, twist: {linear: {x: 0.1}}}"

# Tourner sur place
ros2 topic pub -r 10 /diff_drive_controller/cmd_vel \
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

📝 Pousser le robot contre un obstacle et comparer `/sharp_center` à
`/range_sensor_broadcaster_center/range`. `gpu_lidar` renvoie `inf` sous `range_min` comme au-delà
de `range_max` : lire `gz_sharp_sim_system.cpp` et expliquer comment le plugin les distingue.
Que devient l'odométrie pendant ce temps, alors que le robot ne bouge plus ?

📝 Faire faire un tour complet au robot et comparer l'angle de l'odométrie à celui de Gazebo.
Remplacer la collision sphérique des roues par un cylindre et recommencer : que constatez-vous ?

📝 Comparer `ros2 control list_hardware_interfaces` entre le mode mockup et le mode Gazebo.
Qu'est-ce qui change ? Qu'est-ce qui reste identique du côté des contrôleurs ?

📝 Dans le mode mockup, le `controller_manager` est un nœud ROS indépendant.
Dans le mode Gazebo avec `gz_ros2_control`, il est embarqué dans Gazebo.
Quelle est la conséquence sur la synchronisation entre la simulation et les contrôleurs ?
