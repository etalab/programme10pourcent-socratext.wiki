Extraction d'info des CV 

Jeu de données ouvert : https://github.com/arefinnomi/curriculum_vitae_data 

Limitation : si on part de jeux de données PDF numériques : on aura pas les problèmes de qualités d'images qu'on a pour les PDF scannées

Eléments à extraire : 
* nom 
* prénom 
* genre 
* date de naissance
* nom du métier 
* permis 
* mail
* numéro de téléphone
* url 
* nationalité 
* langues 
* formation (niveau d'études, domaine de formation)
* compétences
* hobbies 


Question: 
Comment traiter les picto / éléments graphiques (logos pour les langages de programmation, visuels pour le niveau en langue (jauges, étoiles), etc.)



Logiciel d'annotation: tester PAWLS 

Traduction :  tester https://github.com/facebookresearch/fairseq (couteux mais marche bien) - éventuellement Deeple (moins coûteux mais marche moins bien).
On est sur des PDF numériques, donc on pourrait les traduire directement 

Conversion image après la traduction 

LayoutLM à tester : https://github.com/microsoft/unilm/tree/master/layoutlm 