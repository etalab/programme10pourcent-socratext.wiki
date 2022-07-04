## Logiciels d'annotation 

### LabelStudio 
`

* Labelling set up OCR : n'applique pas nativement de modèle, permet de sélectionner des zones dans un texte (que l'on peut labeliser en texte, handwritten, ou autre catégorie que l'on peut définir)
* Labelling set up ComputerVision/Bounding boxes: peut-être utilisée après avoir fait tourner un modèle d'OCR (doctr par exemple) puis pour labéliser certains mots (avec les tags que l'on peut définir)
* Pour les PDF numérisés, il faut au préalable les convertir en fichier texte pour utiliser le "labelling set up" NER pour extraire de l'info (avec des tags que l'on peut définir)
