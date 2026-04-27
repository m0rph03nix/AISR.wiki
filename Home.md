# Architecture et integration de systemes robotiques 

Bienvenue sur le wiki des travaux pratiques **simplebot** du module
**Architecture et integration de systemes robotiques**.

L'objectif de ces TP est de construire pas a pas l'integration d'un robot differentiel
simple dans ROS2, en decouvrant comment `ros2_control` abstrait le hardware et permet de
passer sans modification de code d'une simulation a un robot reel.

---

## Le robot : simplebot

Base mobile differentielle equipee de :
- 2 roues motrices Dynamixel AX-12A
- 3 capteurs de proximite Sharp GP2Y0A51SK0F (2 en diagonale avant a 45 deg, 1 droit devant)

---

## Objectifs pedagogiques

- Modeliser un robot differentiel en URDF multi-fichiers (xacro)
- Comprendre la couche d'abstraction `ros2_control` (hardware interfaces, controllers)
- Tester le systeme sans materiel grace au mode mockup
- Integrer la simulation Gazebo Harmonic
- Deployer sur le robot reel

---

## Deroulement 📑

| TP | Contenu | Duree estimee |
|---|---|---|
| [TP1 - Description URDF](TP1_description.md) | Creer `simplebot_description` | ~4h |
| [TP2 - Mockup ros2_control](TP2_mockup.md) | Tester sans materiel | ~2h |
| [TP3 - Simulation Gazebo](TP3_gazebo.md) | Integrer Gazebo Harmonic | ~4h |
| [TP4 - Hardware reel](TP4_hardware.md) | Deployer sur le robot | ~4h |

## Aide

- [Comprendre ros2_control](Help_ros2_control.md)

---

## Prerequis systeme

Déjà installé sur les ordis de l'école...

```bash
sudo apt install ros-jazzy-ros2-control ros-jazzy-ros2-controllers
sudo apt install ros-jazzy-ros-gz ros-jazzy-gz-ros2-control
sudo apt install ros-jazzy-rviz2
```

## Organisation des groupes 👬

- 2 personnes max par groupe
- Le travail doit etre `push` a minima a chaque fin de seance

## Consignes de rendu 📤

Chaque TP : reprendre le fichier `.md` du sujet comme compte-rendu avec :
- extraits de code pertinents et commandes associees
- impressions d'ecran pertinentes
- conclusions en francais sur ce que vous avez compris 📝
