# TP4 - Hardware réel (~4h)

Vient le passage au vrai robot : seul le plugin matériel doit changer.

L'objectif est de faire tourner le même système sur le matériel. Les contrôleurs et leur
configuration ne changent pas : seul le bloc `ros2_control` de l'URDF est nouveau.

---

## Avant de commencer : mettre à jour les outils

Le sujet et le script de lancement ont évolué : flash de l'ESP32, accès aux ports série depuis le
conteneur, nouveau plugin des capteurs. Ces étapes ne modifient pas votre travail.

💻 **1. Sauvegarder votre travail**, sur l'hôte (pas dans le conteneur) :

```bash
cd ~/student_ws/src
git add -A
git commit -m "Fin du TP3"
git push
```

💻 **2. Mettre à jour le sujet**, toujours sur l'hôte, dans `src/` :

```bash
git subtree pull --prefix=AISR https://github.com/m0rph03nix/AISR.git master --squash
git subtree pull --prefix=dynamixel_hardware https://github.com/m0rph03nix/dynamixel_hardware.git jazzy --squash
git push
```

Git fusionne la nouvelle version du sujet et du plugin Dynamixel avec votre dépôt, sans toucher à
vos paquets. En cas de conflit (seulement si vous avez modifié des fichiers de `src/AISR/` ou de
`src/dynamixel_hardware/`), `git merge --abort` remet tout
comme avant : demandez alors à l'enseignant.

💻 **3. Remplacer le script de lancement**, sur l'hôte :

```bash
cd ~/student_ws
curl -fsSL -o run_tp.sh https://gitlab.com/cpelyon/rob_ressources/cpe_tps_robotique.docker/-/raw/main/run_tp.sh
chmod +x run_tp.sh
```

💻 **4. Relancer le conteneur** : fermer tous ses terminaux, brancher l'U2D2 et l'ESP32 en USB, puis
`./run_tp.sh`. Le script affiche les ports série transmis au conteneur.

💻 **5. Recompiler**, dans le conteneur : les plugins des capteurs et des moteurs ont changé.

```bash
cd ~/student_ws
colcon build --symlink-install
source install/setup.bash
```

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

Sur le banc, l'odométrie avance alors que rien ne se déplace : c'est normal, elle compte les tours
de roue.

---

## Matériel nécessaire

| Composant | Qt | Remarque |
|---|---|---|
| Dynamixel AX-12A | 2 | IDs 1 (gauche) et 2 (droit), baudrate 1000000 |
| Convertisseur USB-Série Dynamixel | 1 | U2D2 ou équivalent |
| ESP32 TTGO T-Display V1.1 | 1 | Flashée avec le sketch `sharp_multi_sensor.ino` |
| Sharp GP2Y0A51SK0F | 3 | Alimenté en 5 V, condensateur d'au moins 10 µF près de chaque capteur |
| Alimentation 12V | 1 | Pour les Dynamixel |

💻 Flasher l'ESP32 avec `sharp_multi_sensor.ino` : suivre [Flasher l'ESP32](Help_flash_esp32).

🔧 Câbler les moteurs et les capteurs selon ce schéma :

![Câblage : deux ports série, un pour les moteurs, un pour les capteurs](img/tp4_cablage.svg)

⚠️ Avant de relier une sortie Sharp à l'ESP32, vérifier au multimètre qu'elle reste sous 3,3 V,
obstacle à 2 cm.

Sur le robot complet, les pièces imprimées tiennent les moteurs et les capteurs aux positions de l'URDF :

![Robot réel, avec les pièces imprimées](img/urdf_with_meshes.png)

---

## Tâches ✏️

### 1. Bloc ros2_control_hardware.urdf.xacro

💻 Créer `urdf/ros2_control_hardware.urdf.xacro`.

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

Le moteur droit est monté à l'envers du gauche : sans `invert`, sa roue tournerait en arrière.
`invert` inverse ce moteur dans le plugin, et le contrôleur n'a pas à s'en occuper.

De la même façon, le plugin asservit la vitesse des roues : en mode roue, l'AX-12A règle une
puissance et non une vitesse, et son capteur ne mesure la position que sur 300° d'un tour. Le
contrôleur envoie une vitesse, le plugin la fait respecter.

