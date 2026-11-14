# TP1 - Description URDF du simplebot (~2h)

Commençons par créer un même modèle du robot.

Pour cela on va créer le paquet `simplebot_description` qui contiendra le modèle URDF du robot, fichier par fichier. Voici le résultat attendu :

![Modèle URDF à obtenir](img/urdf_simple.png)

---

## Comprendre la structure multi-fichiers xacro

Le modèle est découpé en plusieurs fichiers `.xacro`, un par partie du robot, que le fichier
principal rassemble. Structure à obtenir :

```
simplebot_description/
├── CMakeLists.txt
├── package.xml
└── urdf/
    ├── common.xacro                     # matériaux et macros d'inertie
    ├── mobile_base.xacro                # châssis, roues, roulette
    ├── sensors.xacro                    # frames des capteurs Sharp
    ├── ros2_control_mockup.urdf.xacro   # interfaces ros2_control - mockup
    ├── ros2_control_gazebo.urdf.xacro   # interfaces ros2_control - Gazebo
    ├── ros2_control_hardware.urdf.xacro # interfaces ros2_control - hardware
    └── simplebot.urdf.xacro             # fichier principal, inclut tout
```

Les trois fichiers `ros2_control_*` décrivent le matériel du robot : 
- "fake" au TP2, 
- simulé au TP3, 
- réel au TP4. 

Le fichier principal choisit lequel inclure, selon l'argument `hardware_type`.

---

## Tâches ✏️

### 1. Créer le paquet et récupérer les dépendances

💻 Créer le paquet :

```bash
cd ~/student_ws/src
ros2 pkg create simplebot_description --build-type ament_cmake
```

💻 Supprimer les dossiers `src/` et `include/` (paquet de description uniquement).
Créer les dossiers `urdf/` et `launch/`.

Les paquets fournis (capteurs Sharp, plateau, bras) sont déjà dans votre workspace, voir la
[mise en place](Home#mise-en-place).

💻 Dans `package.xml`, déclarer ce dont le paquet a besoin à l'exécution :

```xml
<exec_depend>rangingrob_description</exec_depend>
<exec_depend>xacro</exec_depend>
<exec_depend>robot_state_publisher</exec_depend>
<exec_depend>joint_state_publisher_gui</exec_depend>
<exec_depend>rviz2</exec_depend>
```

### 2. CMakeLists.txt

💻 Ajouter ces lignes à `CMakeLists.txt`. Sans elles, `colcon build` ne copie pas les fichiers `urdf` et `launch`, et ROS ne les trouve
pas :

```cmake
install(DIRECTORY urdf launch
  DESTINATION share/${PROJECT_NAME}
)
```

### 3. common.xacro - Matériaux et macros d'inertie

💻 Ce fichier est fourni. Il contient les matériaux (couleurs) et trois macros d'inertie (boîte,
cylindre, sphère) utilisés par les autres fichiers. Créer `urdf/common.xacro` :

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <material name="grey">
    <color rgba="0.7 0.7 0.7 1"/>
  </material>
  <material name="black">
    <color rgba="0.1 0.1 0.1 1"/>
  </material>

  <xacro:macro name="inertia_box" params="m x y z">
    <inertial>
      <mass value="${m}"/>
      <inertia
        ixx="${m/12.0*(y*y+z*z)}" ixy="0" ixz="0"
        iyy="${m/12.0*(x*x+z*z)}" iyz="0"
        izz="${m/12.0*(x*x+y*y)}"/>
    </inertial>
  </xacro:macro>

  <xacro:macro name="inertia_cylinder" params="m r h">
    <inertial>
      <mass value="${m}"/>
      <inertia
        ixx="${m/12.0*(3*r*r+h*h)}" ixy="0" ixz="0"
        iyy="${m/12.0*(3*r*r+h*h)}" iyz="0"
        izz="${m/2.0*r*r}"/>
    </inertial>
  </xacro:macro>

  <xacro:macro name="inertia_sphere" params="m r">
    <inertial>
      <mass value="${m}"/>
      <inertia
        ixx="${0.4*m*r*r}" ixy="0" ixz="0"
        iyy="${0.4*m*r*r}" iyz="0"
        izz="${0.4*m*r*r}"/>
    </inertial>
  </xacro:macro>

</robot>
```

📝 Que se passe-t-il dans Gazebo si un link n'a pas de balise `<inertial>` ?

### 4. mobile_base.xacro - Châssis et roues

Créer `urdf/mobile_base.xacro`. Le robot est une base différentielle composée de :

```mermaid
flowchart TB
    BF["base_footprint\n(repère sol, sans géométrie)"]
    BL["base_link\nchâssis 20 × 15 × 8 cm"]
    LW["left_wheel\ncylindre r=3.5 cm"]
    RW["right_wheel\ncylindre r=3.5 cm"]
    CL["caster_link\nsphère r=1.5 cm"]

    BF -->|"fixed · z=+0.035 m"| BL
    BL -->|"left_wheel_joint\ncontinuous · axis Y"| LW
    BL -->|"right_wheel_joint\ncontinuous · axis Y"| RW
    BL -->|"caster_joint · fixed"| CL
