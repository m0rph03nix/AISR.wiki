# TP5 - Navigation autonome avec Nav2 (~4h)

L'objectif est d'intégrer Nav2 sur le simplebot pour qu'il navigue de façon autonome
dans une arène de 60 × 60 cm, aussi bien en simulation Gazebo qu'avec le robot réel.

---

## Prérequis

TP3 (Gazebo) **ou** TP4 (hardware) fonctionnel.

```bash
sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup
```

---

## Architecture

```mermaid
flowchart LR
    GOAL["RViz2\n2D Goal Pose\n/goal_pose"]

    subgraph NAV2["Nav2"]
        BT["bt_navigator"]
        PLAN["planner_server\n(NavFn)"]
        CTRL["controller_server\n(RPP)"]
    end

    subgraph LOC["Localisation"]
        MAP["map_server\narena.yaml"]
        AMCL["amcl"]
    end

    SCAN["/scan\nLaserScan combiné"]
    CMD["/diff_drive_controller/cmd_vel\nTwistStamped"]
    HW["DynamixelHardware\nou GazeboSimSystem"]

    GOAL --> BT --> PLAN --> CTRL --> CMD --> HW
    MAP --> AMCL
    SCAN --> AMCL
    AMCL -->|"TF map→odom"| BT
```

La chaîne TF complète :

```
map  ──(amcl)──  odom  ──(diff_drive_controller)──  base_footprint  ──  base_link  ──  sharp_*_frame
```

💡 Nav2 ne publie aucun `cmd_vel` natif : il envoie sur le topic du contrôleur ros2_control,
lui-même déjà en place depuis TP2. Le matériel ne change pas d'un TP à l'autre.

---

## Tâches ✏️

### 1. Ajouter les dossiers au paquet simplebot_bringup

```
simplebot_bringup/
├── config/
│   └── nav2_params.yaml      # à créer
├── launch/
│   └── nav2.launch.py        # à créer
├── maps/
│   ├── arena.pgm             # à générer
│   └── arena.yaml            # à créer
└── scripts/
    └── range_to_laserscan.py # à créer
```

Dans `CMakeLists.txt`, ajouter `maps` et `scripts` à l'installation :

```cmake
install(DIRECTORY config launch maps rviz
  DESTINATION share/${PROJECT_NAME})

install(PROGRAMS scripts/range_to_laserscan.py
  DESTINATION lib/${PROJECT_NAME})
```

### 2. Générer la carte de l'arène

Créer `maps/generate_arena.py` et l'exécuter une fois (hors ROS) pour produire
`arena.pgm` :

```python
#!/usr/bin/env python3
# maps/generate_arena.py
import struct

WALL   = 3     # épaisseur des murs en pixels (= cm à 1 cm/pixel)
INSIDE = 60    # côté intérieur en pixels
TOTAL  = INSIDE + 2 * WALL  # 66 pixels

with open('arena.pgm', 'wb') as f:
    header = f'P5\n{TOTAL} {TOTAL}\n255\n'
    f.write(header.encode())
    for y in range(TOTAL):
        for x in range(TOTAL):
            wall = x < WALL or x >= TOTAL - WALL or y < WALL or y >= TOTAL - WALL
            f.write(struct.pack('B', 0 if wall else 254))

print(f"arena.pgm généré : {TOTAL}x{TOTAL} px, résolution 1 cm/px")
```

```bash
cd ~/ws2026/simproto/src/simplebot_bringup/maps
python3 generate_arena.py
```

Créer `maps/arena.yaml` :

```yaml
image: arena.pgm
resolution: 0.01          # 1 cm / pixel
origin: [-0.33, -0.33, 0.0]   # centre de la carte à (0, 0)
negate: 0
occupied_thresh: 0.65
free_thresh: 0.25
```

📝 Ouvrir `arena.pgm` dans un visualiseur d'image. Vérifier que les murs
apparaissent noirs et que l'intérieur est blanc.

### 3. Nœud range_to_laserscan

AMCL a besoin d'un `sensor_msgs/LaserScan`. Les capteurs Sharp publient du
`sensor_msgs/Range`. Ce nœud agrège les 3 mesures en un seul scan de 3 rayons.

Créer `scripts/range_to_laserscan.py` :

