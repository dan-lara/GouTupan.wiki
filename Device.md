# Installation et instructions d'utilisation  

L'appareil transmet les données via le protocole LoRa. Il est donc impératif de s'assurer que le lieu d'installation bénéficie d'une couverture stable par une passerelle LoRaWAN.  
Sans cela, les fonctionnalités suivantes seront inaccessibles : consultation à distance, et interrogation de l'historique.  

Le système est composé de quatre modules principaux :  
- **Boîtier MCU** : Contenant le microcontrôleur et l'unité de traitement ;  
- **Capteur “champignon”** : Mesurant les conditions ambiantes ;  
- **Ensemble de capteurs de température et d'humidité du sol** ;  
- **Panneau solaire** : Assurant l'alimentation du système.  

[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/Installation.jpg|alt=Installation location photo]]

## Boîtier MCU  
Intègre une carte MKR WAN 1310, un circuit de gestion d'alimentation, un capteur de luminosité et un écran à encre électronique.  
Il présente une résistance partielle à l'eau, suffisante pour faire face aux éclaboussures et à l'humidité ambiante, mais il n'est pas conçu pour résister à une immersion prolongée. Étant donné que le capteur de luminosité nécessite une exposition directe à la lumière ambiante, le boîtier doit être installé dans un endroit non inondable et bien exposé.

[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/MCU.jpg|alt=MCU]]

## 🍄 Maison capteur champignon

La **maison capteur champignon** est un boîtier regroupant plusieurs capteurs environnementaux (température, humidité, gaz...) destiné à être placé aux points clés de la serre.

---

### 🌿 Un design biomimétique et dissuasion passive par nudge

Inspiré de la forme d’un **champignon vénéneux**, ce choix de design répond à plusieurs objectifs :

- ✅ **Intégration naturelle** dans un environnement végétalisé (biomimétisme),
- 🎯 **Nudge comportemental** : son apparence dissuade instinctivement la manipulation par les usagers non avertis,
- 🛡️ **Protection passive** contre les chocs ou interactions non souhaitées.

---

### 🧠 Une architecture pensée pour la **précision des mesures**

Le positionnement des capteurs **sous le chapeau** du champignon a été soigneusement réfléchi :

- 💧 **Protection contre la pluie** : les capteurs sont protégés des gouttes directes et de l’arrosage vertical.
- 🌫️ **Gestion de la condensation** : leur emplacement au plafond du chapeau empêche l’accumulation ou la chute de gouttelettes.
- 🌬️ **Ventilation naturelle optimisée** : l’orientation vers le bas limite la stagnation de molécules autour des capteurs, assurant une lecture plus précise.
- 🌡️ **Prévention de la surchauffe** : en étant placés à l’ombre du chapeau, les capteurs ne subissent pas l’effet de serre ni les rayonnements directs du soleil, ce qui garantit des relevés plus fiables.

---

### 🔌 Optimisation du câblage et robustesse

Afin de limiter le nombre de câbles sortant du module, un **mini PCB interne** fait office de **hub de capteurs**, ce qui permet :

- 🧵 L'utilisation d’un **seul câble principal** pour l’ensemble des capteurs,
- 🛠️ Une **meilleure robustesse** du boîtier grâce à un renforcement ciblé sur un seul point de sortie,
- 🚫 La réduction des risques d’arrachement ou d’usure prématurée des multiples câbles.

[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/PCB_hub.png|alt=Hub_PCB]]

---

### 🧲 Maintenance facilitée

Le **chapeau du champignon est amovible**, maintenu par un système de **fixation magnétique** :

- 🔧 Accès facile aux composants internes pour le **débogage** ou les ajustements,
- 📦 **Transport simplifié** du module,
- 🔄 Remplacements ou évolutions techniques facilités sans démonter l’ensemble.

---

### 🧱 Fabrication 3D & traitement de surface

Pour une production accessible et reproductible :

- 🖨️ Le boîtier a été entièrement **conçu en impression 3D**,
- 🧪 Il a été **traité avec une solution siliconée** afin de boucher les micro-porosités internes du plastique,
- 💦 Une **vaporisation de spray imperméabilisant** a été appliquée pour résister à l’humidité et aux projections d’eau,
- ☀️ Enfin, un **revêtement résistant aux UV** a été ajouté afin de garantir la durabilité du module en extérieur.

---

👉 En résumé, la **maison capteur champignon** est un dispositif à la fois technique, ergonomique et durable. Elle combine **intégration esthétique, fiabilité des mesures et facilité de maintenance**, tout en restant simple à produire et déployer dans un environnement de serre.

[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/Mushroom.jpg|alt=Mushroom]]
[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/Image of a mushroom's internal sensors.jpg|alt=Mushroom's internal sensors]]

## Capteurs du sol  
Se compose de deux sondes distinctes :
- **Capteur compact** : Mesure en surface (10 cm de profondeur) ;  
- **Sonde longue** : Forme cylindrique (50 cm), pour mesures en profondeur.  

