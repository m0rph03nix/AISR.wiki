# TP3 - Simulation Gazebo Harmonic (~4h)

Une erreur sur le vrai robot peut coûter très cher : on valide d'abord le comportement en simulation.

L'objectif est de faire rouler le robot dans le simulateur Gazebo. Les contrôleurs sont les mêmes qu'au TP2 : seul le bloc `ros2_control` de l'URDF change, car les roues et les capteurs sont maintenant simulés par Gazebo.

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

Différence avec le TP2 : le `controller_manager` tourne à l'intérieur de Gazebo. Il n'y a plus de nœud `ros2_control_node`.

---

## Tâches ✏️

### 1. Bloc ros2_control_gazebo.urdf.xacro

💻 Dans le paquet `simplebot_description`, créer `urdf/ros2_control_gazebo.urdf.xacro`, à côté du fichier mockup :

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

Chaque Sharp est simulé par un lidar à un seul rayon, de 2 à 15 cm, avec un peu de bruit. Les roues adhèrent au sol, la roulette glisse.

### 2. Déclarer les nouvelles dépendances

💻 Dans `simplebot_bringup` :

```xml
<exec_depend>rangingrob_hardware</exec_depend>
<exec_depend>gz_ros2_control</exec_depend>
<exec_depend>ros_gz_sim</exec_depend>
<exec_depend>ros_gz_bridge</exec_depend>
```

💻 Ajouter `worlds` à l'installation :

```cmake
install(DIRECTORY config launch rviz worlds
  DESTINATION share/${PROJECT_NAME}
)
```

### 3. Monde Gazebo (simplebot_world.sdf)

💻 Dans `simplebot_bringup`, créer le dossier `worlds/` et le fichier `worlds/simplebot_world.sdf`.

**a) Le monde de base.** Il contient la physique, les plugins, une lumière et un sol :

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="simplebot_world">
    <physics name="1ms" type="ignored">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
    </physics>

    <!-- Plugin requis pour gpu_lidar : sans lui, les capteurs ne mesurent rien -->
    <plugin filename="gz-sim-sensors-system" name="gz::sim::systems::Sensors">
      <render_engine>ogre2</render_engine>
    </plugin>
    <plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
    <plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
    <plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>

    <light type="directional" name="sun">
      <pose>0 0 10 0 0 0</pose>
      <diffuse>0.8 0.8 0.8 1</diffuse>
      <direction>-0.5 0.1 -0.9</direction>
    </light>

    <model name="ground">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry><plane><normal>0 0 1</normal><size>10 10</size></plane></geometry>
        </collision>
        <visual name="visual">
          <geometry><plane><normal>0 0 1</normal><size>10 10</size></plane></geometry>
          <material><ambient>0.6 0.6 0.6 1</ambient><diffuse>0.6 0.6 0.6 1</diffuse></material>
        </visual>
      </link>
    </model>

    <!-- Obstacles : à ajouter ici -->

  </world>
</sdf>
```

**b) Des obstacles devant les capteurs.** On place un cube de 5 cm devant chaque capteur, dans son
axe, pour vérifier les mesures. Pour calculer leur position :
- le robot apparaît à l'origine du monde, tourné vers +x ;
- les capteurs sont à 6,5 cm du sol (3,5 cm pour `base_link`, plus 3 cm), et leur position dans
  `base_link` est dans le [tableau du TP1](TP1_description) (section 5) ;
- le rayon touche la **face** du cube. Le centre du cube, que donne `<pose>`, est donc 2,5 cm plus
  loin sur l'axe du capteur ;
- chaque cube est tourné du même angle que son capteur : sa face est perpendiculaire au rayon.

💻 Les deux premiers obstacles sont fournis, à ajouter dans le monde :

```xml
<!-- 10 cm devant sharp_center : face en x = 0.10 + 0.10 = 0.20, centre en x = 0.225 -->
<model name="obstacle_center">
  <static>true</static>
  <pose>0.225 0 0.05 0 0 0</pose>
  <link name="link">
    <collision name="collision">
      <geometry><box><size>0.05 0.05 0.10</size></box></geometry>
    </collision>
    <visual name="visual">
      <geometry><box><size>0.05 0.05 0.10</size></box></geometry>
      <material><ambient>1 0 0 1</ambient><diffuse>1 0 0 1</diffuse></material>
    </visual>
  </link>
