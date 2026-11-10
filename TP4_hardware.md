# TP4 - Hardware réel (~4h)

Vient le passage au vrai robot : seul le plugin matériel doit changer.

L'objectif est de déployer le même système sur le matériel réel. Le code des contrôleurs et la
configuration YAML sont **identiques** aux modes mockup et Gazebo.

---

## Deux montages possibles

Selon le matériel disponible dans votre salle, vous travaillerez sur l'un de ces montages. La chaîne
logicielle est exactement la même : seuls les essais de déplacement changent.

| | Robot complet | Banc sur table |
|---|---|---|
| Matériel | Le simplebot assemblé | Moteurs, capteurs et ESP32 posés sur la table |
| Moteurs | Roues au sol | Roues libres, ou simples palonniers |
| Capteurs | Sur le robot | Dans la main, ou devant un obstacle |
| Ce que vous vérifiez | Le robot se déplace | Les moteurs tournent dans le bon sens et à la bonne vitesse |

⚠️ Sur le banc, l'odométrie évolue alors que rien ne se déplace : c'est normal, elle ne fait que
compter les tours de roue.

---

## Matériel nécessaire

| Composant | Qt | Remarque |
|---|---|---|
| Dynamixel AX-12A | 2 | IDs 1 (gauche) et 2 (droit), baudrate 1000000 |
| Convertisseur USB-Série Dynamixel | 1 | U2D2 ou équivalent |
| ESP32 TTGO T-Display V1.1 | 1 | Flash avec sketch `sharp_multi_sensor.ino` |
| Sharp GP2Y0A51SK0F | 3 | Alimenté en 5 V, condensateur d'au moins 10 µF près de chaque capteur |
| Alimentation 12V | 1 | Pour les Dynamixel |

![Câblage : deux ports série, un pour les moteurs, un pour les capteurs](img/tp4_cablage.svg)

⚠️ Avant de relier une sortie Sharp à l'ESP32, vérifier au multimètre qu'elle reste sous 3,3 V,
obstacle à 2 cm.

Sur le robot complet, les pièces imprimées tiennent les moteurs et les capteurs aux positions de l'URDF :

![Robot réel, avec les pièces imprimées](img/urdf_with_meshes.png)

---

## Tâches ✏️

### 1. Bloc ros2_control_hardware.urdf.xacro

Créer `urdf/ros2_control_hardware.urdf.xacro`.

**Dynamixel AX-12A** :

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">
<xacro:arg name="dynamixel_port" default="/dev/ttyACM0"/>
<xacro:arg name="serial_port_sensors" default="/dev/ttyUSB0"/>

<ros2_control name="SimplebotDrive" type="system">
  <hardware>
    <plugin>dynamixel_hardware/DynamixelHardware</plugin>
    <param name="usb_port">$(arg dynamixel_port)</param>
    <param name="baud_rate">1000000</param>
  </hardware>
  <joint name="left_wheel_joint">
    <param name="id">1</param>
    <command_interface name="velocity"/>
    <command_interface name="position"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
    <state_interface name="effort"/>
  </joint>
  <joint name="right_wheel_joint">
    <param name="id">2</param>
    <param name="invert">true</param>
    <command_interface name="velocity"/>
    <command_interface name="position"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
    <state_interface name="effort"/>
  </joint>
</ros2_control>
```

💡 **Paramètre `invert`** — Le moteur droit est monté en miroir du gauche : son sens positif
physique ferait reculer la roue. `invert: true` applique une inversion symétrique :
la commande envoyée au moteur est multipliée par -1, et la vitesse/position lues le sont
aussi en retour. Le `diff_drive_controller` ne voit rien de tout ça — il reçoit et envoie
des valeurs cohérentes dans les deux sens.


💡 **Deux command interfaces déclarées** — `velocity` et `position` sont toutes deux exposées,
mais une seule peut être active à la fois. Le plugin bascule le mode hardware en fonction
du contrôleur actif. Sur robot réel, seul `diff_drive_controller` tourne (velocity) ;
la `position` reste disponible si on souhaite passer à un autre contrôleur sans modifier le URDF.




**3 capteurs Sharp sur un seul port série** (`SharpMultiHardwareInterface`), à la suite dans le
même fichier, avant `</robot>` :

```xml
<ros2_control name="SharpSensors" type="sensor">
  <hardware>
    <plugin>rangingrob_hardware/SharpMultiHardwareInterface</plugin>
    <param name="serial_port">$(arg serial_port_sensors)</param>
    <param name="baud_rate">115200</param>
    <param name="timeout_ms">1000</param>
  </hardware>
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

💡 L'ordre des `<sensor>` doit correspondre à l'ordre des valeurs dans la trame CSV
envoyée par l'ESP32 (`gauche,droit,centre`).