## Panneau solaire  
Fournit l'énergie nécessaire au fonctionnement du dispositif.  Il doit être positionné dans un endroit bénéficiant d'un maximum d'ensoleillement, à la fois en durée et en intensité. Comme le boîtier principal, il est conçu pour résister aux projections d'eau, mais pas à une immersion prolongée. Il convient donc de l'installer en hauteur, à l'écart des zones basses sujettes à l'accumulation d'eau.


## Activation  
Une fois tous les éléments installés, il suffit d'**activer l'interrupteur latéral** situé sur le boîtier MCU.  Les paramètres ayant été **préconfigurés avant la livraison**, l'appareil commence automatiquement à collecter et transmettre les données.  Les valeurs mesurées sont alors consultables à la fois sur l'écran à encre électronique et sur la plateforme web dédiée.

Afin d'assurer un compromis optimal entre la réactivité des données et la durée de vie de la batterie, le dispositif effectue un cycle de mesure et de transmission **toutes les trois minutes**.

Vous pouvez visualiser les données en temps réel sur l'écran situé sur le couvercle du boîtier MCU ou sur notre site Web. Il est recommandé de les consulter sur le site Web, car vous pouvez non seulement afficher les données actuelles en temps réel sur le site Web, mais également interroger les données historiques.

[Page web d'affichage des données](https://goutupan.grafana.net/public-dashboards/d0bf3f14221d4401bc8c1fea2e30d045?var-device_var=goutupan-mkr1310-yulin-4&theme=light&from=now-7d&to=now&timezone=browser)  

# Capteurs 

Au total, dix capteurs de huit types différents sont installés dans notre module pour répondre aux besoins de mesure de différents emplacements 
et catégories de données dans la serre. Les données spécifiques du capteur sont présentées dans le tableau ci-dessous :

| Module                     | Paramètres mesurés                                                                 | Caractéristiques techniques                                                                 |
|----------------------------|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| **SCD30**                  | Dioxyde de carbone (CO₂),<br>Température,<br>Humidité                             | 400 ppm – 10 000 ppm (±30 ppm ±3%),<br>0–50 °C (±0,4 °C),<br>0–100 %HR (±3 %HR)            |
| **TCS34725/SI1145**        | Composantes spectrales (RVB / UV / IR)                                            | λ = 465, 525, 615 nm,<br>Plage : 400–1000 nm,<br>Détection UV : 280–400 nm (par algorithme) |
| **SEN0605**                | Azote (N), Phosphore (P), Potassium (K)                                           | Plage : 0–2999 mg/kg,<br>Résolution : 1 mg/kg,<br>Précision ≤5%,<br>IP68                   |
| **Baromètre Grove 101020068** | Pression barométrique                                                          | 30–110 kPa (±0,01 hPa)                                                                     |
| **SEN0322**                | Concentration en O₂                                                               | 0–25 %vol (dérive < 2%/mois)                                                              |
| **SGP40**                  | Composés organiques volatils (VOC)                                                | Indice COV : 0–500,<br>Éthanol : 0–1000 ppm                                               |
| **SHT30/SHT20**                  | Température et Humidité                                                           | Humidité : 0–100 %HR (±2%RH / ±3%RH),<br>Température : -40–125 °C (±0,2 °C / ±0,3 °C)                         |
| **Capteur de gaz Grove 101020820** | Ammoniac (NH₃), <br>Monoxyde de carbone (CO), <br>Dioxyde d'azote (NO₂),<br>Propane (C₃H₈), <br>Butane (C₄H₁₀), <br>Méthane (CH₄), <br>Hydrogène (H₂), <br>Éthanol (C₂H₅OH)                      | NH₃ : 1–500 ppm,<br>CO : 5–5000 ppm,<br>NO₂ : 0,05–2 ppm,<br>Hydrocarbures : 500–10 000 ppm,<br>H₂ : 1–1000 ppm,<br>Éthanol : 1–500 ppm    |

---  
# Autonomie 
## Durée estimée : 8.38 jours
▮▮▮▮▮▮▮▮▯▯ (Barre de progression visuelle)

## ⚡ Puissance par phase

PhaseIcôneConsommation

- Acquisition📷439.9 mW

- Envoi LoRa📡547.6 mW

- Veille profonde😴390.8 mW

## 📁 Données techniques
[comsommation.zip](https://github.com/user-attachments/files/19921076/comsommation.zip)

- Consommation/jour : 0.883 Wh

- Capacité batterie : 7.4 Wh

- Puissance moyenne : 36.81 mW

## 📌 Source

Calcul Python – capteurs alimentés en permanence

---

# 🌞 CALCULATION – Durée d'ensoleillement nécessaire



Équation de base :  

3.7V x 4000mAh = 5W x 80% x T  

➡️ T = La durée d'ensoleillement effective par jour



---



## ✅ Résultat



### T = 3.7h

---