</model>

<!-- 8 cm devant sharp_left, à 60° : centre à 0.08 + 0.025 = 0.105 m du capteur
     x = 0.10 + 0.105 cos(60°) = 0.1525   y = 0.07 + 0.105 sin(60°) = 0.1609 -->
<model name="obstacle_left">
  <static>true</static>
  <pose>0.1525 0.1609 0.05 0 0 1.0472</pose>
  <link name="link">
    <collision name="collision">
      <geometry><box><size>0.05 0.05 0.10</size></box></geometry>
    </collision>
    <visual name="visual">
      <geometry><box><size>0.05 0.05 0.10</size></box></geometry>
      <material><ambient>0 0.6 0 1</ambient><diffuse>0 0.6 0 1</diffuse></material>
    </visual>
  </link>
</model>
```

💻 Ajouter vous-même `obstacle_right`, en bleu, à 8 cm devant `sharp_right`.

![Trois obstacles devant les capteurs, dans Gazebo](img/tp3_gazebo.png)

📝 Une fois la simulation lancée (section 5), vérifier que chaque capteur mesure la distance prévue.

### 4. Launch file Gazebo

💻 Dans `simplebot_bringup`, créer `launch/gazebo.launch.py` :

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
                                  PathJoinSubstitution, PythonExpression)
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

    # gui:=false lance Gazebo sans fenêtre (-s), pour les PC peu puissants
    gz_options = PythonExpression(["'-r ' if '", LaunchConfiguration("gui"), "' == 'true' else '-s -r '"])

    gz_sim = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(PathJoinSubstitution([
            FindPackageShare("ros_gz_sim"), "launch", "gz_sim.launch.py"
        ])),
        launch_arguments={"gz_args": [gz_options, LaunchConfiguration("world")]}.items(),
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
        DeclareLaunchArgument("gui", default_value="true"),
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

Ce launch démarre Gazebo, publie le modèle, crée le robot dans la simulation, puis active les contrôleurs. Le pont `ros_gz_bridge` transmet à ROS l'horloge de Gazebo et les mesures des capteurs. Tous les nœuds suivent l'horloge de Gazebo : c'est le rôle de `use_sim_time`.

### 5. Compiler et tester

💻 Compiler et lancer :

```bash
cd ~/student_ws
colcon build --packages-select simplebot_description simplebot_bringup rangingrob_hardware
source install/setup.bash
ros2 launch simplebot_bringup gazebo.launch.py
```

Si Gazebo ne démarre pas sur un portable à deux cartes graphiques (NVIDIA et Intel), ajouter `force_mesa_egl:=true`.
Sur un PC peu puissant, `gui:=false` lance Gazebo sans sa fenêtre : la simulation tourne, et le robot
se suit dans RViz.

💻 Vérifier que les contrôleurs sont actifs :

```bash
ros2 control list_controllers
# attendu : joint_state_broadcaster [active]
#           diff_drive_controller   [active]
#           range_sensor_broadcaster_left/right/center [active]
```

💻 Tester la locomotion :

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

💻 Vérifier les capteurs :

```bash
ros2 topic echo /range_sensor_broadcaster_left/range
gz topic --echo --topic /sharp_left_gz   # depuis Gazebo directement
```

📝 Faire reculer le robot pour l'éloigner du cube rouge : reprendre la commande « Avancer tout droit » avec `x: -0.1`. Observer `/range_sensor_broadcaster_center/range` pendant qu'il recule. Que finit-il par se passer sur la valeur affichée ? Pourquoi ?

📝 Faire avancer le robot tout droit jusqu'à ce qu'il touche le cube rouge, et laisser la commande tourner : les roues continuent de pousser contre l'obstacle. Que mesure le capteur central ? Que devient l'odométrie, alors que le robot ne bouge plus ?

📝 Faire faire un tour complet au robot et comparer l'angle de l'odométrie à celui de Gazebo. Remplacer la collision sphérique des roues par un cylindre et recommencer : que constatez-vous ?

📝 Comparer `ros2 control list_hardware_interfaces` avec celle du TP2 Qu'est-ce qui change ?

📝 Mettre la simulation en pause dans Gazebo. Que deviennent les contrôleurs et l'odométrie ? Pourquoi ?
