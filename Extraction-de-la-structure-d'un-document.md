# Extraction de la structure d'un document 

## Grobid HAS


### Cas d'usages potentiels : 
- rapports de la HAS : 
[Dataset](https://www.data.gouv.fr/fr/datasets/628f9c55cde04a0912e8d854/) et [Ressource](https://www.data.gouv.fr/fr/datasets/r/0db9daf9-49f0-4f73-bdb8-f94d7d14867a)
- Lettre de suite de l'ASN : https://www.asn.fr/tout-sur-l-asn/l-asn-en-region/provence-alpes-cote-d-azur/Utilisations-medicales/lettres-de-suite-d-inspection-domaine-medical 
- Données légifrance ? 

### Utilité : 
- indexer une base documentaire
- faciliter la recherche dans ces documents

### Utilité de grobid pour identifier la structure : 
la structure peut bouger donc difficile de le faire avec des expressions régulières


## TO DO
- tester grobid papiers sc -> Pavel a testé mais ca marche pas bien. Arrive à trouver les entêtes mais marche mal pour le reste. 
- annotation à réaliser pour réentrainer ? voir si on peut utiliser https://github.com/allenai/pawls  
- Pour définir le schéma, voir schéma ODD de grobid pour les sc papers: https://github.com/kermitt2/grobid/blob/master/grobid-home/schemas/odd/Grobid.odd et possibilité d'utiser Roma pour définir un schéma ODD customisé : https://roma2.tei-c.org/
- Etudier la structure des doc pour vérifier la pertinence d'utilier ce type de modèle (et notamment valider l'hypothèse de "c'est pas faisable avec des regex simples")
- Lister quels sont les étapes pour entrainer un modèle Grobid


## Annotation 

Schéma envisagé pour la HAS 
### Entêtes 
- Logo 
- Titre 
- Sous-tire
- Date 

### Corps du texte 
- Titre niveau 1
- Titre niveau 2
- Texte correspondant au titre du niveau max

### Notes de bas de pages + les relier au corps du texte
