# Paquets à installer sur votre ordinateur

En plus de `ros-jazzy-desktop` :

```bash
sudo apt install ros-jazzy-urdf-tutorial ros-jazzy-joint-state-publisher-gui
sudo apt install ros-jazzy-ros2-control ros-jazzy-ros2-controllers
sudo apt install ros-jazzy-ros-gz ros-jazzy-gz-ros2-control
sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup ros-jazzy-nav2-simple-commander
sudo apt install ros-jazzy-moveit ros-jazzy-pick-ik python3-serial
```

La version de `ros-jazzy-hardware-interface` doit être à jour : les plugins fournis utilisent la
signature récente de `on_init`. En cas d'erreur de compilation, lancer
`sudo apt update && sudo apt upgrade`.
