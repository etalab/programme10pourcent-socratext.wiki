# Cas d'usage d'extraction d'info des tickets de caisse 


Enquete 2022 budget des familles de l'INSEE: on a pas les tickets de caisse (l'insee en a mais pas numérisé ). La prochaine enquête aura lieu en 2026. On pourra aussi identifier d'autres cas d'usages dans les administrations. 

Pour aller plus loin dans l'investigation de ce cas d'usage : 
- demander ce qui est extrait des tickets de caisse par les enquêteurs 
- Contact avec le service stat belge qui a la même problématique
- Identifier d'autres cas d'usage dans d'autres administrations  

## Etapes du projets 

- Consituer un jeu de donnes (objectif dans un premier temps de 100 tickets de caisse) et les mettre dans le dossier partagé (lien donné dans le tchap du projet)
- Créer un schéma d'annotation: 
Regarder le schéma de CORD et l'adapater au besoin des tickets français (CORD est un dataset avec des tickets indonésiens)
- Annotation avec Label Studio (une instance sera déployée par Etalab et on pourra commencer à annoter la semaine du 24/10)
- Entrainement du modèle layoutLM
- Développer une app pour montrer les résultats du modèle


## Méthodo de labelisation 

Combiner annotation manuelle et annotation automatique 

- Automation ex-ante : box doctr (qui fournit des délimitations de boxes pour chaque mot et fournit les résultats de l'OCR pour chaque box)
- Annotation manuelle des box avec les différents labels du 
- Automatiion ex-post: 
    - détection de lignes afin de grouper les catégories "name"; "quantity", "prix", "taux de tva" ensemble  
    - ajout de la caractéristique is key (pour une liste de labels données, lorsqu'il n'y a pas de nombre dans le texte, on dit que c'est une clé)
    - post-processing pour obtenir un jeu de données structurées avec les colonnes: 
        - ticket ID
        - Item ID
        - Quantité
        - Prix unitaire 
        - Unité (unité, kg, etc)
        - prix total
        - taux de tva
        - Item name 
        - Date 

(ces catégories recoupent partiellement celles de CORD, listées dans le readme du repo : https://github.com/clovaai/cord)


## Phase d'entrainement 

Tester le modèle layoutLM, en s'inspirant de l'application de modèle au dataset CORD : 
- https://github.com/NielsRogsoge/Transformers-Tutorials/tree/master/LayoutLMv2/CORD 
