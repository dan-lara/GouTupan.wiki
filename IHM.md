# Site

### Barre d'accueil, niveau de batterie et intervalle d'affichage des données
Après avoir accédé au site web, vous verrez immédiatement le nom de notre projet et les remerciements. À droite se trouve l'indicateur de niveau de batterie de l'appareil. Au-dessus de cet indicateur, vous pouvez définir la période d'affichage des données, rafraîchir manuellement la page ou configurer le rafraîchissement automatique. Les paramètres par défaut affichent les données des 7 derniers jours avec un rafraîchissement toutes les 10 secondes.

[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/Capture d'écran de la première ligne du site Web.jpg|alt=la première ligne du site Web]]

Vous trouverez ci-dessous une visualisation en temps réel des différentes données.

### Affichage des données environnementales
- **Colonne gauche** :  
  Affiche la température et l'humidité de la serre. En survolant l'icône "i" à droite des intitulés, une info-bulle explique le contenu des graphiques :
  - **Température** :  
    1. Température de l'air ambiant  
    2. Température du sol à 30-40 cm de profondeur  
    3. Température du sol à ~10 cm de profondeur  
  - **Humidité** : Structure similaire à la colonne température.

- **Colonne droite (Données composites)** :  
  Intensité lumineuse, UV, IR, composantes bleue/rouge de la lumière naturelle, concentrations d'O₂/CO₂, pression atmosphérique, qualité de l'air, teneur en NPK du sol, et concentrations de divers gaz.

[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/Capture d'écran de la zone de données en temps réel du site Web.jpg|alt=zone de données en temps réel]]

### Historique et localisation
- **Zone des graphiques historiques** :  
  Agrège les données collectées pour visualiser les tendances.  
  - Légende sous les courbes.  
  - Survolez une courbe pour afficher l'heure et la valeur précise.  
  - Carte en bas utilisant la **triangulation basée sur la force du signal TTN** pour localiser l'appareil. La précision augmente avec le nombre de passerelles TTN à proximité.

[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/Capture d'écran de la zone de données historiques du site Web.jpg|alt=zone de données historiques]]

- **Tableau de données** :  
  Situé en bas de page, il répertorie toutes les mesures brutes.

[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/Captures d'écran du positionnement et du tableau.jpg|alt=le positionnement et le tableau]]

---

# L'écran E-ink

L'écran local affiche le nom du projet et l'URL du site de suivi. En raison de la taille limitée, seules les données essentielles sont présentées :

| Ligne | Données affichées                                                                 |
|-------|-----------------------------------------------------------------------------------|
| 1     | Température et humidité de l'air • Concentration de CO₂                          |
| 2     | Température/humidité du sol superficiel (5-10 cm)                                |
| 3     | Température/humidité du sol profond (30-40 cm)                                   |
| 4     | Concentrations de N, P et K dans le sol                                          |
| 5     | Intensité lumineuse • Données IR/UV                                              |

En bas de l'écran : Date d'installation de l'appareil et informations sur l'équipe de développement.  

[[https://github.com/dan-lara/GouTupan/blob/wiki_branch/Images/E-ink.jpg|alt=E-ink]]

---
 