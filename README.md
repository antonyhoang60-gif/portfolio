# Portfolio – Antony Hoang

Mon portfolio personnel en HTML / CSS, réalisé dans le cadre de mon BTS CIEL option A (Informatique et Réseaux).

## Page d'accueil

- Mon nom et ma photo de profil
- Un menu vers les pages Contact, CV et Réalisations
- Une courte présentation
- Mes objectifs : réussir mon diplôme et monter en compétence dans mon activité
- Mes centres d'intérêt : le sport et l'informatique
- Un pied de page avec un lien vers les mentions légales

## Page Réalisations

Une galerie de cartes qui présente mes TP. Chaque carte contient une image, un titre, une courte description et un lien « Voir le TP » :

- **TP Flexbox** : une galerie de cartes qui s'adapte à la taille de l'écran
- **TP Media queries** : une page responsive en « Mobile First »
- **TP Sélecteurs CSS** : cibler des éléments avec les sélecteurs CSS, sans modifier le HTML
- **TP Tableau** : un tableau en HTML et CSS

La page contient aussi une vidéo (`vid/python_tutorial.mp4`), le menu de navigation et le lien vers les mentions légales.

Les TP se trouvent dans le dossier `tp/`.

## Page CV

- Ma formation : BTS CIEL option A à la Providence d'Amiens
- Mes expériences professionnelles : préparateur de commandes puis coordinateur au Drive d'Auchan, puis Technicien Helpdesk N1 chez Tenexa
- Un tableau de mes compétences avec leur niveau : langages, maintenance matérielle, logiciels et systèmes d'exploitation

## Page Contact

Un formulaire de contact avec :

- les champs Nom, Adresse e-mail, Objet (liste déroulante) et Message ;
- une case à cocher pour accepter l'utilisation des données ;
- des champs obligatoires (`required`) et une longueur minimale ou maximale pour le nom et le message ;
- une mention « * = obligatoire » pour repérer les champs à remplir ;
- un bouton « Envoyer ».

## Mentions légales

La page `mtl.html` contient les mentions légales du site : éditeur, hébergement (GitHub Pages), propriété intellectuelle et données personnelles. Toutes les pages y renvoient grâce à un lien dans le pied de page.

## Design

Tout le style est dans `css/style.css` :

- Police Plus Jakarta Sans (Google Fonts)
- Image de fond en plein écran : `workspace_portrait.png` en portrait, `workspace.jpg` en paysage (media query)
- Texte blanc et centré, paragraphes en gras
- Photo de profil de 200 px, centrée avec Flexbox et aux coins arrondis
- Liens du menu en forme de boutons arrondis avec un effet de flou (`backdrop-filter`)
- Galerie de réalisations en Flexbox : les cartes passent à la ligne selon la largeur de l'écran
- Cartes blanches de 250 px avec coins arrondis, ombre légère et image recadrée (`object-fit: cover`)
- Tableau du CV centré, avec des bordures blanches
- Formulaire de contact en colonne (Flexbox), centré, aligné à gauche et limité à 500 px de large
