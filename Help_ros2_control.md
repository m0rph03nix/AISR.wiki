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
| `system` | `SystemInterface` | Command + State, plusieurs joints | `DynamixelHardware`, `GenericSystem` |
| `actuator` | `ActuatorInterface` | Command + State (state facultatif), un seul joint | Un moteur avec son propre driver |

`actuator` ou `system` : la différence est le nombre de joints. Plusieurs moteurs sur le même bus,
comme nos deux Dynamixel, passent par un seul `system`.

📝 `mock_components/GenericSystem` est un `SystemInterface`, pas un `SensorInterface`.
C'est pourquoi on écrit `type="system"` dans l'URDF même pour simuler des capteurs.

---

## Les controllers utilisés dans ce TP

### JointStateBroadcaster

Lit les state interfaces de tous les joints et les publie sur `/joint_states`
(`sensor_msgs/JointState`). Requis pour que `robot_state_publisher` anime le modèle dans RViz.

### DiffDriveController

- Souscrit à `~/cmd_vel` (`geometry_msgs/TwistStamped`)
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

## Format de controllers.yaml

Chaque contrôleur est déclaré avec son type dans la section `controller_manager` :

```yaml
controller_manager:
  ros__parameters:
    update_rate: 50
    mon_controller:
      type: mon_paquet/MonController
```

---

## Dans Gazebo

Avec Gazebo, le `controller_manager` tourne à l'intérieur du simulateur, grâce au plugin
`gz_ros2_control` déclaré dans l'URDF. Il n'y a donc pas de nœud `ros2_control_node`, et les
contrôleurs suivent le temps de la simulation.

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
