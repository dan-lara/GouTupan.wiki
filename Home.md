# 🌱 Bienvenue sur le projet GouTupan !

GouTupan est un projet de **Smart Farming** conçu pour surveiller l'environnement des plantes et 
optimiser la gestion agricole grâce à un système embarqué autonome et écoénergétique.

Ce système permet de **collecter et d'intégrer des données en temps réel**, 
accessibles depuis une interface en ligne. Il est équipé de **capteurs environnementaux et de sol**, 
et utilise un **microcontrôleur MKR WAN 1310** pour transmettre les informations via **LoRaWAN**.

Notre objectif était de concevoir, construire et tester un système embarqué intelligent et fiable,
en collaboration avec des étudiants venant de différents pays et disciplines.  
Vous trouverez ici une compilation des connaissances, des procédures d'installation, des guides de debug,
ainsi que les décisions techniques majeures qui ont guidé notre développement.

---

## 👥 Équipe Projet

Le projet a été mené par une équipe soudée et complémentaire, réunissant des compétences diverses issues de plusieurs pays :

- **🇫🇷 France - Vladislav Levovitch BALAYAN** - *SCRUM Master et Hardware Manager*  
- **🇨🇳 Chine - Xiaochen YANG** - *Firmware Manager*  
- **🇨🇳 Chine - Yulin REN** - *Énergie Manager*  
- **🇧🇷 Brésil - Daniel FERREIRA LARA** - *Software Manager*

Chaque membre a eu un rôle central dans la réalisation du système, et ce wiki valorise leurs contributions.

---

## 🌍 Objectifs du projet

- Surveiller les **conditions climatiques** (température, humidité, CO₂, pression, luminosité…).
- Analyser les **paramètres du sol** (humidité, température, niveaux de nutriments).
- Garantir une **transmission de données fiable et basse consommation**.
- Assurer une **autonomie énergétique via panneaux solaires et gestion intelligente**.
- Fournir une **interface web/mobile** pour la visualisation des données.

---

## 🔧 Technologies utilisées

- **Microcontrôleur** : MKR WAN 1310
- **Capteurs** :
  - Air : SHT3x (température, humidité), SEN0394 (qualité de l’air), SEN0308 (CO₂), baromètre, SEN0322 / SEN0332 (O₂), multi-gaz.
  - Lumière : SI1145 (UV/visible), TCS34725 (RGB, IR/UV).
  - Sol : SEN0385 (humidité), sonde thermique, capteur NPK (en test).
- **Communication** : LoRaWAN
- **Alimentation** : Panneau solaire + batterie rechargeable + gestion intelligente (BatteryManager)
- **Affichage local** : Écran e-paper (données mesurées, batterie, état du lien LoRa)
- **Développement web** : Interface interactive pour visualisation à distance

---

## 📡 Description du système GouTupan

GouTupan est une station connectée, conçue pour s’adapter aux environnements agricoles, forestiers ou urbains.

Elle repose sur :
- une **architecture modulaire**, avec capteurs interchangeables et firmware évolutif,
- une **consommation énergétique optimisée**, permettant un fonctionnement longue durée,
- une **communication LoRaWAN**, idéale pour les zones peu couvertes en réseau.

Les mesures sont organisées autour de **trois grandes catégories** :

- **Air** : température, humidité, pression, CO₂, O₂, qualité de l’air, gaz divers.
- **Lumière** : intensité lumineuse visible, UV, IR, spectre RGB.
- **Sol** : humidité, température, nutriments (NPK).

L'ensemble fonctionne en totale autonomie grâce à une alimentation solaire avec batterie rechargeable, optimisée par un système intelligent de gestion d’énergie. Les données sont consultables à distance, mais aussi localement grâce à un écran e-paper intégré.

---

## 🔎 Ce que vous trouverez dans ce wiki

Ce wiki sert de documentation complète et évolutive pour tout contributeur ou utilisateur du système.

Pages disponibles :
➤ **[Device](./Device.md)** : Composants matériels, schémas, branchements, choix techniques  
➤ **[IHM](./IHM.md)** : Interface web, gestion des données, intégration visuelle

À venir :
➤ Guide d’installation complet (pas-à-pas)  
➤ Manuel de debug (erreurs courantes, checklists, logs)  
➤ Analyse énergétique (besoins, consommation, optimisation solaire)

---

## 🎓 Une démarche pédagogique

Ce projet est aussi une aventure d’apprentissage et de collaboration interculturelle.

Pensé pour être **reproductible et accessible**, il s’adresse aux étudiants, enseignants, makers ou ingénieurs, et vise à proposer une solution technologique **responsable, durable et ouverte**.

🚀 **Rejoignez-nous dans cette aventure vers une agriculture plus intelligente et durable !**
