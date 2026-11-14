# TP2 - Mockup ros2_control (~2h)

Ce TP vous permet d'avancer sans robot, selon cette hypothèse que le matériel n'est pas disponible tout de suite (pas reçu ou ressource partagée) comme c'est le cas dans la plupart de vos PFE.

L'objectif est de faire tourner les contrôleurs du robot sans matériel ni simulateur. Le mockup est un faux matériel : vu des contrôleurs, il se comporte comme le vrai.

Avant de commencer : lire [Comprendre ros2_control](Help_ros2_control).

---

## Le principe du mockup

Le mockup s'appelle `mock_components/GenericSystem`. Il renvoie chaque commande telle quelle comme mesure : une consigne de vitesse de roue devient une vitesse mesurée. Pour les capteurs, il n'y a rien à mesurer : l'option `mock_sensor_commands` permet d'écrire leurs valeurs à la main.

```mermaid
flowchart LR
    PUB_VEL["ros2 topic pub\n/diff_drive_controller/cmd_vel\nTwistStamped"]
    PUB_S["ros2 topic pub\n/forward_command_controller/commands\nFloat64MultiArray"]

    subgraph CM["controller_manager"]
        DDC["diff_drive_controller"]
        FCC["ForwardCommandController"]
        JSB["joint_state_broadcaster"]
        RSB["RangeSensorBroadcaster ×3"]
    end

    subgraph GS["mock_components/GenericSystem"]
        subgraph CI["command interfaces"]
            WCI["wheel_joint/velocity ×2"]
            SCI["sharp_*/range ×3"]
        end
        M(["miroir\nmock_sensor_commands=true"])
        subgraph SI["state interfaces"]
            WSI["wheel_joint/velocity\nwheel_joint/position ×2"]
            SSI["sharp_*/range ×3"]
        end
        WCI & SCI --> M --> WSI & SSI
    end

    OUT_J["/joint_states"]
    OUT_R["/range_sensor_broadcaster_*/range"]

    PUB_VEL --> DDC --> WCI
    PUB_S   --> FCC --> SCI
    WSI --> JSB --> OUT_J
    SSI --> RSB --> OUT_R
```

---

## Tâches ✏️

### 1. Créer le bloc ros2_control mockup

💻 Remplacer le contenu de `urdf/ros2_control_mockup.urdf.xacro` :

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">
<ros2_control name="SimplebotMockup" type="system">
  <hardware>
    <plugin>mock_components/GenericSystem</plugin>
    <param name="mock_sensor_commands">true</param>
    <param name="calculate_dynamics">true</param>
  </hardware>

  <!-- Roues : commande en vitesse -->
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

  <!-- Capteurs : state interface uniquement (mock crée le miroir) -->
  <sensor name="sharp_left">
    <state_interface name="range"/>
  </sensor>
  <sensor name="sharp_right">
    <state_interface name="range"/>
  </sensor>
  <sensor name="sharp_center">
    <state_interface name="range"/>
  </sensor>
