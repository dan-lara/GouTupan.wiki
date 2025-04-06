# Installation et instructions d'utilisation  

L'appareil transmet les données via le protocole LoRa. Il est donc impératif de s'assurer que le lieu d'installation bénéficie d'une couverture stable par une passerelle LoRaWAN.  
Sans cela, les fonctionnalités suivantes seront inaccessibles : consultation à distance, et interrogation de l'historique.  

Le système est composé de quatre modules principaux :  
- **Boîtier MCU** : Contenant le microcontrôleur et l'unité de traitement ;  
- **Capteur “champignon”** : Mesurant les conditions ambiantes ;  
- **Ensemble de capteurs de température et d'humidité du sol** ;  
- **Panneau solaire** : Assurant l'alimentation du système.  

## Boîtier MCU  
Intègre une carte MKR WAN 1310, un circuit de gestion d'alimentation, un capteur de luminosité et un écran à encre électronique.  
**Installation** : Positionné dans un endroit non inondable et bien exposé à la lumière.  

## Capteur “champignon”  
Regroupe des capteurs de température, d'humidité et de gaz. Placé aux points de mesure cibles.  
**Attention** : Éviter tout arrosage par le dessous pour prévenir la pénétration d'eau.  

## Capteurs du sol  
- **Capteur compact** : Mesure en surface (10 cm de profondeur) ;  
- **Sonde longue** : Forme cylindrique (50 cm), pour mesures en profondeur.  

## Panneau solaire  
**Installation** : Positionné dans un endroit ensoleillé, en hauteur pour éviter l'accumulation d'eau.  

## Activation  
Activez l'**interrupteur latéral** sur le boîtier MCU. Les données sont transmises toutes les **3 minutes**.  

Vous pouvez visualiser les données en temps réel sur l'écran situé sur le couvercle du boîtier MCU ou sur notre site Web. Il est recommandé de les consulter sur le site Web, car vous pouvez non seulement afficher les données actuelles en temps réel sur le site Web, mais également interroger les données historiques.

[Page web d'affichage des données](https://goutupan.grafana.net/public-dashboards/d0bf3f14221d4401bc8c1fea2e30d045?var-device_var=goutupan-mkr1310-yulin-4&theme=light&from=now-7d&to=now&timezone=browser)  