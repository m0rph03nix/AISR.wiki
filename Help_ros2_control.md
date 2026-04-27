# Aide - Comprendre ros2_control

## Le probleme qu'il resout

Sans `ros2_control`, chaque driver hardware publie ses propres topics. Les algorithmes
de controle doivent s'adapter a chaque source. `ros2_control` introduit une couche
d'abstraction : le hardware expose des **interfaces numeriques** (position, vitesse, effort,
distance...) et les controllers manipulent ces interfaces sans connaitre le hardware.

```
Controllers (DiffDriveController, RangeSensorBroadcaster...)
      | lit/ecrit via
State Interfaces / Command Interfaces
      | exposees par
Hardware Interface Plugins (mock, Gazebo, Dynamixel, SharpSerial...)
```

Le meme controller fonctionne identiquement en mockup, en simulation et sur le robot reel.

---

## Les trois types de plugins hardware

| Type | Classe de base | Interfaces | Exemple |
|---|---|---|---|
| `sensor` | `SensorInterface` | State seulement | `SharpHardwareInterface` |
| `system` | `SystemInterface` | Command + State | `DynamixelHardware`, `GenericSystem` |
| `actuator` | `ActuatorInterface` | Command + State (1 joint) | (rare) |

📝 `mock_components/GenericSystem` est un `SystemInterface`, pas un `SensorInterface`.
C'est pourquoi on ecrit `type="system"` dans l'URDF meme pour simuler des capteurs.

---

## Les controllers utilises dans ce TP

### JointStateBroadcaster

Lit les state interfaces de tous les joints et les publie sur `/joint_states`
(`sensor_msgs/JointState`). Requis pour que `robot_state_publisher` anime le modele dans RViz.

### DiffDriveController

- Souscrit a `~/cmd_vel` (`geometry_msgs/TwistStamped` en Jazzy)
- Ecrit dans les command interfaces `velocity` des roues gauche et droite
- Publie l'odometrie sur `~/odom` et la TF `odom -> base_footprint`

Configuration minimale dans `controllers.yaml` :
```yaml
diff_drive_controller:
  ros__parameters:
    left_wheel_names:  [left_wheel_joint]
    right_wheel_names: [right_wheel_joint]
    wheel_separation: 0.17
    wheel_radius:     0.035
```

### RangeSensorBroadcaster

- Lit la state interface `<sensor_name>/range`
- Publie un `sensor_msgs/Range` sur `~/<sensor_name>`

Un `RangeSensorBroadcaster` = un capteur. Pour trois capteurs, on declare trois instances
avec des noms differents dans `controllers.yaml`.

### ForwardCommandController (mockup uniquement)

- Souscrit a `~/commands` (`std_msgs/Float64MultiArray`)
- Ecrit les valeurs dans les command interfaces des joints/capteurs declares

Avec `mock_sensor_commands=true`, `GenericSystem` cree une command interface miroir
pour chaque capteur, que `ForwardCommandController` peut ecrire.

---

## Format controllers.yaml en Jazzy

En Jazzy, le `type` doit etre imbrique sous `controller_manager.ros__parameters.<nom>.type` :

```yaml
controller_manager:
  ros__parameters:
    update_rate: 50
    mon_controller:
      type: mon_paquet/MonController   # correct en Jazzy
```

L'ancien format (`mon_controller: { ros__parameters: { type: ... } }`) n'est plus accepte.

---

## ParameterValue en Jazzy

Quand on passe le contenu xacro comme parametre `robot_description`, il faut le wrapper :

```python
from launch_ros.parameter_descriptions import ParameterValue

robot_description = {
    "robot_description": ParameterValue(robot_description_content, value_type=str)
}
```

Sans ce wrapper, le parseur YAML de ROS2 interprete le XML du robot comme du YAML
et affiche l'erreur `Unable to parse the value of parameter robot_description as yaml`.

---

## gz_ros2_control : Controller Manager embarque dans Gazebo

En mode Gazebo, `gz_ros2_control` embarque le Controller Manager directement dans le
processus Gazebo. Il n'y a **pas** de noeud `ros2_control_node` separe.

| | CM externe (`ros2_control_node`) | CM embarque (`gz_ros2_control`) |
|---|---|---|
| Utilise dans | mockup, hardware | Gazebo Harmonic |
| Demarrage controllers | `RegisterEventHandler(OnProcessStart(...))` | `TimerAction` (CM interne, pas de signal ROS) |
| Plugin hardware requis | `SensorInterface` ou `SystemInterface` | `GazeboSimSystemInterface` uniquement |
| cmd_vel, odom, joint_states | Via bridge ou topics directs | Publies directement par ros2_control (pas de bridge) |

⚠️ `gz_ros2_control` exige que **tous** les plugins hardware implementent
`gz_ros2_control::GazeboSimSystemInterface`. Les plugins `SensorInterface` classiques
(comme `GazeboSharpHardwareInterface`) sont incompatibles et causent une erreur au chargement.

---

## Commandes de diagnostic utiles

```bash
# Etat des controllers
ros2 control list_controllers

# Interfaces exposees par le hardware
ros2 control list_hardware_interfaces

# Arbre de frames TF
ros2 run tf2_tools view_frames

# Verifier qu'un topic est publie
ros2 topic hz /range_sensor_broadcaster_left/range
```
