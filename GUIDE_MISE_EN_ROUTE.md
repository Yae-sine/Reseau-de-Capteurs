# Guide de mise en route

Compilation, flashage des cartes, lancement de l’IHM et dépannage. Pour la présentation du projet et le protocole CAN, voir le [README](README.md).

## 1. Firmware STM32 (une Nucleo F103RB par carte)

### Avec STM32CubeIDE (méthode du TP)
1. *File → Import → General → Existing Projects into Workspace*, puis choisir le dossier `WORKSPACE_RESCAPT_STM32CUBEIDE` et cocher `rescapt`.
2. Dans `src/main.c`, mettre **un seul** `#define` à 1 :
   ```c
   #define VL6180X_PRESS_HUM_TEMP 1   // carte 2 : shields 6180XA1 + IKS01A2 empilés
   #define MPU9250                0   // carte 3
   #define DYN_ANEMO              0   // carte 1 : carte adaptateur DXL/anémomètre
   ```
   (Si vous mettez 0 ou plus d'un `#define` à 1, la compilation s'arrête volontairement sur une erreur.)
3. Lancer *Project → Build*, puis *Run* (ou *Debug*) avec la carte branchée en USB.
4. Recommencer les étapes 2 et 3 pour chacune des trois cartes.

### En ligne de commande (optionnel)
```bash
cd WORKSPACE_RESCAPT_STM32CUBEIDE/rescapt
export PATH=~/st/stm32cubeide_*/plugins/*gnu-tools-for-stm32*/tools/bin:$PATH   # adapter le chemin
make -f Makefile.cli BOARD=VL      # ou MPU / ANEMO  → build/<BOARD>/rescapt.bin
make -f Makefile.cli BOARD=VL flash
```
Cette méthode passe outre les `#define` de `main.c`.

### Logs série (utile pour vérifier une carte)
`minicom -D /dev/ttyACM0 -b 115200` (ou `screen /dev/ttyACM0 115200`). Au démarrage, chaque carte affiche :
- carte 2 : `id=180`, puis `LPS22HB OK, HTS221 OK` ;
- carte 3 : `WhoAmI = 0x71` ;
- carte 1 : la vitesse du vent, toutes les 500 ms.

### Points d'attention matériels
- **MPU9250** : laisser la carte **immobile environ 2 s après le reset**, le temps de la calibration du gyroscope.
- **Anémomètre** : son signal arrive sur PA8 (TIM1). Le coefficient `WIND_KMH_PER_HZ` (2.4 km/h par Hz) est une **valeur à vérifier sur la datasheet Somfy** ; il se règle en haut de `main.c`. La vitesse utilisée en mode auto se règle avec `AUTO_VELOCITY`.
- **Dynamixel** : ID 1, 57600 bauds, protocole 2.0, liaison USART1 (PA9) avec PA10 comme signal de direction. C'est la configuration fournie par l'enseignant.
- Le bus CAN doit avoir des **terminaisons de 120 Ω** et toutes les cartes doivent être à **500 kbit/s**.

## 2. IHM Qt sur le PC hôte (Linux)

### Dépendances
- Fedora : `sudo dnf install qt6-qtbase-devel mesa-libGL-devel gcc-c++ make can-utils`
- Ubuntu/Debian : `sudo apt install qt6-base-dev libgl1-mesa-dev build-essential can-utils`
  (avec Qt5 : `qtbase5-dev`, le même `.pro` fonctionne)

### Compilation
- **Qt Creator** : ouvrir `WORKSPACE_QT/QT_RESCAPT/ihm_rescapt/ihm_rescapt.pro`, puis *Build* et *Run*.
- **En ligne de commande** :
  ```bash
  cd WORKSPACE_QT/QT_RESCAPT/ihm_rescapt
  qmake6 && make -j        # ou qmake (Qt5)
  ```

### Activer l'interface CAN (adaptateur USB-CAN SocketCAN, par ex. PEAK)
```bash
sudo ip link set can0 type can bitrate 500000
sudo ip link set can0 up
candump can0          # optionnel : vérifier que les trames 0x11 / 0x21 / 0x31... arrivent
```

### Lancement
```bash
./ihm_rescapt          # utilise can0 par défaut
./ihm_rescapt can1     # autre interface
```
La barre d'état affiche une LED par carte (vert = trames reçues depuis moins de 1,5 s) ainsi que les compteurs RX/TX.

### Tester l'IHM sans le matériel
```bash
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan && sudo ip link set up vcan0
python3 ../tools/simulate_boards.py vcan0 &
./ihm_rescapt vcan0
```

## 3. Dépannage
| Symptôme | Cause probable |
|---|---|
| « Impossible d'ouvrir can0 » | interface absente ou non montée (`ip link`) |
| LED d'une carte rouge | mauvais `#define` flashé, débit CAN différent, câblage CANH/CANL ou terminaison |
| Rien sur le bus avec une seule carte | normal : sans un 2e nœud pour acquitter (ACK), les trames sont réémises en boucle ; brancher l'adaptateur PC |
| Pression/humidité absentes | le log série affiche `NOT FOUND` : vérifier que le shield IKS01A2 est bien enfoncé |
| Le cube 3D dérive | la carte a bougé pendant la calibration : appuyer sur reset, puis sur « Réinitialiser l'orientation » |

