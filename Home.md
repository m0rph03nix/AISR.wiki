# Architecture et intégration de systèmes robotiques 


L'objectif de ces TPs est de construire pas à pas l'intégration d'un robot différentiel simple dans ROS2, en découvrant comment `ros2_control` abstrait le hardware et permet de passer sans modification de code d'une simulation à un robot réel.

---

## Le projet

Ces TP s'inspirent d'un besoin courant dans l'industrie : un robot mobile va chercher des pièces à un poste de chargement équipé d'un bras, et les livre dans un atelier.

Il s'agit d'une **maquette pédagogique**. Pour des raisons de simplicité et de coût, la solution présentée est volontairement minimaliste, et elle n'est pas soumise aux mêmes contraintes qu'une installation réelle :

| | Dans un atelier réel | Dans ce TP |
|---|---|---|
| Robot mobile | AGV ou AMR industriel | simplebot, deux moteurs Dynamixel |
| Perception | Lidars, scrutateurs de sécurité | 3 capteurs infrarouges de 15 cm de portée |
| Bras | Robot 6 axes avec préhenseur adapté | Bras SCARA 2 axes et électroaimant |
| Charge | Bacs, palettes, plusieurs kilos ou plus | Une pièce de monnaie |
| Sécurité | Analyse de risques, normes (ISO 3691-4, ISO 10218) | Aucune certification, vitesse très faible |
| Supervision | Gestion de flotte, lien avec le système de production | Un script de mission |

Les composants changent, mais la démarche reste la même, et c'est elle que vous allez pratiquer.
Vous êtes l'équipe d'intégration, face à des contraintes qu'on retrouve dans tout projet robotique :

- **Le matériel n'est pas toujours dispo** 
- **Une erreur coûte cher** : un algorithme doit être validé avant de toucher le vrai robot.
- **Les sous-systèmes ont des origines différentes** 

Chaque TP répond à l'une de ces contraintes :

| TP | Besoin | Réponse d'architecture |
|---|---|---|
| TP1 | Tout le monde doit travailler sur le même robot | Un modèle URDF commun |
| TP2 | Avancer sans matériel | Un matériel simulé derrière `ros2_control` |
| TP3 | Valider sans risque | La simulation physique, avec les mêmes contrôleurs |
| TP4 | Passer au vrai robot | Changer de plugin, pas de code |
| TP5 | Se déplacer seul | Brancher Nav2 sur les interfaces existantes |
| TP6 | Coordonner le robot et un poste de logistique | Un service simple entre les sous-systèmes |

---

## Le robot et le plateau

Le simplebot : deux roues motrices Dynamixel AX-12A et trois capteurs Sharp GP2Y0A51SK0F (un droit
devant, deux à ±60°). À gauche, le modèle que vous écrirez au TP1. À droite, le robot réel.

| Modèle du TP1 | Robot réel |
|---|---|
| ![Modèle URDF du TP1](img/urdf_simple.png) | ![Robot réel, pièces imprimées](img/urdf_with_meshes.png) |

Le plateau des TP5 et TP6 : un mini-entrepôt de 1,56 × 1,18 m, avec un poste de chargement dans l'alcôve.

![Plateau dans Gazebo](img/plateau.png)

---

## Objectifs pédagogiques

- Modéliser un robot différentiel en URDF multi-fichiers (xacro)
- Comprendre la couche d'abstraction `ros2_control` (hardware interfaces, controllers)
- Tester le système sans matériel grâce au mode mockup
- Intégrer la simulation Gazebo Harmonic
- Déployer sur le robot réel
- Naviguer en autonomie avec Nav2 (AMCL + planification de trajectoire)
- Coordonner plusieurs sous-systèmes à travers des interfaces simples

---

## Déroulement 📑

