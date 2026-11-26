# Flasher l'ESP32

L'ESP32 (TTGO T-Display V1.1) lit les trois Sharp et envoie les distances au PC. Son programme est le
sketch `AISR/arduino/sharp_multi_sensor/sharp_multi_sensor.ino`. On le compile et on l'envoie dans la
carte avec PlatformIO, dans le conteneur des TP.

Le fichier `platformio.ini`, à côté du sketch, contient tous les réglages : carte, bibliothèque de
l'écran, vitesse du port série. Vous n'avez rien à configurer.

Linux, ou Windows avec WSL : suivre cette page. Mac : voir la dernière section.

---

## 1. Brancher l'ESP32, puis lancer le conteneur

🔧 Brancher l'ESP32 en USB **avant** de lancer le conteneur : seuls les ports branchés au lancement
sont visibles dedans. Si le conteneur tournait déjà, fermer tous ses terminaux, puis :

```bash
cd ~/student_ws
./run_tp.sh
```

Le script affiche les ports transmis, par exemple `Ports série transmis au conteneur : /dev/ttyUSB0`.

**Windows (WSL) :** le port USB doit d'abord être relié à WSL avec
[usbipd-win](https://learn.microsoft.com/fr-fr/windows/wsl/connect-usb). Dans un PowerShell
administrateur : `usbipd list`, puis `usbipd bind --busid <id>` (une seule fois) et
`usbipd attach --wsl --busid <id>` (à chaque branchement).

## 2. Installer PlatformIO (une seule fois)

💻 Dans le conteneur :

```bash
curl -fsSL -o /tmp/virtualenv.pyz https://bootstrap.pypa.io/virtualenv.pyz
python3 /tmp/virtualenv.pyz -q $PLATFORMIO_CORE_DIR/penv
$PLATFORMIO_CORE_DIR/penv/bin/pip install -q platformio
```

PlatformIO s'installe dans `~/student_ws/.platformio`, à côté de `src/` : il reste d'une session à
l'autre, et il n'entre pas dans votre dépôt de rendu. Il a son propre environnement Python, séparé de
celui de ROS.

## 3. Compiler et envoyer

💻 Dans chaque nouveau terminal, rendre la commande `pio` disponible :

```bash
export PATH=$PATH:$PLATFORMIO_CORE_DIR/penv/bin
```

💻 Compiler et envoyer :

```bash
cd ~/student_ws/src/AISR/arduino/sharp_multi_sensor
pio run -t upload
```

La première fois, PlatformIO télécharge les outils de l'ESP32 (environ 1,5 Go) : compter quelques
minutes. Le terminal doit afficher `Hash of data verified.` puis `[SUCCESS]`.

## 4. Vérifier

L'écran affiche une ligne par capteur : `G`, `D` et `C`, avec la distance ou `libre`.

💻 Lire ce que l'ESP32 envoie au PC (`Ctrl+C` pour quitter) :

```bash
pio device monitor
```

On doit voir 50 lignes par seconde, du type `0.080,inf,0.062` : gauche, droit, centre, en mètres.
`inf` veut dire « rien dans la portée ».

Fermer le moniteur avant de lancer ROS : un seul programme à la fois peut ouvrir le port.

---

## Après une calibration

Au TP4, vous modifiez `CAL_K` et `CAL_P` dans `sharp_multi_sensor.ino`. 💻 Refaire alors
`pio run -t upload`.

## Dépannage

| Message | Cause | Solution |
|---|---|---|
| `Aucun port série détecté` au lancement de `run_tp.sh` | ESP32 non branché, ou non relié à WSL | Brancher (et `usbipd attach` sous Windows), puis relancer le conteneur |
| `could not open port` | Le moniteur ou ROS (`hardware.launch.py`) utilise déjà le port | Fermer l'autre programme |
| `pio: command not found` | Commande `export PATH=...` oubliée dans ce terminal | Voir l'étape 3 |
| `MD5 of file does not match data in flash` | La mémoire flash de la carte est protégée en écriture | Voir ci-dessous |

**Flash protégée en écriture.** Certaines cartes sortent d'usine avec leur mémoire flash verrouillée :
rien ne s'écrit, et la vérification échoue toujours avec la même valeur `Flash MD5`. Lire le registre de
protection :

```bash
ESPTOOL="$PLATFORMIO_CORE_DIR/penv/bin/python $PLATFORMIO_CORE_DIR/packages/tool-esptoolpy/esptool.py"
$ESPTOOL --port /dev/ttyUSB0 read_flash_status --bytes 2
```

Si la valeur est `0x4200`, retirer la protection en gardant le bit `0x0200`, puis renvoyer le programme :

```bash
$ESPTOOL --port /dev/ttyUSB0 write_flash_status --bytes 2 --non-volatile 0x0200
```

---

## Sur Mac

Docker Desktop ne transmet pas l'USB au conteneur : on flashe directement sur le Mac, avec les mêmes
fichiers. Dans un terminal du Mac, depuis votre workspace :

```bash
python3 -m pip install --user platformio
cd src/AISR/arduino/sharp_multi_sensor
python3 -m platformio run -t upload
python3 -m platformio device monitor
```