💻 **Les trois capteurs**, qui arrivent par un seul port série, à ajouter à la suite dans le même
fichier :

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

L'ESP32 envoie une ligne `gauche,droit,centre` : les `<sensor>` doivent être dans le même ordre.

📝 Pourquoi `type="sensor"` ici, alors que le mockup était un `system` ?

### 2. Dépendances et build

💻 Compiler. Les paquets `dynamixel_hardware` et `dynamixel-workbench` sont déjà dans votre workspace :

```bash
cd ~/student_ws
colcon build --symlink-install
source install/setup.bash
```

### 3. Ports série

🔧 Brancher l'U2D2 et l'ESP32 en USB **avant** de lancer le conteneur : seuls les ports branchés au
lancement sont visibles dedans. Après un nouveau branchement, fermer tous les terminaux du conteneur et
relancer `./run_tp.sh`.

Sous Windows, relier d'abord chaque port USB à WSL avec `usbipd` : voir
[Flasher l'ESP32](Help_flash_esp32), étape 1.

💻 Dans le conteneur, vérifier les ports disponibles :

```bash
ls /dev/ttyUSB* /dev/ttyACM*
ls -l /dev/serial/by-id/
```

Le numéro des `ttyUSB` dépend de l'ordre de branchement. Les chemins de `/dev/serial/by-id/` ne
changent pas : les préférer au lancement.

### 4. Launch file hardware

💻 Créer `launch/hardware.launch.py` :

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

💻 Lancer le robot, avec vos ports :

```bash
ros2 launch simplebot_bringup hardware.launch.py \
  dynamixel_port:=/dev/ttyACM0 \
  serial_port_sensors:=/dev/ttyUSB0
```

💻 Vérifier l'activation des hardware interfaces :

```bash
ros2 control list_hardware_interfaces
ros2 control list_controllers
```

### 6. Tests

**Tester les capteurs** :

💻 Afficher les mesures :

```bash
ros2 topic echo /range_sensor_broadcaster_left/range
ros2 topic echo /range_sensor_broadcaster_right/range
ros2 topic echo /range_sensor_broadcaster_center/range
```

📝 Approcher la main devant chaque capteur. La valeur varie-t-elle comme attendu ?

**Calibrer les capteurs** :

🔧 Le firmware convertit la tension du capteur en distance avec `d = CAL_K / V^CAL_P`. Les valeurs de
`CAL_K` et `CAL_P` dans `sharp_multi_sensor.ino` sont approximatives. Pour chaque capteur, relever la
tension à 3, 5, 8, 10, 12 et 15 cm d'un obstacle plat, puis recalculer les deux constantes. Les reporter dans le sketch et le
reflasher ([Flasher l'ESP32](Help_flash_esp32), section « Après une calibration »).

📝 Tracer la mesure et le modèle. Quelle est l'erreur à 5 cm et à 15 cm ? Que lit le capteur à
moins de 2 cm, et pourquoi cette plage est-elle dangereuse ?

**Tester la perte du port série** :

📝 Débrancher l'ESP32 pendant le fonctionnement. Que deviennent `ros2 control
list_hardware_components` et `ros2 control list_controllers` ?

**Tester les roues** :

💻 Faire avancer le robot en tournant :

```bash
# Avancer à 0.05 m/s tout en tournant de 0.2 rad/s
ros2 topic pub -r 10 /diff_drive_controller/cmd_vel geometry_msgs/msg/TwistStamped \
  '{header: {frame_id: base_link}, twist: {linear: {x: 0.05}, angular: {z: 0.2}}}'
```

🔧 Sur le banc, vérifier que les deux moteurs tournent dans le même sens de marche : `invert` doit
compenser le montage en miroir du moteur droit, même posé sur la table.

📝 Comment vérifier la vitesse réelle d'un moteur, avec le robot ou sur le banc ? Comparer à la
vitesse demandée.

📝 Comparer `ros2 control list_hardware_interfaces` entre le mockup, Gazebo et le matériel. Qu'est-ce
qui reste identique ? Qu'apporte `ros2_control` ?

