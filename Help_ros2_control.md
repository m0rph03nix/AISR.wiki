# Aide - Comprendre ros2_control

## Le problème qu'il résout

Sans `ros2_control`, chaque driver hardware publie ses propres topics. Les algorithmes
de contrôle doivent s'adapter à chaque source. `ros2_control` introduit une couche
d'abstraction : le hardware expose des **interfaces numériques** (position, vitesse, effort,
distance...) et les controllers manipulent ces interfaces sans connaître le hardware.

```
Controllers (DiffDriveController, RangeSensorBroadcaster...)
      | lit/écrit via
State Interfaces / Command Interfaces
      | exposées par
Hardware Interface Plugins (mock, Gazebo, Dynamixel, SharpSerial...)
```

Le même controller fonctionne identiquement en mockup, en simulation et sur le robot réel.

---

## Les trois types de plugins hardware

| Type | Classe de base | Interfaces | Exemple |
|---|---|---|---|
| `sensor` | `SensorInterface` | State seulement | `SharpHardwareInterface` |
| `system` | `SystemInterface` | Command + State | `DynamixelHardware`, `GenericSystem` |
| `actuator` | `ActuatorInterface` | Command + State (1 joint) | (rare) |

📝 `mock_components/GenericSystem` est un `SystemInterface`, pas un `SensorInterface`.
C'est pourquoi on écrit `type="system"` dans l'URDF même pour simuler des capteurs.

---

## Les controllers utilisés dans ce TP

### JointStateBroadcaster

Lit les state interfaces de tous les joints et les publie sur `/joint_states`
(`sensor_msgs/JointState`). Requis pour que `robot_state_publisher` anime le modèle dans RViz.

### DiffDriveController

- Souscrit à `~/cmd_vel` (`geometry_msgs/TwistStamped` en Jazzy)
- Écrit dans les command interfaces `velocity` des roues gauche et droite
- Publie l'odométrie sur `~/odom` et la TF `odom -> base_footprint`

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
- Publie un `sensor_msgs/Range` sur `~/range`

Un `RangeSensorBroadcaster` = un capteur. Pour trois capteurs, on déclare trois instances
avec des noms différents dans `controllers.yaml`.

### ForwardCommandController (mockup uniquement)

- Souscrit à `~/commands` (`std_msgs/Float64MultiArray`)
- Écrit les valeurs dans les command interfaces des joints/capteurs déclarés

Avec `mock_sensor_commands=true`, `GenericSystem` crée une command interface miroir
pour chaque capteur, que `ForwardCommandController` peut écrire.

---

## Format controllers.yaml en Jazzy

En Jazzy, le `type` doit être imbriqué sous `controller_manager.ros__parameters.<nom>.type` :

```yaml
controller_manager:
  ros__parameters:
    update_rate: 50
    mon_controller:
      type: mon_paquet/MonController   # correct en Jazzy
```

L'ancien format (`mon_controller: { ros__parameters: { type: ... } }`) n'est plus accepté.

---

## ParameterValue en Jazzy

Quand on passe le contenu xacro à `robot_state_publisher`, il faut le wrapper :

```python
from launch_ros.parameter_descriptions import ParameterValue

robot_description = {
    "robot_description": ParameterValue(robot_description_content, value_type=str)
}
```

Sans ce wrapper, le parseur YAML de ROS2 interprète le XML du robot comme du YAML
et affiche l'erreur `Unable to parse the value of parameter robot_description as yaml`.

Le `controller_manager` n'a pas besoin de ce paramètre : il lit l'URDF sur le topic
`/robot_description`, publié par `robot_state_publisher`.

---

## gz_ros2_control : Controller Manager embarqué dans Gazebo

En mode Gazebo, `gz_ros2_control` embarque le Controller Manager directement dans le
processus Gazebo. Il n'y a **pas** de nœud `ros2_control_node` séparé.

| | CM externe (`ros2_control_node`) | CM embarqué (`gz_ros2_control`) |
|---|---|---|
| Utilisé dans | mockup, hardware | Gazebo Harmonic |
| Démarrage controllers | Un `spawner`, qui attend le `controller_manager` | Un `spawner` lancé quand le robot est créé (`OnProcessExit`) |
| Plugin hardware requis | `SensorInterface` ou `SystemInterface` | `GazeboSimSystemInterface` uniquement |
| cmd_vel, odom, joint_states | Via bridge ou topics directs | Publiés directement par ros2_control (pas de bridge) |

Le plugin `gz_ros2_control-system` doit être déclaré dans l'URDF, sinon aucun Controller Manager
n'est créé.

⚠️ `gz_ros2_control` exige que **tous** les plugins hardware implémentent
`gz_ros2_control::GazeboSimSystemInterface`. Les plugins `SensorInterface` classiques
(comme `GazeboSharpHardwareInterface`) sont incompatibles et causent une erreur au chargement.

---

## Commandes de diagnostic utiles

```bash
# État des controllers
ros2 control list_controllers

# Interfaces exposées par le hardware
ros2 control list_hardware_interfaces

# État des composants hardware
ros2 control list_hardware_components

# Arbre de frames TF
ros2 run tf2_tools view_frames

# Vérifier qu'un topic est publié
ros2 topic hz /range_sensor_broadcaster_left/range
```
