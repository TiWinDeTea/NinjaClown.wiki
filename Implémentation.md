Architecture Modèle-Vue-Adapteur : la vue charge uniquement les données de la vue, et le modèle uniquement les données du modèle (data slicing)
(1 thread pour la vue, 1 thread pour le modèle)

Insérer un truc pour gérer les ressources quelque part

### données
Grille pour les élements statiques/qui prennent une case entière (murs, etc...), et pour les élements interactifs non mobiles (portes, …)

Côté modèle : Quadtree pour les trucs mobiles (mobs, joueurs, projectiles, …)

Objets de type P dans le quadtree. P contient la position (.hitbox(), .sethitbox()) + un pointeur vers un mob (polymorphisme)

Côté vue : unordered_map d’entités


### Les trucs en suspens

À voir : utiliser l’éditeur de map tiled ?

Format sauvegarde : dépendant du système d’édition de fichier