# Preprocessing d'images 

Test de différentes librairies pour le preprocessing d'images (recadrage, débruitage, passer d'un trapèze à un rectangle)
En utilisant le dataset CORD (https://github.com/clovaai/cord). 

- Avec OpenCV -> Jean-Bapstiste
Correction des trapèze; pour le moment il faut sélectionner à la main les coins du trapèze (a priori difficile d'automatiser cette étape-. 

- Avec pillow -> Guillaume / Alix
- passage de l'image sur des nuances de gris
- Améliorer la netteté en utilisant une fonction qui permet d'enlever des valeurs aberrantes
- Exclure l'arrière plan 
- Détection de formes géométrique: 

Question : est-ce que des librairies de document understanding incluent des briques de preprocessing. 
Méthode de détection de lignes : permettrait ensuite d'aligner les images pas droites en calculant un angle de rotation 