| TP | Contenu | Durée estimée |
|---|---|---|
| [TP1 - Description URDF](TP1_description) | Créer `simplebot_description` | ~2h |
| [TP2 - Mockup ros2_control](TP2_mockup) | Tester sans matériel | ~2h |
| [TP3 - Simulation Gazebo](TP3_gazebo) | Intégrer Gazebo Harmonic | ~4h |
| [TP4 - Hardware réel](TP4_hardware) | Déployer sur le robot ou sur un banc | ~4h |
| [TP5 - Navigation Nav2](TP5_nav2) | Naviguer en autonomie dans le mini-entrepôt, dans Gazebo | ~2h |
| [TP6 - Livraison](TP6_scara) | Intégrer le poste de chargement et livrer, dans Gazebo | ~2h |

## Aide

- [Comprendre ros2_control](Help_ros2_control)
- [Paquets à installer](Help_apt_install)
- [Flasher l'ESP32](Help_flash_esp32)

---

## Mise en place

Tout ce qui est ROS (compilation, simulation, nœuds) tourne dans un conteneur Docker. Tout ce qui est
git se fait sur la machine hôte. Votre workspace est sur l'hôte, et il est monté dans le conteneur.

**1. Récupérer l'image et le script de lancement**

Ajouter `sudo` à la commande `docker` si besoin (si session PC CPE ou sur certaines installations) :

```bash
docker pull registry.gitlab.com/cpelyon/rob_ressources/cpe_tps_robotique.docker 
mkdir -p ~/student_ws && cd ~/student_ws
wget https://gitlab.com/cpelyon/rob_ressources/cpe_tps_robotique.docker/-/raw/main/run_tp.sh
chmod +x run_tp.sh
```

**2. Créer le workspace à partir de votre dépôt de rendu**

Votre dépôt de rendu est le dossier `src/`. 

```bash
git clone <lien de votre dépôt de rendu> src
cd src
```

Si le dépot a pour l'instant 0 commit :
```bash
git add .
git commit --allow-empty -m "Initial commit"
```

Sur l'hôte, ajouter les paquets du TP :
```bash
git subtree add --prefix=AISR https://github.com/m0rph03nix/AISR.git master --squash
git subtree add --prefix=dynamixel_hardware https://github.com/m0rph03nix/dynamixel_hardware.git jazzy --squash
git subtree add --prefix=dynamixel-workbench https://github.com/ROBOTIS-GIT/dynamixel-workbench.git jazzy --squash
git subtree add --prefix=scara_cpe_4students https://github.com/m0rph03nix/scara_cpe_4students.git ros2-jazzy-harmonic --squash
```

Puis pousser le contenu sur le repo de rendu :
```bash
git push
```


**3. Lancer le conteneur et compiler**

```bash
cd ~/student_ws
./run_tp.sh
```

Le script vérifie le workspace, ouvre un terminal dans le conteneur, et un nouveau terminal à chaque
appel. Dans le conteneur :

```bash
cd ~/student_ws
colcon build --symlink-install
source install/setup.bash
```

Sur votre propre machine sans Docker, voir [Paquets à installer](Help_apt_install).

## Organisation des groupes 👬

- 2 personnes max par groupe
- Le travail doit être `push` à minima à chaque fin de séance

## Consignes de rendu 📤

Dans les énoncés :
- 💻 : à faire sur l'ordinateur (écrire du code, lancer une commande, manipuler RViz ou Gazebo)
- 🔧 : manipulation sur le matériel (brancher, câbler, mesurer)
- 📝 : à rédiger dans le compte-rendu

Le 'repository' doit contenir un fichier `README.md` et l'ensemble des codes. Le compte-rendu peut être soit dans le fichier `README.md`, soit dans des fichiers `.md` accessibles par des liens depuis le fichier README. On y trouvera :
- screenshots/screenrecords pertinentes et commandes associées pour les questions 💻 (+ éventuellement extraits de code pertinents)
- photos/vidéos pertinentes  et commandes associées pour les questions 🔧 (+ éventuellement extraits de code pertinents)
- conclusions en français sur ce que vous avez compris 📝

## Evaluation du TP ⭐

- Implication en TPs et réponse aux questions de compréhension posées individuellement par le prof en scéances. Il est donc important de comprendre ce qui est produit, même si on est aidé par des outils.
- Evaluation du rendu (qualité du repo de rendu avec les critères mentionnés ci-dessus)

