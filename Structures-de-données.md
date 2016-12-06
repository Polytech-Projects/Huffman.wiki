Cette page contient toutes les structures de données servant à représenter les modèles du projet.

# Structure de l'arbre (liste doublement chainée)
```c
// Représente à la fois un noeud et une feuille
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

Il sert à retrouver facilement un caractère dans le tableau et donc de savoir si celui-ci est déjà présent où non dans l'arbre (vaut NULL dans le cas où n'est pas présent).
```c
ptr_t_noeud position_caractères[256];
```

# Liste/tableau de l'ordre de Gallager

Est **ordonné par ordre décroissant** par rapport à l'ordre de Gallager et à la **position des feuilles** dans l'arbre (la plus à gauche aura l'indice le plus petit de ceux du même ordre qu'elle).

```c
ptr_t_noeud ordre_gallager[256];
```
ou
```c
ptr_t_liste ordre_gallager;
```
Vu que c'est ordonnée, on préférera un tableau ?