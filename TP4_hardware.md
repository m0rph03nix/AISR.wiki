# TP4 - Hardware reel (~4h)

L'objectif est de deployer le meme systeme sur le robot physique. Le code des controllers
et la configuration YAML sont **identiques** aux modes mockup et Gazebo.

---

## Materiel necessaire

| Composant | Qt | Remarque |
|---|---|---|
| Dynamixel AX-12A | 2 | IDs 1 (gauche) et 2 (droit), baudrate 1000000 |
| Convertisseur USB-Serie Dynamixel | 1 | U2D2 ou equivalent |
| ESP32 TTGO T-Display V1.1 | 1 | Flash avec sketch `sharp_multi_sensor.ino` |
| Sharp GP2Y0A51SK0F | 3 | Alimente en 3.3V depuis l'ESP32 |
| Alimentation 12V | 1 | Pour les Dynamixel |

Les 3 capteurs sont connectes sur le meme ESP32 (GPIO 36/39/34).
Le firmware envoie les 3 distances en CSV sur un seul port serie.

---

## Taches ✏️

### 1. Bloc ros2_control_hardware.urdf.xacro

Creer `urdf/ros2_control_hardware.urdf.xacro`.

**Dynamixel AX-12A en mode roue** :

```xml
<ros2_control name="SimplebotDrive" type="system">
  <hardware>
    <plugin>dynamixel_hardware/DynamixelHardware</plugin>
    <param name="usb_port">$(arg dynamixel_port)</param>
    <param name="baud_rate">1000000</param>
  </hardware>
  <joint name="left_wheel_joint">
    <param name="id">1</param>
    <param name="CW_Angle_Limit">0</param>
    <param name="CCW_Angle_Limit">0</param>  <!-- mode roue : rotation continue -->
    <command_interface name="velocity"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
  </joint>
  <joint name="right_wheel_joint">
    <param name="id">2</param>
    <param name="CW_Angle_Limit">0</param>
    <param name="CCW_Angle_Limit">0</param>
    <command_interface name="velocity"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
  </joint>
</ros2_control>
```

💡 Sur l'AX-12A, mettre `CW_Angle_Limit = CCW_Angle_Limit = 0` active le **mode roue**
(rotation continue). C'est alors `Moving_Speed` qui controle la vitesse, ce que le plugin
`dynamixel_hardware` gere via son mecanisme de fallback.

**3 capteurs Sharp sur un seul port serie** (`SharpMultiHardwareInterface`) :

```xml
<ros2_control name="SharpSensors" type="sensor">
  <hardware>
    <plugin>rangingrob_hardware/SharpMultiHardwareInterface</plugin>
    <param name="serial_port">$(arg serial_port_sensors)</param>
    <param name="baud_rate">115200</param>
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
```

💡 L'ordre des `<sensor>` doit correspondre a l'ordre des valeurs dans la trame CSV
envoyee par l'ESP32 (`gauche,droit,centre`).

📝 Quel est le type de base de `SharpMultiHardwareInterface` ?
Pourquoi utilise-t-on `type="sensor"` ici alors qu'on utilisait `type="system"` pour le mockup ?

### 2. Dependances et build

Cloner les depots si ce n'est pas deja fait :

```bash
cd ~/ws2026/simproto/src
git clone https://github.com/m0rph03nix/dynamixel_hardware.git -b humble
git clone https://github.com/ROBOTIS-GIT/dynamixel-workbench.git -b jazzy
```

```bash
cd ~/ws2026/simproto
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-select simplebot_description simplebot_bringup \
             rangingrob_hardware dynamixel_hardware
source install/setup.bash
```

### 3. Permissions serie

```bash
sudo usermod -aG dialout $USER
# Se deconnecter et reconnecter
```

Verifier les ports disponibles apres branchement :

```bash
ls /dev/ttyUSB*
# Exemple attendu :
# /dev/ttyUSB0  <- convertisseur Dynamixel (U2D2)
# /dev/ttyUSB1  <- ESP32 (3 capteurs Sharp en CSV)
```

### 4. Launch file hardware

Creer `launch/hardware.launch.py`. Identique a `mockup.launch.py` sauf :
- L'argument xacro est `hardware_type:=hardware`
- Les arguments de ports sont passes au xacro
- On ne spawne pas le `forward_command_controller`

Ajouter les arguments de launch :

```python
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration

dynamixel_port      = LaunchConfiguration("dynamixel_port",      default="/dev/ttyUSB0")
serial_port_sensors = LaunchConfiguration("serial_port_sensors", default="/dev/ttyUSB1")
```

Passer les ports au xacro :

```python
robot_description_content = Command([
    FindExecutable(name="xacro"), " ", xacro_file,
    " hardware_type:=hardware",
    " dynamixel_port:=",      dynamixel_port,
    " serial_port_sensors:=", serial_port_sensors,
])
```

### 5. Lancement

```bash
ros2 launch simplebot_bringup hardware.launch.py \
  dynamixel_port:=/dev/ttyUSB0 \
  serial_port_sensors:=/dev/ttyUSB1
```

Verifier l'activation des hardware interfaces :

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

**Tester les roues** :

```bash
# Avancer a 0.05 m/s
ros2 topic pub --once /diff_drive_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: 'base_link'}, twist: {linear: {x: 0.05}}}"
```

📝 Comparer `ros2 control list_hardware_interfaces` entre les trois modes (mockup, Gazebo,
hardware). Quelles lignes changent ? Lesquelles restent identiques ?
Conclure sur l'interet de l'abstraction `ros2_control`.
