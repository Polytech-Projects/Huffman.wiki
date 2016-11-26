Cette page contient toutes les structures de données servant à représenter les modèles du projet.

# L'arbre
* Représenté par une liste doublement chaîné (afin de pouvoir descendre et remonter dans l'arbre facilement)
* Chaque nœud de l'arbre contiendra son ordre/poids
* Un tableau de **256 pointeurs** (taille de la table ASCII) stockera le **pointeur de chaque caractère** avec pour indice le poids/ordre lui correspondant (permet un parcours rapide lors des rééquilibrage)

```c
// Représente à la fois un noeud et une feuille ?
typedef struct noeud {
  struct noeud * prec;
  struct noeud * suiv;
  char val;
  int ord_gal;
}
```