```

Dimensions clés, reprises en propriétés xacro dans le fichier :

| Paramètre | Valeur |
|---|---|
| Châssis (L × l × h) | 0.20 × 0.15 × 0.08 m |
| Rayon des roues | 0.035 m |
| Épaisseur des roues | 0.020 m |
| Écartement roues (axe à axe) | 0.17 m |
| Rayon roulette | 0.015 m |

💻 Le fichier est donné ci-dessous, à compléter aux endroits marqués `TODO`. La roulette n'y est pas
encore : vous l'écrirez entièrement à la section 8.

- `base_footprint` est au sol, sans géométrie. `base_link` est au niveau de l'axe des roues.
- Le châssis `base_link` est complet : servez-vous en comme modèle. Son visuel et sa collision sont
  décalés de `z=+0.02`, sinon il traverserait le sol.
- Les deux roues sont décrites par une seule macro `wheel`, appelée deux fois.
- Roues : le visuel est un cylindre, mais la **collision est une sphère** de même rayon. Elle touche
  le sol en un point, comme une vraie roue. Avec un cylindre, le robot tournerait mal dans Gazebo :
  vous le vérifierez au TP3.

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:property name="wheel_radius" value="0.035"/>
  <xacro:property name="wheel_width" value="0.020"/>
  <xacro:property name="wheel_separation" value="0.17"/>
  <xacro:property name="caster_radius" value="0.015"/>

  <link name="base_footprint"/>

  <link name="base_link">
    <visual>
      <origin xyz="0 0 0.02"/>
      <geometry>
        <box size="0.20 0.15 0.08"/>
      </geometry>
      <material name="grey"/>
    </visual>
    <collision>
      <origin xyz="0 0 0.02"/>
      <geometry>
        <box size="0.20 0.15 0.08"/>
      </geometry>
    </collision>
    <xacro:inertia_box m="0.8" x="0.20" y="0.15" z="0.08"/>
  </link>

  <joint name="base_joint" type="fixed">
    <parent link="base_footprint"/>
    <child link="base_link"/>
    <origin xyz="0 0 TODO"/>  <!-- hauteur de l'axe des roues -->
  </joint>

  <xacro:macro name="wheel" params="side y">
    <link name="${side}_wheel">
      <visual>
        <!-- Un cylindre URDF est dressé selon z : on le couche selon y -->
        <origin rpy="${pi/2} 0 0"/>
        <geometry>
          <cylinder radius="${wheel_radius}" length="${wheel_width}"/>
        </geometry>
        <material name="black"/>
      </visual>
      <collision>
        <!-- TODO : une sphère de même rayon que la roue -->
      </collision>
      <xacro:inertia_cylinder m="0.1" r="${wheel_radius}" h="${wheel_width}"/>
    </link>

    <joint name="${side}_wheel_joint" type="TODO">  <!-- une roue tourne sans fin -->
      <parent link="base_link"/>
      <child link="${side}_wheel"/>
      <origin xyz="0 ${y} 0"/>
      <axis xyz="TODO"/>
    </joint>
  </xacro:macro>

  <xacro:wheel side="left" y="TODO"/>   <!-- utiliser wheel_separation -->
  <xacro:wheel side="right" y="TODO"/>

</robot>
```

### 5. sensors.xacro - Capteurs Sharp

Trois capteurs Sharp sont reliés à `base_link` par des joints `fixed` :

| Frame | xyz (m) | Orientation |
|---|---|---|
| `sharp_left_frame` | 0.10 0.07 0.03 | +60 degrés (`rpy="0 0 1.0472"`) |
| `sharp_right_frame` | 0.10 -0.07 0.03 | -60 degrés (`rpy="0 0 -1.0472"`) |
| `sharp_center_frame` | 0.10 0 0.03 | droit devant (`rpy="0 0 0"`) |

