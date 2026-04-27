# TP1 - Description URDF du simplebot (~4h)

L'objectif est de creer le paquet `simplebot_description` qui contient le modele URDF
du robot. Vous partirez de zero en construisant le modele fichier par fichier.

---

## Comprendre la structure multi-fichiers xacro

Un URDF complexe est decoupe en plusieurs fichiers `.xacro` inclus les uns dans les autres.
Cela permet de reutiliser des pieces (base mobile, capteurs) et de maintenir chaque partie
independamment.

Structure cible du paquet :

```
simplebot_description/
├── CMakeLists.txt
├── package.xml
└── urdf/
    ├── common.xacro                     # materiaux et macros d'inertie
    ├── mobile_base.xacro                # chassis, roues, roulette
    ├── sensors.xacro                    # frames des capteurs Sharp
    ├── ros2_control_mockup.urdf.xacro   # interfaces ros2_control - mockup
    ├── ros2_control_gazebo.urdf.xacro   # interfaces ros2_control - Gazebo
    ├── ros2_control_hardware.urdf.xacro # interfaces ros2_control - hardware
    └── simplebot.urdf.xacro             # fichier principal, inclut tout
```

💡 Le fichier principal `simplebot.urdf.xacro` prend un argument `hardware_type`
(mockup | gazebo | hardware) et inclut le bloc `ros2_control` correspondant.

---

## Taches ✏️

### 1. Creer le paquet

```bash
cd ~/ws2026/simproto/src
ros2 pkg create simplebot_description --build-type ament_cmake
```

Supprimer les dossiers `src/` et `include/` (paquet de description uniquement).
Creer le dossier `urdf/`.

### 2. common.xacro - Materiaux et macros d'inertie

Creer `urdf/common.xacro` contenant :
- Les definitions de materiaux (couleurs) utilises par les autres fichiers
- Des macros xacro pour les inerties (boite, cylindre, sphere)

Exemple de macro d'inertie pour une boite :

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

📝 Pourquoi fournir des macros d'inertie ? Quel probleme se passe-t-il si on oublie
les balises `<inertial>` sur un link dans Gazebo ?

### 3. mobile_base.xacro - Chassis et roues

Creer `urdf/mobile_base.xacro`. Le robot est une base differentielle :

```
      [L]  [R]      <- roues motrices (continues)
   ___________
  |           |
  |  base_link|     <- chassis 20cm x 15cm x 8cm
  |___________|
     [caster]       <- roulette avant passive (joint fixe)
```

Dimensions cles a utiliser comme proprietes xacro :

| Parametre | Valeur |
|---|---|
| Chassis (L x l x h) | 0.20 x 0.15 x 0.08 m |
| Rayon des roues | 0.035 m |
| Epaisseur des roues | 0.020 m |
| Ecartement roues (axe a axe) | 0.17 m |
| Rayon roulette | 0.015 m |

Points d'attention :
- `base_footprint` (link sans geometrie) doit etre le parent de `base_link`, a hauteur du sol
- `base_link` est a la hauteur de l'axe des roues (z = rayon des roues)
- Les joints des roues sont de type `continuous` avec axis `0 1 0`
- La roulette est un joint `fixed` (pas de controle)

Tester le modele minimal avec :

```bash
ros2 launch urdf_tutorial display.launch.py model:=$(ros2 pkg prefix simplebot_description)/share/simplebot_description/urdf/simplebot.urdf.xacro
```

⚠️ `simplebot.urdf.xacro` doit exister (meme vide sauf les includes) pour cette commande.

### 4. sensors.xacro - Capteurs Sharp

Creer `urdf/sensors.xacro` avec trois frames Sharp :
- `sharp_left_frame`   : avant-gauche, oriente a +45 deg (rpy="0 0 0.7854")
- `sharp_right_frame`  : avant-droit,  oriente a -45 deg (rpy="0 0 -0.7854")
- `sharp_center_frame` : avant-centre, oriente droit devant (rpy="0 0 0")

Le mesh STL du capteur est fourni par le paquet `rangingrob_description` :

```xml
<geometry>
  <mesh filename="package://rangingrob_description/mesh/sharp_gp2y0a51sk0f.stl"
        scale="0.001 0.001 0.001"/>
</geometry>
```

L'`origin` du visuel compense le decalage du centre du mesh (valeurs tirees de rangingrob) :

```xml
<origin xyz="-0.022073 -0.000618 -0.018921" rpy="0 0 1.5708"/>
```

💡 Le STL est en millimetres (fichier CAD), d'ou le `scale="0.001 0.001 0.001"`.

### 5. simplebot.urdf.xacro - Fichier principal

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

💡 La derniere ligne utilise la substitution xacro dans le nom de fichier pour inclure
automatiquement le bon bloc `ros2_control` selon l'argument `hardware_type`.

### 6. CMakeLists.txt

Ajouter le dossier `urdf` a l'installation :

```cmake
install(DIRECTORY urdf
  DESTINATION share/${PROJECT_NAME}
)
```

### 7. Creer un launch file de visualisation

Creer `simplebot_description/launch/display.launch.py` qui :
- Genere l'URDF avec xacro (argument `hardware_type:=mockup`)
- Lance `robot_state_publisher`
- Lance `joint_state_publisher_gui` (pour manipuler les joints en temps reel)
- Lance `rviz2`

```python
import xacro
from ament_index_python.packages import get_package_share_directory
from launch_ros.actions import Node

xacro_file = os.path.join(get_package_share_directory('simplebot_description'),
                          'urdf', 'simplebot.urdf.xacro')
robot_desc = xacro.process_file(xacro_file, mappings={'hardware_type': 'mockup'}).toxml()
```

📝 Faire une capture d'ecran de votre robot dans RViz avec les axes TF visibles.
Verifier que `sharp_left_frame` et `sharp_right_frame` sont en diagonale a 45 deg,
et que `sharp_center_frame` pointe droit devant.

### 8. Verifier le modele

```bash
# Afficher la liste des frames
ros2 run tf2_tools view_frames

# Verifier le URDF brut
xacro $(ros2 pkg prefix simplebot_description)/share/simplebot_description/urdf/simplebot.urdf.xacro hardware_type:=mockup | check_urdf /dev/stdin
```

📝 Combien y a-t-il de liens dans votre modele ? Listez-les et expliquez le role de chacun.
