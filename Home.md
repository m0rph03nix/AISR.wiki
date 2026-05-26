# Architecture et intégration de systèmes robotiques 

Bienvenue sur le wiki des travaux pratiques **simplebot** du module
**Architecture et intégration de systèmes robotiques**.

L'objectif de ces TP est de construire pas à pas l'intégration d'un robot différentiel
simple dans ROS2, en découvrant comment `ros2_control` abstrait le hardware et permet de
passer sans modification de code d'une simulation à un robot réel.

---

## Le robot : simplebot

Base mobile différentielle équipée de :
- 2 roues motrices Dynamixel AX-12A
- 3 capteurs de proximité Sharp GP2Y0A51SK0F (2 en diagonale avant à 45 deg, 1 droit devant)

---

## Objectifs pédagogiques

- Modéliser un robot différentiel en URDF multi-fichiers (xacro)
- Comprendre la couche d'abstraction `ros2_control` (hardware interfaces, controllers)
- Tester le système sans matériel grâce au mode mockup
- Intégrer la simulation Gazebo Harmonic
- Déployer sur le robot réel
- Naviguer en autonomie avec Nav2 (AMCL + planification de trajectoire)

---

## Déroulement 📑

| TP | Contenu | Durée estimée |
|---|---|---|
| [TP1 - Description URDF](TP1_description) | Créer `simplebot_description` | ~4h |
| [TP2 - Mockup ros2_control](TP2_mockup) | Tester sans matériel | ~2h |
| [TP3 - Simulation Gazebo](TP3_gazebo) | Intégrer Gazebo Harmonic | ~4h |
| [TP4 - Hardware réel](TP4_hardware) | Déployer sur le robot | ~4h |
| [TP5 - Navigation Nav2](TP5_nav2) | Naviguer en autonomie dans une mini-arène | ~4h |

## Aide

- [Comprendre ros2_control](Help_ros2_control.md)

---

## Prérequis système

Déjà installé sur les ordis de l'école...

```bash
sudo apt install ros-jazzy-ros2-control ros-jazzy-ros2-controllers
sudo apt install ros-jazzy-ros-gz ros-jazzy-gz-ros2-control
sudo apt install ros-jazzy-rviz2
```

## Organisation des groupes 👬

- 2 personnes max par groupe
- Le travail doit être `push` à minima à chaque fin de séance

## Consignes de rendu 📤

Chaque TP : reprendre le fichier `.md` du sujet comme compte-rendu avec :
- extraits de code pertinents et commandes associées
- impressions d'écran pertinentes
- conclusions en français sur ce que vous avez compris 📝