![Repères du robot vus de dessus : l'axe x des Sharp, en rouge, donne la direction de mesure](img/tp1_tf.png)

📝 Les capteurs latéraux sont à ±60 degrés pour voir les murs d'un couloir de 36 cm.
Calculer la distance mesurée par `sharp_left` quand le robot est centré, puis la comparer à la
portée du capteur. Que se passerait-il à ±45 degrés, ou dans un couloir de 42 cm ?

💻 Créer `urdf/sensors.xacro` ci-dessous. La macro `sharp` est fournie, et le capteur central est
déjà placé. Compléter les deux capteurs latéraux à partir du tableau.

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:macro name="sharp" params="name y yaw">
    <link name="${name}_frame">
      <visual>
        <!-- Place le mesh sur le repère du capteur -->
        <origin xyz="-0.022073 -0.000618 -0.018921" rpy="0 0 1.5708"/>
        <geometry>
          <mesh filename="package://rangingrob_description/mesh/sharp_gp2y0a51sk0f.stl"
                scale="0.001 0.001 0.001"/>
        </geometry>
      </visual>
    </link>

    <joint name="${name}_joint" type="fixed">
      <parent link="base_link"/>
      <child link="${name}_frame"/>
      <origin xyz="0.10 ${y} 0.03" rpy="0 0 ${yaw}"/>
    </joint>
  </xacro:macro>

  <xacro:sharp name="sharp_center" y="0" yaw="0"/>
  <!-- TODO : sharp_left et sharp_right -->

</robot>
```

Le mesh STL du capteur est fourni par le paquet `rangingrob_description`. Il est en millimètres,
d'où le `scale` qui corrige le facteur 1000.

### 6. simplebot.urdf.xacro - Fichier principal

💻 Créer `urdf/simplebot.urdf.xacro` :

```xml
<?xml version="1.0"?>
<robot name="simplebot" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:arg name="hardware_type" default="mockup"/>

  <xacro:include filename="$(find simplebot_description)/urdf/common.xacro"/>
  <xacro:include filename="$(find simplebot_description)/urdf/mobile_base.xacro"/>
  <xacro:include filename="$(find simplebot_description)/urdf/sensors.xacro"/>

  <xacro:include filename="$(find simplebot_description)/urdf/ros2_control_$(arg hardware_type).urdf.xacro"/>

</robot>
```

💻 Le fichier `ros2_control_mockup.urdf.xacro` ne sera écrit qu'au TP2, mais xacro refuse d'inclure un fichier absent. Créer dès maintenant une version presque vide de `urdf/ros2_control_mockup.urdf.xacro` contenant :

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro"/>
```

### 7. Afficher le robot dans RViz

Ce launch file est fourni. Il génère l'URDF avec xacro, puis lance :
- `robot_state_publisher`, qui publie les repères du robot à partir de l'URDF
- `joint_state_publisher_gui`, pour bouger les roues avec des curseurs
- `rviz2`

💻 Créer `launch/display.launch.py` :

```python
import os

import xacro
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    xacro_file = os.path.join(get_package_share_directory('simplebot_description'),
                              'urdf', 'simplebot.urdf.xacro')
    robot_desc = xacro.process_file(xacro_file, mappings={'hardware_type': 'mockup'}).toxml()

    return LaunchDescription([
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            parameters=[{'robot_description': robot_desc}],
        ),
        Node(package='joint_state_publisher_gui', executable='joint_state_publisher_gui'),
        Node(package='rviz2', executable='rviz2'),
    ])
```

💻 Compiler et lancer :

```bash
cd ~/student_ws
colcon build --packages-select rangingrob_description simplebot_description
source install/setup.bash
ros2 launch simplebot_description display.launch.py
```

💻 Dans RViz, choisir `base_footprint` comme Fixed Frame, puis ajouter les affichages `RobotModel`
(topic `/robot_description` et Alpha à `0.8`) et `TF` (ajuster "Marker Scale" à `0.2`).

📝 Faire une capture d'écran de votre robot dans RViz avec les axes TF visibles, et la comparer à celle de la section 5.

### 8. Ajouter la roulette

💻 À vous d'écrire, dans `mobile_base.xacro`, le link `caster_link` et le joint `caster_joint`, en vous inspirant de `base_link` et des roues :
- une sphère de rayon `caster_radius`, en visuel et en collision, de masse 0,02 kg
- à l'arrière du châssis, en `xyz="-0.08 0 -0.02"` par rapport à `base_link`
- elle n'est pas motorisée : quel type de joint choisir ?

💻 Relancer `display.launch.py` : la roulette doit toucher le sol au même niveau que les roues.

### 9. Vérifier le modèle

💻 Vérifier l'URDF généré :

```bash
xacro $(ros2 pkg prefix simplebot_description)/share/simplebot_description/urdf/simplebot.urdf.xacro \
  hardware_type:=mockup | check_urdf /dev/stdin
```

Pour aller plus loin, `ros2 run tf2_tools view_frames` dessine l'arbre des repères dans un PDF, pendant que `display.launch.py` tourne.

📝 Combien y a-t-il de liens dans votre modèle ? Listez-les et expliquez le rôle de chacun.
