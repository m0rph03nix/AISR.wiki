# TP1 - Description URDF du simplebot (~4h)

L'objectif est de créer le paquet `simplebot_description` qui contient le modèle URDF
du robot. Vous partirez de zéro en construisant le modèle fichier par fichier.

---

## Comprendre la structure multi-fichiers xacro

Un URDF complexe est découpé en plusieurs fichiers `.xacro` inclus les uns dans les autres.
Cela permet de réutiliser des pièces (base mobile, capteurs) et de maintenir chaque partie
indépendamment.

Structure cible du paquet :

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

💡 Le fichier principal `simplebot.urdf.xacro` prend un argument `hardware_type`
(mockup | gazebo | hardware) et inclut le bloc `ros2_control` correspondant.

---

## Tâches ✏️

### 1. Créer le paquet et récupérer les dépendances

```bash
cd ~/ws2026/src
ros2 pkg create simplebot_description --build-type ament_cmake
```

Supprimer les dossiers `src/` et `include/` (paquet de description uniquement).
Créer le dossier `urdf/`.

Ajoutez les dépendances. Dans `~/ws2026/src` faites `git clone git@github.com:m0rph03nix/AISR.git` (récupérer les paquets en lien avec le sharp)

### 2. CMakeLists.txt

Ajouter le dossier `urdf` à l'installation avant toute compilation :

```cmake
install(DIRECTORY urdf
  DESTINATION share/${PROJECT_NAME}
)
```

⚠️ Cette étape est nécessaire pour que les commandes `ros2 pkg prefix` et
`get_package_share_directory` trouvent les fichiers après `colcon build`.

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

📝 Pourquoi fournir des macros d'inertie ? Quel problème se passe-t-il si on oublie
les balises `<inertial>` sur un link dans Gazebo ?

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
- `base_footprint` (link sans géométrie) doit être le parent de `base_link`, à hauteur du sol
- `base_link` est à la hauteur de l'axe des roues (z = rayon des roues)
- Les joints des roues sont de type `continuous` avec axis `0 1 0`
- La roulette est un joint `fixed` (pas de contrôle)

Tester le modèle minimal (après avoir complété la [section 2](#2-cmakeliststxt) et compilé) :

```bash
colcon build --packages-select simplebot_description 
source install/setup.bash
ros2 launch urdf_tutorial display.launch.py \
  model:=$(ros2 pkg prefix simplebot_description)/share/simplebot_description/urdf/simplebot.urdf.xacro
```

⚠️ Ce test nécessite que les sections 5 et 6 soient également terminées : xacro résout tous les `<xacro:include>` au moment du parsing, donc `sensors.xacro` et `simplebot.urdf.xacro` doivent exister.
De plus, `simplebot.urdf.xacro` inclut `ros2_control_mockup.urdf.xacro` (créé en TP2). Créer un fichier vide stub pour débloquer le test :
```bash
touch urdf/ros2_control_mockup.urdf.xacro
# Contenu minimal : <robot xmlns:xacro="http://www.ros.org/wiki/xacro"/>
```

### 5. sensors.xacro - Capteurs Sharp

Créer `urdf/sensors.xacro` avec trois frames Sharp :
- `sharp_left_frame`   : avant-gauche, orienté à +45 degrés (rpy="0 0 0.7854")
- `sharp_right_frame`  : avant-droit,  orienté à -45 degrés (rpy="0 0 -0.7854")
- `sharp_center_frame` : avant-centre, orienté droit devant  (rpy="0 0 0")

Le mesh STL du capteur est fourni par le paquet `rangingrob_description` :

```xml
<geometry>
  <mesh filename="package://rangingrob_description/mesh/sharp_gp2y0a51sk0f.stl"
        scale="0.001 0.001 0.001"/>
</geometry>
```

L'`origin` du visuel compense le décalage du centre du mesh (valeurs tirées de rangingrob) :

```xml
<origin xyz="-0.022073 -0.000618 -0.018921" rpy="0 0 1.5708"/>
```

💡 Le STL est en millimètres (fichier CAO), d'où le `scale="0.001 0.001 0.001"`.

⚠️ Le mesh est fourni par `rangingrob_description`. Ce paquet doit être buildé et sourcé pour que `robot_state_publisher` et RViz le trouvent :
```bash
colcon build --packages-select rangingrob_description
source install/setup.bash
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

💡 La dernière ligne utilise la substitution xacro dans le nom de fichier pour inclure
automatiquement le bon bloc `ros2_control` selon l'argument `hardware_type`.

### 7. Créer un launch file de visualisation

⚠️ Avant de compiler et tester ce launch file, ajouter `launch` à l'installation dans le [CMakeLists.txt (section 2)](#2-cmakeliststxt), sinon `get_package_share_directory` ne trouvera pas le fichier :
```cmake
install(DIRECTORY urdf launch
  DESTINATION share/${PROJECT_NAME}
)
```

Créer `simplebot_description/launch/display.launch.py` qui :
- Génère l'URDF avec xacro (argument `hardware_type:=mockup`)
- Lance `robot_state_publisher`
- Lance `joint_state_publisher_gui` (pour manipuler les joints en temps réel)
- Lance `rviz2`

```python
import xacro
from ament_index_python.packages import get_package_share_directory
from launch_ros.actions import Node

xacro_file = os.path.join(get_package_share_directory('simplebot_description'),
                          'urdf', 'simplebot.urdf.xacro')
robot_desc = xacro.process_file(xacro_file, mappings={'hardware_type': 'mockup'}).toxml()
```

📝 Faire une capture d'écran de votre robot dans RViz avec les axes TF visibles.
Vérifier que `sharp_left_frame` et `sharp_right_frame` sont en diagonale à 45 degrés,
et que `sharp_center_frame` pointe droit devant.

### 8. Vérifier le modèle

⚠️ `ros2 run tf2_tools view_frames` nécessite un système en cours d'exécution publiant les TF. Lancer d'abord `display.launch.py` (section 7) dans un autre terminal.

```bash
# Afficher l'arbre de frames TF (système en cours d'exécution requis)
ros2 run tf2_tools view_frames

# Vérifier le URDF brut
xacro $(ros2 pkg prefix simplebot_description)/share/simplebot_description/urdf/simplebot.urdf.xacro \
  hardware_type:=mockup | check_urdf /dev/stdin
```

📝 Combien y a-t-il de liens dans votre modèle ? Listez-les et expliquez le rôle de chacun.
