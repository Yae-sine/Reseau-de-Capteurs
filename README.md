# Projet Réseau de Capteurs

Trois cartes STM32 Nucleo F103RB, chacune avec ses capteurs ou actionneurs, échangent sur un **bus CAN à 500 kbit/s**. Un PC hôte, relié au bus par une sonde PEAK PCAN-USB, affiche toutes les mesures dans une **IHM Qt** et envoie les commandes aux cartes.

> Compilation, flashage, lancement de l’IHM et dépannage : voir le **[guide de mise en route](GUIDE_MISE_EN_ROUTE.md)**.

![Le banc complet : les trois cartes Nucleo reliées par le bus CAN, l'anémomètre et le moteur Dynamixel](docs/images/banc_complet.jpg)

## 1. Architecture

![Architecture du système : trois cartes Nucleo et leurs capteurs sur le bus CAN, PC hôte via la sonde PEAK](docs/images/architecture.svg)

| Carte | Matériel | Liaison capteur |
|---|---|---|
| 1 — Moteur + anémomètre | moteur Robotis Dynamixel XL-430, anémomètre Somfy | RS232 (moteur), timer (anémomètre) |
| 2 — Environnement | shield X-NUCLEO-6180XA1 (VL6180X) + shield IKS01A2 (LPS22HB, HTS221) | I2C |
| 3 — Centrale inertielle | IMU 9 axes MPU9250 | I2C |

```
PROJET_FINAL/
├── README.md, GUIDE_MISE_EN_ROUTE.md, docs/images/
├── WORKSPACE_RESCAPT_STM32CUBEIDE/rescapt   firmware (un seul projet, 3 cartes)
│   ├── src/main.c          ← CHOIX DE LA CARTE (3 #define en haut)
│   ├── inc/can_protocol.h  ← identifiants CAN + format des trames
│   ├── src/lps22hb.c, src/hts221.c, src/MadgwickAHRS.c  (nouveaux)
│   └── Makefile.cli        ← build en ligne de commande (optionnel)
└── WORKSPACE_QT/QT_RESCAPT
    ├── ihm_rescapt/        IHM Qt (Qt5 ou Qt6) : ihm_rescapt.pro
    └── tools/simulate_boards.py   simulateur des 3 cartes (tests sans matériel)
```

## 2. Protocole CAN (500 kbit/s, octets poids fort en premier)

| Carte | ID | Sens | Contenu |
|---|---|---|---|
| 1 Moteur + anémomètre | 0x11 | carte→PC, 500 ms | vent km/h×100 (u16), impulsions (u16), mode moteur, en rotation, consigne (s16) |
|  | 0x12 | PC→carte, 200 ms | mode (0 arrêt, 1 manuel, 2 auto), vitesse manuelle (s16, unité Dynamixel 0.229 tr/min), seuil vent km/h×100 (u16) |
| 2 VL6180X + IKS01A2 | 0x21 | carte→PC, 200 ms | mode (0 distance, 1 luminosité), valeur mm/lux (u32) |
|  | 0x22 | carte→PC, 500 ms | pression hPa×100 (u32), température °C×100 (s16) — LPS22HB |
|  | 0x23 | carte→PC, 500 ms | humidité %×100 (u16), température °C×100 (s16) — HTS221 |
|  | 0x24 | PC→carte, 200 ms | mode VL6180X (0 distance, 1 luminosité) |
| 3 MPU9250 | 0x31 | carte→PC, 20 ms | quaternion Madgwick q0..q3 (4×s16, ×10000) |
|  | 0x32 / 0x33 | carte→PC, 100 ms | accélération (mg) / gyroscope (0.1 °/s), 3×s16 |
|  | 0x34 | PC→carte | 1 = remise à zéro de l'orientation |

Chaque carte filtre en réception son seul ID de commande (filtre matériel CAN).

## 3. Les cartes

### Carte 1 — Moteur Dynamixel et anémomètre

<img src="docs/images/carte1_moteur_anemometre.svg" alt="Carte 1 : anémomètre Somfy, moteur Dynamixel (DXL) et alimentation 12 V" width="600">

L’anémomètre envoie une impulsion par tour sur PA8, qui sert d’horloge au timer TIM1. Un second timer (« tick ») lit et remet à zéro TIM1 à période fixe Te : le nombre d’impulsions comptées pendant Te donne la fréquence, donc la vitesse du vent.

![Mesure de la vitesse du vent : TIM1 compte les impulsions, le tick timer T3 le remet à zéro à chaque période Te](docs/images/mesure_vitesse_vent.svg)

En mode automatique, le moteur tourne dès que le vent dépasse le seuil réglé dans l’IHM (hystérésis de 10 %).

### Carte 2 — Distance / luminosité, pression, humidité, température

<img src="docs/images/carte2_x-nucleo-6180xa1.jpg" alt="Shield X-NUCLEO-6180XA1 : capteur VL6180X, afficheur 4 digits et switch rouge" width="350">

Le shield X-NUCLEO-6180XA1 (VL6180X) est empilé avec le shield IKS01A2 (LPS22HB pour la pression, HTS221 pour l’humidité). Le mode distance / luminosité se choisit avec le switch rouge du shield ou depuis l’IHM : c’est la dernière action qui l’emporte.

### Carte 3 — Centrale inertielle MPU9250

Le filtre de Madgwick tourne sur la carte à 100 Hz. Il corrige l’intégration du gyroscope à l’aide de la gravité mesurée par l’accéléromètre, et produit un quaternion envoyé à l’IHM toutes les 20 ms :

![Schéma bloc du filtre de Madgwick : correction de la variation de quaternion par l'erreur de direction de la gravité](docs/images/madgwick.svg)

## 4. Objectifs et comment ils sont couverts

- **Un ID CAN par carte** : 0x1x, 0x2x, 0x3x.
- **Toutes les données affichées en même temps, au moins en texte** : une fenêtre unique avec 3 panneaux, des valeurs en texte et des LED d'état par carte (en ligne / hors ligne).
- **Échanges périodiques** : les cartes émettent avec une période fixe, et l'IHM renvoie les commandes toutes les 200 ms.
- **Widgets** : jauges à aiguille (pression, distance/luminosité, humidité, température, vent) et courbes d'évolution.
- **Orientation en OpenGL + Madgwick** : le filtre de Madgwick tourne sur la carte à 100 Hz. L'IHM affiche le quaternion en 3D et le convertit en angles roulis/tangage/lacet.
- **Moteur commandable depuis l'IHM** : modes Arrêt / Manuel (curseur de vitesse) / bouton STOP.
- **Moteur qui tourne au-delà d'un seuil de vent** : mode Automatique, seuil réglable dans l'IHM (marqueur rouge sur la jauge), hystérésis de 10 %.
- **Basculer luminosité / distance depuis l'IHM** : boutons radio. Le switch rouge du shield fonctionne toujours : c'est la dernière action (switch ou IHM) qui l'emporte.
- **Pression / température / humidité traitées** : altitude barométrique, point de rosée (formule de Magnus), min/max et courbes.

## 5. Modifications apportées au code fourni
- `main.c` réécrit : sélection de la carte, envois périodiques, réception des commandes (l'interruption CAN copie la trame, le traitement se fait dans la boucle principale), commande du moteur, mode du VL6180X piloté par CAN.
- Nouveaux pilotes LPS22HB et HTS221 (avec la calibration usine), filtre de Madgwick, `can_protocol.h`.
- `anemo.c` : période de TIM1 passée de 200 à 0xFFFF (le compteur repassait à zéro au-delà de 200 impulsions).
- `mpu9250.c` : `mpu9250_Step()` rend désormais ses mesures disponibles (`imu_acc`, `imu_gyr`).
- `drv_uart.h` : ajout du prototype manquant de `uart1_Init` (erreur avec GCC ≥ 14).
- `socketcan_cpp.h` : ajout de `#include <cstdint>` (erreur avec les compilateurs récents).
- Visualisation OpenGL portée de `QGLWidget` (supprimé dans Qt6) vers `QOpenGLWidget`.

*Illustrations : supports du cours « Projet Réseau de Capteurs » de Vincent Kerhoas (ENIB).*