</ros2_control>
</robot>
```

`calculate_dynamics` fait calculer au mockup la position des roues à partir de leur vitesse. Vous
verrez à la section 8 ce qui se passe sans.

📝 Pourquoi le type est-il `"system"` et non `"sensor"` pour `mock_components/GenericSystem` ?
Consultez la [page d'aide](Help_ros2_control).

### 2. Créer le paquet simplebot_bringup

💻 Créer le paquet :

```bash
cd ~/student_ws/src
ros2 pkg create simplebot_bringup --build-type ament_cmake
```

💻 Créer les dossiers `config/`, `launch/`, `rviz/`, puis les installer dans `CMakeLists.txt` :

```cmake
install(DIRECTORY config launch rviz
  DESTINATION share/${PROJECT_NAME}
)
```

💻 Dans `package.xml`, déclarer les dépendances d'exécution :

```xml
<exec_depend>simplebot_description</exec_depend>
<exec_depend>controller_manager</exec_depend>
<exec_depend>diff_drive_controller</exec_depend>
<exec_depend>forward_command_controller</exec_depend>
<exec_depend>joint_state_broadcaster</exec_depend>
<exec_depend>range_sensor_broadcaster</exec_depend>
<exec_depend>robot_state_publisher</exec_depend>
<exec_depend>rviz2</exec_depend>
<exec_depend>xacro</exec_depend>
```

### 3. controllers.yaml

💻 Créer `config/controllers.yaml`. La première partie liste les contrôleurs et leur type, la suite
donne les réglages de chacun :

```yaml
controller_manager:
  ros__parameters:
    update_rate: 50
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster
    diff_drive_controller:
      type: diff_drive_controller/DiffDriveController
    forward_command_controller:
      type: forward_command_controller/ForwardCommandController
    range_sensor_broadcaster_left:
      type: range_sensor_broadcaster/RangeSensorBroadcaster
    range_sensor_broadcaster_right:
      type: range_sensor_broadcaster/RangeSensorBroadcaster
    range_sensor_broadcaster_center:
      type: range_sensor_broadcaster/RangeSensorBroadcaster

diff_drive_controller:
  ros__parameters:
    left_wheel_names:  [left_wheel_joint]
    right_wheel_names: [right_wheel_joint]
    wheel_separation: 0.17
    wheel_radius:     0.035
    enable_odom_tf:   true
    odom_frame_id:    odom
    base_frame_id:    base_footprint

forward_command_controller:
  ros__parameters:
    joints: [sharp_left, sharp_right, sharp_center]
    interface_name: range

range_sensor_broadcaster_left:
  ros__parameters:
    sensor_name:    sharp_left
    frame_id:       sharp_left_frame
    min_range:      0.02
    max_range:      0.15
    field_of_view:  0.0872665
    radiation_type: 1

range_sensor_broadcaster_right:
  ros__parameters:
    sensor_name:    sharp_right
    frame_id:       sharp_right_frame
    min_range:      0.02
    max_range:      0.15
    field_of_view:  0.0872665
    radiation_type: 1

range_sensor_broadcaster_center:
  ros__parameters:
    sensor_name:    sharp_center
    frame_id:       sharp_center_frame
    min_range:      0.02
    max_range:      0.15
    field_of_view:  0.0872665
    radiation_type: 1
```

### 4. Launch file mockup

💻 Créer `launch/mockup.launch.py`. Il démarre quatre nœuds :

| Nœud | Rôle |
|---|---|
| `robot_state_publisher` | Publie le modèle du robot et ses repères |
| `ros2_control_node` | Le `controller_manager`, qui fait tourner les contrôleurs |
| `spawner` | Active les contrôleurs de la liste |
| `rviz2` | Affiche le robot |

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.substitutions import Command, FindExecutable, PathJoinSubstitution
from launch_ros.actions import Node
from launch_ros.parameter_descriptions import ParameterValue
from launch_ros.substitutions import FindPackageShare


def generate_launch_description():
    pkg_bringup = get_package_share_directory("simplebot_bringup")
    controllers_yaml = os.path.join(pkg_bringup, "config", "controllers.yaml")

    robot_description_content = Command([
        FindExecutable(name="xacro"), " ",
        PathJoinSubstitution([
            FindPackageShare("simplebot_description"), "urdf", "simplebot.urdf.xacro"
        ]),
        " hardware_type:=mockup",
    ])
    robot_description = {
        "robot_description": ParameterValue(robot_description_content, value_type=str)
    }

    robot_state_publisher = Node(
        package="robot_state_publisher",
        executable="robot_state_publisher",
        parameters=[robot_description],
        output="screen",
    )

    controller_manager = Node(
        package="controller_manager",
        executable="ros2_control_node",
        parameters=[controllers_yaml],
        output="screen",
    )

    spawner = Node(
        package="controller_manager",
        executable="spawner",
        arguments=[
            "joint_state_broadcaster",
            "diff_drive_controller",
            "forward_command_controller",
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
        output="screen",
    )

    return LaunchDescription([
        robot_state_publisher,
        controller_manager,
        spawner,
        rviz,
    ])

```