```python
#!/usr/bin/env python3
import math
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Range, LaserScan


class RangeToLaserScan(Node):
    """Combine 3 Range sensors into a 3-beam LaserScan for AMCL."""

    def __init__(self):
        super().__init__('range_to_laserscan')
        self._ranges = [float('inf')] * 3

        topics = [
            ('/range_sensor_broadcaster_right/range',  0),
            ('/range_sensor_broadcaster_center/range', 1),
            ('/range_sensor_broadcaster_left/range',   2),
        ]
        for topic, idx in topics:
            self.create_subscription(
                Range, topic,
                lambda msg, i=idx: self._cb(msg, i),
                10)

        self._pub = self.create_publisher(LaserScan, '/scan', 10)
        self.create_timer(0.05, self._publish)   # 20 Hz

    def _cb(self, msg: Range, idx: int):
        r = msg.range
        self._ranges[idx] = r if msg.min_range <= r <= msg.max_range else float('inf')

    def _publish(self):
        msg = LaserScan()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'base_footprint'
        # 3 beams : droit (-45°), centre (0°), gauche (+45°)
        msg.angle_min = -math.pi / 4
        msg.angle_max =  math.pi / 4
        msg.angle_increment = math.pi / 4
        msg.range_min = 0.02
        msg.range_max = 0.15
        msg.ranges = list(self._ranges)
        self._pub.publish(msg)


def main():
    rclpy.init()
    rclpy.spin(RangeToLaserScan())
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

💡 En simulation Gazebo, le bridge publie déjà des `LaserScan` sur `/sharp_center`,
`/sharp_left`, `/sharp_right`. On peut y brancher AMCL directement sans ce nœud.
En réel, ce nœud est nécessaire.

📝 Pourquoi publier le `LaserScan` dans la frame `base_footprint` plutôt que
dans `sharp_center_frame` ? Quelle information perd-on ?

### 4. nav2_params.yaml

Créer `config/nav2_params.yaml`. Configuration adaptée à une arène 60 × 60 cm
avec un robot lent et des capteurs courte portée.

```yaml
amcl:
  ros__parameters:
    use_sim_time: false
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: base_footprint
    beam_skip_distance: 0.5
    do_beamskip: false
    global_frame_id: map
    laser_max_range: 0.15
    laser_min_range: 0.02
    laser_model_type: likelihood_field
    max_particles: 500
    min_particles: 100
    odom_frame_id: odom
    robot_model_type: nav2_amcl::DifferentialMotionModel
    scan_topic: scan
    set_initial_pose: true
    initial_pose:
      x: 0.0
      y: 0.0
      yaw: 0.0

bt_navigator:
  ros__parameters:
    use_sim_time: false
    global_frame: map
    robot_base_frame: base_footprint
    odom_topic: /diff_drive_controller/odom
    default_nav_to_pose_bt_xml: ""

planner_server:
  ros__parameters:
    use_sim_time: false
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_navfn_planner::NavfnPlanner"
      tolerance: 0.05
      use_astar: false
      allow_unknown: false

controller_server:
  ros__parameters:
    use_sim_time: false
    controller_frequency: 10.0
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController"
      desired_linear_vel: 0.05
      lookahead_dist: 0.15
      min_lookahead_dist: 0.05
      max_lookahead_dist: 0.20
      use_velocity_scaled_lookahead_dist: false
      min_approach_linear_velocity: 0.01
      approach_velocity_scaling_dist: 0.1
      use_collision_detection: true
      max_allowed_time_to_collision_up_to_carrot: 1.0
      use_regulated_linear_velocity_scaling: true
      use_fixed_curvature_lookahead: false
      curvature_deadband: 0.3
      rotate_to_heading_angular_vel: 0.5
      max_angular_accel: 1.0
      rotate_to_heading_min_angle: 0.785

local_costmap:
  local_costmap:
    ros__parameters:
      use_sim_time: false
      update_frequency: 5.0
      publish_frequency: 2.0
      global_frame: odom
      robot_base_frame: base_footprint
      width: 0.60
      height: 0.60
      resolution: 0.01
      robot_radius: 0.12
      plugins: ["voxel_layer", "inflation_layer"]
      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        enabled: true
        publish_voxel_map: false
        observation_sources: scan
        scan:
          topic: /scan
          max_obstacle_height: 2.0
          clearing: true
          marking: true
          data_type: "LaserScan"
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 5.0
        inflation_radius: 0.08

global_costmap:
  global_costmap:
    ros__parameters:
      use_sim_time: false
      update_frequency: 1.0
      publish_frequency: 1.0
      global_frame: map
      robot_base_frame: base_footprint
      robot_radius: 0.12
      resolution: 0.01
      track_unknown_space: false
      plugins: ["static_layer", "inflation_layer"]
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: true
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 5.0
        inflation_radius: 0.10

map_server:
  ros__parameters:
    use_sim_time: false
    yaml_filename: ""   # fourni en argument de launch

map_saver:
  ros__parameters:
    use_sim_time: false

lifecycle_manager_localization:
  ros__parameters:
    use_sim_time: false
    autostart: true
    node_names: ["map_server", "amcl"]

lifecycle_manager_navigation:
  ros__parameters:
    use_sim_time: false
    autostart: true
    node_names:
      - controller_server
      - planner_server
      - behavior_server
      - bt_navigator
