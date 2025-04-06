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

## Capteur “champignon”  
Sur la base des principes de la bionique, nous avons conçu et réalisé cette installation intégrant divers capteurs et dotée d’une certaine étanchéité.Il regroupe plusieurs capteurs de température, d'humidité et de gaz. Il est destiné à être placé aux points de mesure cibles.  
Pour répondre aux exigences d'un environnement de serre avec arrosage fréquent, son boîtier a été conçu en forme de champignon, avec l'ensemble des capteurs positionnés sous le chapeau supérieur. Cette disposition protège les composants tout en assurant une bonne intégration visuelle. Cependant, pour garantir la précision des mesures, le boîtier n'est pas entièrement scellé. Il est donc recommandé **d'éviter tout arrosage par le dessous** afin d'éviter une pénétration d'eau indésirable.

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
| **SHT35**                  | Température et Humidité                                                           | Humidité : 0–100 %HR (±2%),<br>Température : -40–125 °C (±0,2 °C)                         |
| **Capteur de gaz Grove 101020820** | Ammoniac (NH₃), <br>Monoxyde de carbone (CO), <br>Dioxyde d'azote (NO₂),<br>Propane (C₃H₈), <br>Butane (C₄H₁₀), <br>Méthane (CH₄), <br>Hydrogène (H₂), <br>Éthanol (C₂H₅OH)                      | NH₃ : 1–500 ppm,<br>CO : 5–5000 ppm,<br>NO₂ : 0,05–2 ppm,<br>Hydrocarbures : 500–10 000 ppm,<br>H₂ : 1–1000 ppm,<br>Éthanol : 1–500 ppm    |

---  