### 5. Compiler et tester

💻 Compiler et lancer :

```bash
cd ~/student_ws
colcon build --packages-select simplebot_description simplebot_bringup
source install/setup.bash
ros2 launch simplebot_bringup mockup.launch.py
```

💻 Au premier lancement, RViz signale que `simplebot.rviz` n'existe pas. Le configurer (fixed frame `odom`, affichages `RobotModel`, `TF` et `Range`), puis l'enregistrer avec **File > Save Config As** dans `~/student_ws/src/simplebot_bringup/rviz/simplebot.rviz` et recompiler.

💻 Vérifier l'état du système (terminal séparé) :

```bash
# Contrôleurs actifs
ros2 control list_controllers

# Interfaces hardware exposées
ros2 control list_hardware_interfaces
```

📝 Faire une capture. Combien d'interfaces de commande y a-t-il ? Lesquelles ?

### 6. Injecter des valeurs de test

💻 Injecter des mesures, puis les afficher :

```bash
# Fixer gauche=8cm, droit=10cm, centre=6cm
ros2 topic pub --once /forward_command_controller/commands \
  std_msgs/msg/Float64MultiArray "data: [0.08, 0.10, 0.06]"

# Afficher les messages Range
ros2 topic echo /range_sensor_broadcaster_left/range
ros2 topic echo /range_sensor_broadcaster_right/range
ros2 topic echo /range_sensor_broadcaster_center/range
```

Résultat attendu dans RViz, vu de dessus :

![Les trois mesures injectées, affichées par RViz](img/tp2_ranges.png)

📝 Envoyer une valeur hors de la portée du capteur : `data: [0.50, 0.50, 0.50]`. Est-elle refusée ?

### 7. Déplacer le robot virtuellement

💻 Publier une commande de vitesse :

```bash
# Avancer tout droit (Ctrl+C pour arrêter)
ros2 topic pub -r 10 /diff_drive_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: 'base_link'}, twist: {linear: {x: 0.1}}}"

# Tourner sur place
ros2 topic pub -r 10 /diff_drive_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: 'base_link'}, twist: {angular: {z: 0.5}}}"

# Avancer en tournant
ros2 topic pub -r 10 /diff_drive_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: 'base_link'}, twist: {linear: {x: 0.1}, angular: {z: 0.5}}}"
```

Par sécurité, le contrôleur arrête le robot s'il ne reçoit plus de commande pendant 0,5 s. D'où l'option `-r 10`, qui publie la commande 10 fois par seconde pour pas que le robot sacade en s'arrêtant entre chaque message.

💻 Dans RViz, ajouter l'affichage `Odometry` sur le topic `/diff_drive_controller/odom`. Avec une commande qui avance et tourne à la fois, le robot décrit un cercle :

![Odométrie du mockup : 0,1 m/s et 0,5 rad/s pendant quelques secondes](img/tp2_odom.png)

📝 Faire tourner le robot, puis passer la Fixed Frame de RViz de `odom` à `base_link`. Que voit-on ? À quoi sert le repère `odom` ?

### 8. À quoi sert calculate_dynamics ?

💻 Dans `urdf/ros2_control_mockup.urdf.xacro`, passer le paramètre à `false` :

```xml
<param name="calculate_dynamics">false</param>
```

💻 Relancer le mockup, puis faire avancer le robot comme à la section 7 :

```bash
ros2 launch simplebot_bringup mockup.launch.py
```

Pas besoin de recompiler : avec `--symlink-install`, l'URDF modifié est lu au prochain lancement.

💻 Dans un autre terminal, pendant que le robot avance, observer les roues :

```bash
ros2 topic echo /joint_states --field velocity
ros2 topic echo /joint_states --field position
```

📝 Que devient l'odométrie dans RViz ? Que valent la vitesse et la position des roues ?
`diff_drive_controller` calcule l'odométrie à partir de laquelle des deux ?

💻 Remettre `calculate_dynamics` à `true` pour la suite.
