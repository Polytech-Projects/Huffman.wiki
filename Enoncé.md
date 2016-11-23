# Huffman adaptatif - Objectif
1. Contruire l'arbre de Huffman/Gallaga à la volée
  1. Conserver l'ordre (poids) des nœuds en largeur

# Déroulement de l'algorithme
1. On commence avec un arbre ayant un caractère inconnu
2. On lit le 1er caractère et on le place au somment de l'arbre, **on incrémente son poids**
3. On lit le prochain caractère, s'il est déjà dans l'arbre on **réorganise** l'arbre puis on **incrémente** le nœud. On **recommence** jusqu'à ce que l'arbre soit à nouveau **[rééquilibré](#le-rééquilibrage)**.

# Le rééquilibrage

![partie-1](http://image.noelshack.com/fichiers/2016/47/1479924292-15146660-10210023780407726-661211985-o.jpg)
![partie-2](http://image.noelshack.com/fichiers/2016/47/1479924292-15182451-10210023780527729-576050868-o.jpg)
![partie-3](http://image.noelshack.com/fichiers/2016/47/1479924292-15152325-10210023780647732-615651088-o.jpg)
![partie-4-fin](http://image.noelshack.com/fichiers/2016/47/1479924292-15152502-10210023780687733-889073313-o.jpg)