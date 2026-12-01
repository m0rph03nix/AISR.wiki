# TP5 - Navigation autonome (~2h)

Vous allez intégrer Nav2 sur le simplebot pour qu'il traverse seul un mini-entrepôt, dans Gazebo.
L'objectif est de comprendre comment brancher une pile de navigation complète sur un robot
`ros2_control`.

---

## Prérequis

TP4 terminé. Sauvegarder votre travail et mettre à jour le sujet, sur l'hôte (pas dans le conteneur) :

```bash
cd ~/student_ws/src
git add -A
git commit -m "Fin du TP4"
git subtree pull --prefix=AISR https://github.com/m0rph03nix/AISR.git master --squash
git push
```

Puis, dans le conteneur, recompiler : `colcon build --symlink-install`.

Le paquet `simplebot_warehouse` fournit le plateau : la carte, le monde Gazebo, les paramètres Nav2 et
le nœud `range_to_laserscan.py`. Les stations, en mètres dans le repère `map` :

![Plateau vu de dessus, avec les stations](img/tp5_plateau.png)

---

## Architecture

```mermaid
flowchart LR
    GOAL["Objectif RViz"] --> NAV2["Nav2"]
    NAV2 --> CMD["/diff_drive_controller/cmd_vel"]
    CMD --> HW["ros2_control\n(Gazebo)"]
    HW --> RANGE["/range_sensor_broadcaster_*/range"]
    RANGE --> R2S["range_to_laserscan.py"]
    R2S --> SCAN["/scan"]
    SCAN --> NAV2
    MAP["carte"] --> NAV2
```

Nav2 attend un `LaserScan`, alors que nos capteurs publient des `Range` : le nœud fourni
`range_to_laserscan.py` fait le lien. Le reste passe par les topics déjà en place depuis le TP2.

---

## Tâches ✏️

### 1. Préparer simplebot_bringup

💻 Ajouter à `package.xml` :

```xml
<exec_depend>simplebot_warehouse</exec_depend>
<exec_depend>nav2_bringup</exec_depend>
```

### 2. Lancer Nav2

💻 Créer `launch/nav2.launch.py`. Il réutilise les launch files des TP3 et TP4.

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription, TimerAction
from launch.conditions import IfCondition, UnlessCondition
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    bringup = get_package_share_directory('simplebot_bringup')
    warehouse = get_package_share_directory('simplebot_warehouse')
    nav2_bringup = get_package_share_directory('nav2_bringup')
    use_sim = LaunchConfiguration('use_sim')

    gazebo = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(os.path.join(bringup, 'launch', 'gazebo.launch.py')),
        launch_arguments={
            'world': os.path.join(warehouse, 'worlds', 'warehouse.sdf'),
            'rviz': 'false',
        }.items(),
        condition=IfCondition(use_sim),
    )

    hardware = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(os.path.join(bringup, 'launch', 'hardware.launch.py')),
        launch_arguments={'rviz': 'false'}.items(),
        condition=UnlessCondition(use_sim),
    )

    range_to_scan = Node(
        package='simplebot_warehouse',
        executable='range_to_laserscan.py',
        parameters=[{'use_sim_time': use_sim}],
    )

    nav2 = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(os.path.join(nav2_bringup, 'launch', 'bringup_launch.py')),
        launch_arguments={
            'map': os.path.join(warehouse, 'maps', 'warehouse.yaml'),
            'params_file': os.path.join(warehouse, 'config', 'nav2_params.yaml'),
            'use_sim_time': use_sim,
        }.items(),
    )

    rviz = Node(
        package='rviz2',
        executable='rviz2',
        arguments=['-d', os.path.join(nav2_bringup, 'rviz', 'nav2_default_view.rviz')],
        parameters=[{'use_sim_time': use_sim}],
    )

    return LaunchDescription([
        DeclareLaunchArgument('use_sim', default_value='true'),
        gazebo,
        hardware,
        range_to_scan,
        # On laisse les contrôleurs démarrer avant Nav2
        TimerAction(period=5.0, actions=[nav2, rviz]),
    ])
```

💻 Compiler et lancer :

```bash
cd ~/student_ws
colcon build --packages-select simplebot_bringup
source install/setup.bash
ros2 launch simplebot_bringup nav2.launch.py
```

Sur un PC peu puissant, ajouter `gui:=false` pour lancer Gazebo sans sa fenêtre. Votre
`gazebo.launch.py` doit alors avoir l'argument `gui`, ajouté depuis le TP3 : reprendre les
lignes qui le concernent dans le code du [TP3](TP3_gazebo) : `PythonExpression`, `gz_options`
et `DeclareLaunchArgument("gui", ...)`.

### 3. Vérifier la chaîne

💻 Attendre que le terminal affiche `Managed nodes are active` : Nav2 est prêt. Vérifier ensuite :

```bash
ros2 control list_controllers
ros2 topic echo /scan --once
ros2 lifecycle get /amcl
```

💻 Dans RViz, le robot doit apparaître sur la base, dans la carte. Sinon, utiliser **2D Pose Estimate**.

### 4. Envoyer des objectifs

💻 Dans RViz, utiliser **Nav2 Goal**, ou en ligne de commande :

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: map}, pose: {position: {x: 0.76, y: 0.38}, orientation: {w: 1.0}}}}"
```

💻 Essayer plusieurs stations. Vers la zone 1, on doit obtenir ceci : le chemin en vert, et en rose l'inflation
de la costmap autour des murs, que le planificateur évite.

![Nav2 en route vers la zone 1](img/tp5_nav2.png)

📝 Faire la même capture avec votre robot, vers une autre station.

---

## Questions 📝

📝 Pendant la navigation, lancer `rqt_graph`. Veillez à choisir **Nodes/Topics (all)** et décocher **tf** dans
  **Hide** : sinon, `/tf` n'apparaît pas.

  - Quels nœuds publient sur `/tf` ?
  - Pour chacun, chercher dans sa documentation quelle transformation il publie, et quel paramètre l'active.
  - Lancer `ros2 run tf2_tools view_frames` et ouvrir le PDF.
  - A partir de toutes ces informations, qui publie `map → odom` et qui publie `odom → base_footprint` ? :warning: Attention, on parle de la TF odom et non du topic odom




📝 Nav2 a-t-il besoin de savoir que le robot est simulé ? Quels topics utilise-t-il pour se déplacer ?

---

## Bonus : sur le robot réel

Si le robot et le plateau sont disponibles :

🔧 Poser le robot sur la base du plateau, tourné comme dans la simulation.

💻 Lancer la navigation sur le robot réel :

```bash
ros2 launch simplebot_bringup nav2.launch.py use_sim:=false \
  dynamixel_port:=/dev/ttyACM0 serial_port_sensors:=/dev/ttyUSB0
```

📝 Qu'avez-vous dû modifier pour passer au robot réel ?
