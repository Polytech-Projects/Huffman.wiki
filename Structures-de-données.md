Cette page contient toutes les structures de données servant à représenter les modèles du projet.

# Structure de l'arbre (liste doublement chainée)
```c
// Représente à la fois un noeud et une feuille ?
typedef struct t_noeud {
  struct t_noeud * parent;
  struct t_noeud * fg; // Fils gauche
  struct t_noeud * fd; // Fils droit
  char val; // Contient la lettre ASCII
  int ord_gal;
  int poids; // Poids de 'val'
} t_noeud, *ptr_t_noeud;
```

# Tableau de pointeurs sur noeuds
Un tableau de **256 pointeurs** (taille de la table ASCII) stockera le **pointeur de chaque caractère** (permet un parcours rapide lors des rééquilibrage).

Il sert à retrouver facilement un caractère par rapport à son ordre de Gallager, le tableau est ordonné par ordre décroissant par rapport à l'ordre de Gallager et la position des feuilles dans l'arbre (la plus à gauche aura l'indice le plus petit de ceux du même ordre qu'elle).
```c
ptr_t_noeud ordre_gallager[256];
```