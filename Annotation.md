## Logiciels d'annotation 

### LabelStudio 

* Labelling set up OCR : n'applique pas nativement de modèle, permet de sélectionner des zones dans un texte (que l'on peut labeliser en texte, handwritten, ou autre catégorie que l'on peut définir)
* Labelling set up ComputerVision/Bounding boxes: peut-être utilisée après avoir fait tourner un modèle d'OCR (doctr par exemple) puis pour labéliser certains mots (avec les tags que l'on peut définir)
* Pour les PDF numérisés, il faut au préalable les convertir en fichier texte pour utiliser le "labelling set up" NER pour extraire de l'info (avec des tags que l'on peut définir)

A tester : la fonctionnalité de pré-annotation par un modèle de ML. 

### PAWLS: PDF Annotation With Labels and Structure

Démo ici : https://pawls.apps.allenai.org/
Article ici : (également dans la section Annotation sur Zotero) : https://aclanthology.org/2021.acl-demo.31/ 
Source code : https://github.com/allenai/pawls

PAWLS supports span-based textual annotation, N-ary relations and freeform, non-textual bounding boxes, all of which can be exported in convenient formats for training multi-modal machine learning models.

![](https://github.com/etalab-ia/Socratext/blob/master/images/PAWLS.png)

PAWLS pre-processes PDFs before they are rendered in the UI to extract the bounding boxes of every token present in the document. This allows a variety of interactive labelling features described below. Users can choose between different preprocessors based on their needs, such as GROBID 2 and PdfPlumber 3 for digital-born PDFs, or Tesseract 4 for Optical Character Recognition (OCR) in PDFs which have been scanned, or are otherwise low quality. -> Le plus : traite les PDF numériques ou scannés