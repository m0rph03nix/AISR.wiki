# TP1 - Description URDF du simplebot (~4h)

Tout le monde doit partager le même modèle du robot : c'est le point de départ du projet.

L'objectif est de créer le paquet `simplebot_description` qui contient le modèle URDF
du robot, fichier par fichier. Le résultat attendu :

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

Les trois fichiers `ros2_control_*` décrivent le matériel du robot : faux au TP2, simulé au TP3, réel
au TP4. Le fichier principal choisit lequel inclure, selon l'argument `hardware_type`.

---

## Tâches ✏️

### 1. Créer le paquet et récupérer les dépendances

```bash
cd ~/student_ws/src
ros2 pkg create simplebot_description --build-type ament_cmake
```

Supprimer les dossiers `src/` et `include/` (paquet de description uniquement).
Créer les dossiers `urdf/` et `launch/`.

Les paquets fournis (capteurs Sharp, plateau, bras) sont déjà dans votre workspace, voir la
[mise en place](Home#mise-en-place).

Dans `package.xml`, déclarer ce dont le paquet a besoin à l'exécution :

```xml
<exec_depend>rangingrob_description</exec_depend>
<exec_depend>xacro</exec_depend>
<exec_depend>robot_state_publisher</exec_depend>
<exec_depend>joint_state_publisher_gui</exec_depend>
<exec_depend>rviz2</exec_depend>
```

### 2. CMakeLists.txt

Sans ces lignes, `colcon build` ne copie pas les fichiers `urdf` et `launch`, et ROS ne les trouve
pas :

```cmake
install(DIRECTORY urdf launch
  DESTINATION share/${PROJECT_NAME}
)
```

### 3. common.xacro - Matériaux et macros d'inertie

Créer `urdf/common.xacro` contenant :
- Les définitions de matériaux (couleurs) utilisés par les autres fichiers
- Des macros xacro pour les inerties (boîte, cylindre, sphère)

Exemple de macro d'inertie pour une boîte :

```xml
<xacro:macro name="inertia_box" params="m x y z">
  <inertial>
    <mass value="${m}"/>
    <inertia
      ixx="${m/12.0*(y*y+z*z)}" ixy="0" ixz="0"
      iyy="${m/12.0*(x*x+z*z)}" iyz="0"
      izz="${m/12.0*(x*x+y*y)}"/>
  </inertial>
</xacro:macro>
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

Dimensions clés à utiliser comme propriétés xacro :

| Paramètre | Valeur |
|---|---|
| Châssis (L × l × h) | 0.20 × 0.15 × 0.08 m |
| Rayon des roues | 0.035 m |
| Épaisseur des roues | 0.020 m |
| Écartement roues (axe à axe) | 0.17 m |
| Rayon roulette | 0.015 m |

Points d'attention :
- `base_footprint` est au sol, sans géométrie. `base_link` est au niveau de l'axe des roues.
- Décaler le visuel et la collision du châssis de `z=+0.02`, sinon il traverse le sol.
- Roulette à l'arrière : `caster_joint` en `xyz="-0.08 0 -0.02"`, de type `fixed`.
- Roues : joints `continuous`, axe `0 1 0`.
- Roues : le visuel est un cylindre, mais la **collision est une sphère** de même rayon. Elle touche
  le sol en un point, comme une vraie roue. Avec un cylindre, le robot tournerait mal dans Gazebo :
  vous le vérifierez au TP3.

### 5. sensors.xacro - Capteurs Sharp

Créer `urdf/sensors.xacro` avec trois frames Sharp, reliées à `base_link` par des joints `fixed` :

| Frame | xyz (m) | Orientation |
|---|---|---|
| `sharp_left_frame` | 0.10 0.07 0.03 | +60 degrés (`rpy="0 0 1.0472"`) |
| `sharp_right_frame` | 0.10 -0.07 0.03 | -60 degrés (`rpy="0 0 -1.0472"`) |
| `sharp_center_frame` | 0.10 0 0.03 | droit devant (`rpy="0 0 0"`) |

![Repères du robot vus de dessus : l'axe x des Sharp, en rouge, donne la direction de mesure](img/tp1_tf.png)

📝 Les capteurs latéraux sont à ±60 degrés pour voir les murs d'un couloir de 36 cm.
Calculer la distance mesurée par `sharp_left` quand le robot est centré, puis la comparer à la
portée du capteur. Que se passerait-il à ±45 degrés, ou dans un couloir de 42 cm ?

Le mesh STL du capteur est fourni par le paquet `rangingrob_description` :

```xml
<geometry>
  <mesh filename="package://rangingrob_description/mesh/sharp_gp2y0a51sk0f.stl"
        scale="0.001 0.001 0.001"/>
</geometry>
```

Le STL est en millimètres, d'où le `scale`. Cet `origin` place le mesh sur le repère du capteur :

```xml
<origin xyz="-0.022073 -0.000618 -0.018921" rpy="0 0 1.5708"/>
```

### 6. simplebot.urdf.xacro - Fichier principal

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

Le fichier `ros2_control_mockup.urdf.xacro` ne sera écrit qu'au TP2, mais xacro refuse d'inclure un
fichier absent. Créer dès maintenant une version presque vide :

```bash
cat > urdf/ros2_control_mockup.urdf.xacro <<'EOF'
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro"/>
EOF
```

Tester le modèle :

```bash
cd ~/student_ws
colcon build --packages-select rangingrob_description simplebot_description
source install/setup.bash
ros2 launch urdf_tutorial display.launch.py \
  model:=$(ros2 pkg prefix simplebot_description)/share/simplebot_description/urdf/simplebot.urdf.xacro
```

### 7. Créer un launch file de visualisation

Créer `simplebot_description/launch/display.launch.py` qui :
- Génère l'URDF avec xacro (argument `hardware_type:=mockup`)
- Lance `robot_state_publisher`
- Lance `joint_state_publisher_gui` (pour manipuler les joints en temps réel)
- Lance `rviz2`

```python
import os

import xacro
from ament_index_python.packages import get_package_share_directory
from launch_ros.actions import Node

xacro_file = os.path.join(get_package_share_directory('simplebot_description'),
                          'urdf', 'simplebot.urdf.xacro')
robot_desc = xacro.process_file(xacro_file, mappings={'hardware_type': 'mockup'}).toxml()
```

📝 Faire une capture d'écran de votre robot dans RViz avec les axes TF visibles, et la comparer à
celle de la section 5.

### 8. Vérifier le modèle

Laisser `display.launch.py` tourner dans un autre terminal : `view_frames` écoute le robot en
fonctionnement.

```bash
# Afficher l'arbre de frames TF (système en cours d'exécution requis)
ros2 run tf2_tools view_frames

# Vérifier le URDF brut
xacro $(ros2 pkg prefix simplebot_description)/share/simplebot_description/urdf/simplebot.urdf.xacro \
  hardware_type:=mockup | check_urdf /dev/stdin
```

📝 Combien y a-t-il de liens dans votre modèle ? Listez-les et expliquez le rôle de chacun.
