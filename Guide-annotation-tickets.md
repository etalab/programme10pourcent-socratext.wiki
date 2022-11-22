# Guide annotation tickets    
    
## Les labels: 
- date : la date (jour / mois / année) de l'achat, ne pas tagguer l'heure
- magasin: le nom de l'enseigne dont est issu le ticket de caisse (si le nom du magasin appart deux fois, il suffit de le tagguer une fois). Si le type de magasin apparait juste avant le nom ("restaurant Chez Raymond"), on taggue également le type.
- item_name: pour chaque ligne d'achat, le nom de l'item (si plusieurs boites, tagguer chacune des boites)
- item_unit_price: le prix à l'unité (si un seul article acheté, il sera confondu avec le item_total_price, lorsque c'est le cas et lorsqu'il n'y a qu'un seul prix affiché dans la ligne, mettre le tag "item_total_price")
- item_quantity : la quantité de l'item (peut être un entier ou un poids par exemple)
- item_total_price : le prix total de la ligne. 
- taux_tva : le taux de tva (pour chaque ligne, il arrive souvent que la tva soit indiquée via un code tva (voir tag ci-dessous))
- code_tva: lorsque le taux appliqué à une ligne est indiqué via un code, tagguer par code tva. Il y aura alors un tableau de correspondance, il faudra alors tagguer les éléments du tableau avec code_tva pour le code et taux_tva pour le taux. La reconcialiation ex-post des lignes (par un traitement codé en python) permettra de reconstituer le tableau
- total_price: le prix total TTC incluant le symbole de la monnaie si celui-ci apparait après le prix.
- total_price_ht: le prix total HT 
- no_tag: lorsque vous avez attribué le mauvais tag à une box, vous pouvez revenir en arrière (avec le bouton "retour en arrière"). Si vous en apercevez après avoir déjà réalisé d'autres annotation, vous ne pouvez pas supprimer le tag mal attribué et pouvez seulement lui en attribuer un autre (soit un autre tag soit le tag "no-tag" qui correspond à aucun tag)


## Quelques précisions sur des cas particuliers 


- Quand la même info est présente plusieurs fois : on taggue seulement l'info la plus explicite (ex Total : xx euros) et il n'est pas nécessaire de mettre le tag lorsque l'information est présente une seconde fois. 
- expliquer code / taux tva (et les traitements ex-post pour retraiter l'info à l'aide de l'identification des lignes)
- Lorsque l'info n'est pas bien capturée par la boite (ex ) on ne la corrige pas (on cherche dans un premier temps à faire un algo qui prédit la catégorie de chaque boite et non un algo de bout en bout qui fait de l'ocr)
- Lorsque dans la même box, on a 2*1,67 (soit la quantité et le prix unitaire), on annote la box avec item_unit_price