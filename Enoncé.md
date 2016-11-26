# Huffman adaptatif - Objectif
1. Contruire l'arbre de Huffman à la volée
  1. Conserver l'ordre Gallager des nœuds en largeur

# Déroulement de l'algorithme
1. On commence avec un [[arbre|structures-de-données#larbre]] ayant un caractère inconnu.
2. On lit le 1er caractère et on le place au somment de l'arbre, **on incrémente son poids**.
3. On lit le prochain caractère, s'il est déjà dans l'arbre on **[rééquilibre](#le-rééquilibrage)** celui-ci.

# Le rééquilibrage
**Il a lieu si** la somme total des poids des éléments d'une "ligne" être plus grande que l'ordre de Gallager du parent.

L'équilibrage consiste à effectuer les étapes suivantes:

1. Echanger le noeud concerné avec le premier du même poids.
2. Incrémenter son poids une fois l'échange terminé.
3. Repartir de l'étape 1. pour le parent jusqu'à ce que ce soit terminé (le poids du noeud concerné est inférieur à celui de son voisin/parent).

![partie-1](http://image.noelshack.com/fichiers/2016/47/1479924292-15146660-10210023780407726-661211985-o.jpg)
![partie-2](http://image.noelshack.com/fichiers/2016/47/1479924292-15182451-10210023780527729-576050868-o.jpg)
![partie-3](http://image.noelshack.com/fichiers/2016/47/1479924292-15152325-10210023780647732-615651088-o.jpg)
![partie-4-fin](http://image.noelshack.com/fichiers/2016/47/1479924292-15152502-10210023780687733-889073313-o.jpg)