```

⚠️ `desired_linear_vel: 0.05` correspond à 5 cm/s. Avec une arène de 60 cm
et un rayon de courbure nul, le robot risque de sortir de la carte si cette valeur
est trop élevée. Commencer à 0.03 si le robot oscille.

### 5. launch/nav2.launch.py

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import (DeclareLaunchArgument, IncludeLaunchDescription,
                             TimerAction)
from launch.conditions import IfCondition, UnlessCondition
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.actions import Node
from launch_ros.substitutions import FindPackageShare


def generate_launch_description():
    pkg_bringup = get_package_share_directory('simplebot_bringup')
    nav2_bringup = get_package_share_directory('nav2_bringup')

    map_yaml       = os.path.join(pkg_bringup, 'maps',   'arena.yaml')
    nav2_params    = os.path.join(pkg_bringup, 'config', 'nav2_params.yaml')
    rviz_nav2_cfg  = os.path.join(nav2_bringup, 'rviz',  'nav2_default_view.rviz')

    use_sim = LaunchConfiguration('use_sim')

    # --- Inclure le bringup existant (Gazebo ou hardware) ---
    gazebo_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(pkg_bringup, 'launch', 'gazebo.launch.py')),
        condition=IfCondition(use_sim),
    )
    hardware_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(pkg_bringup, 'launch', 'hardware.launch.py')),
        condition=UnlessCondition(use_sim),
    )

    # --- Conversion Range → LaserScan (robot réel seulement) ---
    range_to_scan = Node(
        package='simplebot_bringup',
        executable='range_to_laserscan.py',
        condition=UnlessCondition(use_sim),
        output='screen',
    )

    # En simulation, remapper un des capteurs Gazebo sur /scan
    gz_scan_remap = Node(
        package='topic_tools',
        executable='relay',
        arguments=['/sharp_center', '/scan'],
        condition=IfCondition(use_sim),
        output='screen',
    )

    # --- Nav2 ---
    nav2 = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(nav2_bringup, 'launch', 'bringup_launch.py')),
        launch_arguments={
            'map':           map_yaml,
            'params_file':   nav2_params,
            'use_sim_time':  use_sim,
        }.items(),
    )

    rviz = Node(
        package='rviz2',
        executable='rviz2',
        arguments=['-d', rviz_nav2_cfg],
        output='screen',
    )

    return LaunchDescription([
        DeclareLaunchArgument(
            'use_sim', default_value='true',
            description='true = Gazebo | false = robot réel'),

        gazebo_launch,
        hardware_launch,
        range_to_scan,

        TimerAction(period=3.0, actions=[gz_scan_remap]),
        TimerAction(period=5.0, actions=[nav2, rviz]),
    ])
```

⚠️ Le paquet `topic_tools` doit être installé pour le relay en simulation :
`sudo apt install ros-jazzy-topic-tools`

### 6. Compiler et lancer

```bash
cd ~/ws2026/simproto
colcon build --packages-select simplebot_bringup
source install/setup.bash

# Simulation Gazebo
ros2 launch simplebot_bringup nav2.launch.py use_sim:=true

# Robot réel
ros2 launch simplebot_bringup nav2.launch.py use_sim:=false \
  dynamixel_port:=/dev/ttyACM0 serial_port_sensors:=/dev/ttyUSB1
```

Vérifier que Nav2 est opérationnel :

```bash
ros2 control list_controllers
ros2 topic echo /scan --once
ros2 lifecycle list amcl
```

### 7. Envoyer un goal de navigation

Dans RViz2, utiliser l'outil **2D Goal Pose** (raccourci `G`) pour définir
une position cible dans la carte.

En ligne de commande :

```bash
# Aller en (0.2, 0.0), orientation 0 rad
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{ pose: { header: { frame_id: 'map' },
             pose: { position: { x: 0.2, y: 0.0 },
                     orientation: { w: 1.0 } } } }"
```

Surveiller la progression :

```bash
ros2 topic echo /diff_drive_controller/cmd_vel
ros2 topic echo /diff_drive_controller/odom
```

### 8. Réglages si ça ne fonctionne pas

| Symptôme | Cause probable | Correctif |
|---|---|---|
| Robot ne bouge pas | AMCL non localisé | Utiliser **2D Pose Estimate** dans RViz pour forcer la pose initiale |
| Robot tourne en boucle | `lookahead_dist` trop grand | Réduire à `0.10` |
| Planificateur échoue | Pose cible dans un mur | Vérifier l'alignement de la carte réelle vs RViz |
| `/scan` vide en réel | Capteurs hors portée | Approcher le robot d'un mur avant de lancer Nav2 |

---

## Questions 📝

📝 AMCL utilise un filtre particulaire. Augmenter `max_particles` de 500 à 2000 :
quelle différence observez-vous sur la précision de la localisation ? Sur la charge CPU ?

📝 Quelle est la différence entre la `local_costmap` (frame `odom`) et
la `global_costmap` (frame `map`) ? Pourquoi ces deux frames différentes ?

📝 Lancer `ros2 run tf2_tools view_frames` pendant la navigation.
Vérifier que la chaîne `map → odom → base_footprint` est complète.
Qui publie chaque transform ?

📝 Avec seulement 3 capteurs à 15 cm de portée max, quelles sont les limites
de la localisation AMCL dans cette arène ? Dans quelles positions du robot
le filtre particulaire va-t-il diverger ?

📝 Conclure sur l'intérêt de `ros2_control` dans ce contexte :
le nœud `controller_server` de Nav2 est-il différent entre la simulation et le réel ?
