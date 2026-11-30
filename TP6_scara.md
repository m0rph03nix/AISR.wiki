# TP6 - Livraison (~2h)

Le robot sait se déplacer seul. Il faut maintenant le faire travailler avec le poste de chargement :
un bras qui pose une pièce dans le godet du robot.

Considérez que le poste vient d'une autre équipe. Il vous est livré tel quel, dans le paquet
`scara_station`, et vous n'avez pas à savoir comment il fonctionne : comme tout sous-système, il
expose une interface, ici un seul service.

| Service | Type | Effet |
|---|---|---|
| `/station/load_coin` | `std_srvs/Trigger` | Pose la pièce suivante dans le godet, `success` indique si tout s'est bien passé |

Il n'y aura pas forcement de bras dans la salle. Le mode simulé du poste vous permet de travailler sans lui.

⚠️ En mode simulé, le bras n'est pas dans Gazebo et aucune pièce n'est réellement transportée : les
pièces sont une simple liste de positions, et le poste répond même si le robot n'est pas sous le bras.
Seule l'interface est vraie, comme pour le mockup du TP2.

---

## Architecture

```mermaid
flowchart LR
    DELIVERY["delivery.py"] --> NAV2["Nav2"]
    DELIVERY -->|"/station/load_coin"| STATION

    NAV2 --> ROBOT["simplebot"]

    subgraph STATION["Poste de chargement"]
        NODE["station_node.py"] --> ARM["bras SCARA"]
    end
```

`delivery.py` coordonne les deux sous-systèmes, sans rien connaître de leur fonctionnement interne.

---

## Tâches ✏️

### 1. Tester le poste

💻 Lancer le poste en mode simulé :

```bash
ros2 launch scara_station scara.launch.py
```

💻 Dans un autre terminal, appeler le service plusieurs fois :

```bash
ros2 service call /station/load_coin std_srvs/srv/Trigger
```

📝 Que répond le poste au cinquième appel ?

### 2. Écrire la livraison

Le paquet `simplebot_warehouse` fournit la classe `Robot`, qui regroupe les actions du robot :

| Méthode | Effet |
|---|---|
| `go_to(nom)` | Va à une station (`'poste'`, `'zone 1'`, `'zone 2'`, `'base'`) et renvoie `True` à l'arrivée |
| `dock()` | Se place sous le bras |
| `leave_dock()` | Sort de l'alcôve en marche arrière |
| `load_coin()` | Appelle `/station/load_coin` et renvoie `True` si la pièce est chargée |

La mission à écrire, pour `ORDERS = ['zone 1', 'zone 2']` :

![Mission de livraison sur le plateau](img/tp6_mission.png)

💻 Créer `scripts/delivery.py` dans `simplebot_bringup` :

```python
#!/usr/bin/env python3
import rclpy
from simplebot_warehouse.robot import Robot

ORDERS = ['zone 1', 'zone 2']


def main():
    rclpy.init()
    robot = Robot()

    # À compléter : pour chaque zone de ORDERS, aller au poste, se placer sous le bras,
    # charger une pièce, sortir de l'alcôve, puis livrer la zone.
    # À la fin, revenir à la base.

    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

💻 Ajouter à `package.xml` et `CMakeLists.txt` de `simplebot_bringup` :

```xml
<exec_depend>nav2_simple_commander</exec_depend>
```

```cmake
install(PROGRAMS scripts/delivery.py
  DESTINATION lib/${PROJECT_NAME})
```

💻 Lancer dans trois terminaux :

```bash
ros2 launch simplebot_bringup nav2.launch.py
ros2 launch scara_station scara.launch.py
ros2 run simplebot_bringup delivery.py --ros-args -p use_sim_time:=true
```

### 3. Gérer une rupture de stock

💻 Le poste n'a que quatre pièces. `load_coin()` renvoie `False` quand il n'en a plus : modifier
`delivery.py` pour que le robot rentre alors à la base. Tester avec plus de commandes dans `ORDERS`.

📝 Pourquoi cette décision est-elle dans la mission plutôt que dans le poste ?

### 4. Changer la commande du bras

💻 L'équipe du poste livre une nouvelle version, où le bras est piloté par MoveIt. Relancer le poste
avec cette version, sans toucher à votre code :

```bash
ros2 launch scara_station scara.launch.py backend:=moveit
```

💻 Relancer `delivery.py`.

📝 Qu'avez-vous dû changer dans votre mission ? Pourquoi ?

### 5. Prendre en main MoveIt

💻 Laisser le poste tourner avec `backend:=moveit`, et ouvrir RViz :

```bash
ros2 launch scara_station moveit_rviz.launch.py
```

ℹ️ Deux messages en rouge sont normaux : `No 3D sensor plugin(s) defined for octomap updates` côté
poste, et `Action server: /recognize_objects not available` côté RViz. Ce poste n'utilise ni caméra
3D ni reconnaissance d'objets.

💻 Dans le panneau **MotionPlanning**, déplacer l'effecteur, cliquer sur **Plan**, puis sur **Execute**.

![Panneau MotionPlanning et bras SCARA dans RViz](img/tp6_moveit.png)

📝 Lire les méthodes `move` et `move_with_moveit` de `scara_arm.py`. Dans le premier cas, votre code
calcule les angles. Que demande-t-on à MoveIt dans le second ? Dans quels cas sa mise en place se
justifie-t-elle ?

## Bilan du projet 📝

📝 Le poste simulé ne déplace aucune pièce. Qu'est-ce que votre mission a réellement validé, et que
faudra-t-il encore vérifier sur le matériel ?

📝 Reprendre les contraintes de la [page d'accueil](Home) : le matériel rare, le risque d'erreur et
les sous-systèmes d'origines différentes. Pour chacune, quel choix d'architecture y répond ?

📝 Dans un atelier réel, quels éléments de cette architecture garderiez-vous, et lesquels faudrait-il
remplacer ?

📝 `ros2_control` et le service `/station/load_coin` cachent tous les deux des détails. Quel point
commun voyez-vous entre ces deux niveaux d'abstraction ?

---

## Bonus : sur le matériel

Si le robot, le plateau et le bras sont disponibles. Le bras est au fond de l'alcôve, et le godet à
l'avant du robot.

⚠️ Le bras utilise les mêmes ID Dynamixel (1 et 2) que les roues : il garde son propre adaptateur USB.

🔧 Poser le robot sur la base du plateau, et brancher les adaptateurs du robot et du bras.

💻 Lancer la navigation, le poste réel et la mission :

```bash
ros2 launch simplebot_bringup nav2.launch.py use_sim:=false \
  dynamixel_port:=/dev/ttyACM0 serial_port_sensors:=/dev/ttyUSB0
ros2 launch scara_station scara.launch.py hardware_type:=real \
  dynamixel_port:=/dev/ttyUSB1 magnet_port:=/dev/ttyACM1
ros2 run simplebot_bringup delivery.py
```