💡 Si aucune trame valide n'arrive pendant `timeout_ms`, le plugin renvoie une erreur et
ros2_control désactive les broadcasters. C'est préférable à une valeur figée que le reste du
système croirait valide.

📝 Quel est le type de base de `SharpMultiHardwareInterface` ?
Pourquoi utilise-t-on `type="sensor"` ici alors qu'on utilisait `type="system"` pour le mockup ?

### 2. Dépendances et build

Les paquets `dynamixel_hardware` et `dynamixel-workbench` sont déjà dans votre workspace :

```bash
cd ~/student_ws
colcon build --symlink-install
source install/setup.bash
```

### 3. Permissions port série

```bash
sudo usermod -aG dialout $USER
# Se déconnecter et reconnecter
```

Vérifier les ports disponibles après branchement :

```bash
ls /dev/ttyUSB* /dev/ttyACM*
ls -l /dev/serial/by-id/
```

💡 Le numéro de `ttyUSB` peut changer selon l'ordre de branchement. Les chemins de
`/dev/serial/by-id/` restent stables : les utiliser dans les arguments de lancement.

### 4. Launch file hardware

Créer `launch/hardware.launch.py` :

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.conditions import IfCondition
from launch.substitutions import (Command, FindExecutable, LaunchConfiguration,
                                  PathJoinSubstitution)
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
        " hardware_type:=hardware",
        " dynamixel_port:=", LaunchConfiguration("dynamixel_port"),
        " serial_port_sensors:=", LaunchConfiguration("serial_port_sensors"),
    ])

    robot_state_publisher = Node(
        package="robot_state_publisher",
        executable="robot_state_publisher",
        parameters=[{
            "robot_description": ParameterValue(robot_description_content, value_type=str)
        }],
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
        condition=IfCondition(LaunchConfiguration("rviz")),
        output="screen",
    )

    return LaunchDescription([
        DeclareLaunchArgument("dynamixel_port", default_value="/dev/ttyACM0"),
        DeclareLaunchArgument("serial_port_sensors", default_value="/dev/ttyUSB0"),
        DeclareLaunchArgument("rviz", default_value="true"),
        robot_state_publisher,
        controller_manager,
        spawner,
        rviz,
    ])
```

### 5. Lancement

```bash
ros2 launch simplebot_bringup hardware.launch.py \
  dynamixel_port:=/dev/ttyACM0 \
  serial_port_sensors:=/dev/ttyUSB0
```

Vérifier l'activation des hardware interfaces :

```bash
ros2 control list_hardware_interfaces
ros2 control list_controllers
```

### 6. Tests

**Tester les capteurs** :

```bash
ros2 topic echo /range_sensor_broadcaster_left/range
ros2 topic echo /range_sensor_broadcaster_right/range
ros2 topic echo /range_sensor_broadcaster_center/range
```

📝 Approcher la main devant chaque capteur. La valeur varie-t-elle comme attendu ?

**Calibrer les capteurs** :

Les constantes `CAL_K` et `CAL_P` de `sharp_multi_sensor.ino` sont des valeurs de départ. Pour
chaque capteur, relever la tension de sortie à 3, 5, 8, 10, 12 et 15 cm d'un obstacle plat, puis
ajuster le modèle `d = CAL_K / V^CAL_P` (régression linéaire sur les logarithmes).

📝 Tracer la mesure et le modèle. Quelle est l'erreur à 5 cm et à 15 cm ? Que lit le capteur à
moins de 2 cm, et pourquoi cette plage est-elle dangereuse ?

**Tester la perte du port série** :

📝 Débrancher l'ESP32 pendant le fonctionnement. Que deviennent `ros2 control
list_hardware_components` et `ros2 control list_controllers` ?

**Tester les roues** :

```bash
# Avancer à 0.05 m/s tout en tournant de 0.2 rad/s
ros2 topic pub -r 10 /diff_drive_controller/cmd_vel geometry_msgs/msg/TwistStamped \
  '{header: {frame_id: base_link}, twist: {linear: {x: 0.05}, angular: {z: 0.2}}}'
```

Sur le banc, vérifier que les deux moteurs tournent dans le même sens de marche : `invert` doit
compenser le montage en miroir du moteur droit, même posé sur la table.

📝 Comment vérifier la vitesse réelle d'un moteur, avec le robot ou sur le banc ? Comparer à la
vitesse demandée.

📝 Comparer `ros2 control list_hardware_interfaces` entre les trois modes (mockup, Gazebo,
hardware). Quelles lignes changent ? Lesquelles restent identiques ?
Conclure sur l'intérêt de l'abstraction `ros2_control`.

