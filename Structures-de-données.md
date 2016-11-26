Cette page contient toutes les structures de données servant à représenter les modèles du projet.

# L'arbre
* Représenté par une liste doublement chaîné (afin de pouvoir descendre et remonter dans l'arbre facilement?)
* Chaque nœud de l'arbre contiendra son ordre
* Un tableau de **256 pointeurs** (taille de la table ASCII) stockera le **pointeur de chaque caractère** avec pour indice le poids/ordre lui correspondant (permet un parcours rapide lors des rééquilibrage)

## Structure de l'arbre
```c
// Représente à la fois un noeud et une feuille ?
typedef struct t_noeud {
  struct t_noeud * fg; // Fils gauche
  struct t_noeud * fd; // Fils droit
  char val; // Contient la lettre ASCII
  int ord_gal;
  int poids; // Poids de 'val'
} t_noeud, *ptr_t_noeud;
```

## Tableau de pointeurs sur noeuds
Il sert à retrouver facilement un caractère par rapport à son ordre de Gallager.
```c
ptr_t_noeud ordre_gallager[256];
```

## Liste doublement chaînée
Chaque éléments de la liste contient un ordre de Gallager associé à un poids.

Évite la aussi de parcourir tout l'arbre ? (Pour quel opération déjà?)
```c
typedef struct t_liste_d {
  struct t_liste_d * prec;
  struct t_liste_d * suiv;
  int ord_gal;
  int poids;
} t_liste_d, *ptr_t_liste_d;
```