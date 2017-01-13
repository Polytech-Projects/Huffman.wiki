# Huffman adaptatif - Objectif
1. Contruire l'arbre de Huffman à la volée
  1. Conserver l'ordre Gallager

# Arbre de Huffman
Un arbre de codage Huffman est un arbre de Huffman si et seulement si on peut y définir un ordre (dit ordre de Gallager) sur les nœuds:
* Les nœuds sont numérotés `u1,...,u2k+1` et:
  * Les poids des `ui` sont décroissants
  * `u2i` et `u2i+1` sont frères pour tout `i` appartenant à `{1...k}`

# Déroulement de l'algorithme
1. On crée un caractère virtuel "caractère inconnu"
2. On initialise l' [[arbre|rapport-1#structure-de-larbre-liste-doublement-chain%C3%A9e]] avec une unique feuille portant le caractère inconnu et un poids 0
3. Pour chaque caractère `c` lu:
  * Si `c` est dans l'arbre:
    * Écrire le code de `c`
    * Incrémenter le poids de `c` dans l'arbre et mettre à jour l'arbre (doit rester un arbre de Huffmann, cf. [rééquilibrage](#le-rééquilibrage))
  * Si `c` n'est pas dans l'arbre:
    * Écrire le code du "caractère inconnu" suivi du code ASCII du caractère (eg. 010a)
    * Remplacer le "caractère inconnu" par un nœud dont le fils gauche est la feuille `c` (poids 1) et le fils droit le droit le "caractère inconnu" (poids 0) et mettre l'arbre à jour.

# Le rééquilibrage
Soit `Tn` un arbre de Huffman au rang `n` et `u1,...,u2K-1` un ordre de Gallager sur ses nœuds.

On suppose que la lettre courante `x` est présente dans l'arbre et que le nœud correspondant est `u`. Répéter tant que `u` n'est pas la racine (de quoi, de l'arbre ? Doit forcément tout remonter ?):
* Soit `b` le premier nœud classé avec le poids de `u`
* Échanger les pères de `u` et `b` dans l'ordre de Gallager
* Incrémenter le poids de `u` (poids = nombre d'occurrences)
* faire `u <- père(u)`

Tirer du [pdf](http://alexandra.bac.perso.luminy.univ-amu.fr/resources/Projets/Bac/Huffmann_adapt.pdf).

![partie-1](http://image.noelshack.com/fichiers/2016/47/1479924292-15146660-10210023780407726-661211985-o.jpg)
![partie-2](http://pic.hugodg.fr/Office%20Lens%2020161126-194902.jpg)
![partie-3](http://image.noelshack.com/fichiers/2016/47/1479924292-15152325-10210023780647732-615651088-o.jpg)
![partie-4-fin](http://image.noelshack.com/fichiers/2016/47/1479924292-15152502-10210023780687733-889073313-o.jpg)