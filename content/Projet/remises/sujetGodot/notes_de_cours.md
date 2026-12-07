+++
title = "Notes de cours"
weight = 2
+++

## Introduction à Godot
<!-- https://docs.godotengine.org/en/stable/about/introduction.html -->

Quand on veut développer un jeu vidéo, il existe plusieurs plateformes qu'on peut utiliser. Un de ceux-ci est Godot Engine. Godot est un moteur de développement de jeux vidéo 2D et 3D, open source et communautaire. C'est un outil puissant, qui permet de développer tout type de jeu, pour tout type de plateforme et sans aucune limitation d'utilisation.

Le site officiel de Godot le décrit ainsi : "Godot Engine est un moteur de jeu multi-plateforme riche en fonctionnalités pour créer des jeux 2D et 3D à partir d'une interface unifiée. Il fournit un ensemble d'outils usuels afin que les utilisateurs puissent se concentrer sur la création de jeux sans avoir à réinventer la roue." Les jeux sont exportables via les systèmes d'exploitation d'ordinateurs (Linux, Windows, etc.), les plateformes mobiles (Android, iOS) et les consoles.

Godot est open source sous la licence permissive du MIT. Le financement de Godot est fait par la fondation à but non lucratif de Godot Foundation.

## Avantages et inconvénients

Text temp

## Architecture de Godot
<!-- https://docs.godotengine.org/en/stable/engine_details/architecture/godot_architecture_diagram.html -->

L'architecture de Godot est faite en sorte que les responsabilités du moteur soient séparées. Elle peut être comprise sous deux angles : **l'architecture interne** et **son système de scènes et de nœuds**.

### Le système de scènes et de nœuds

> **Les nœuds** : Les éléments fondamentaux du jeu. Ils permettent de créer des objets, de gérer leurs propriétés et de définir leurs comportements. (Afficher une image, jouer un son, etc.)

![Nœuds](../../images/nodes_and_scenes_nodes.webp)

Chaque nœud possède les caractéristiques suivantes :

- Un nom
- Des propriétés modifiables
- Ils reçoivent des callbacks pour mettre à jour chaque image
- Possibilité de les étendre avec de nouvelles propriétés et fonctions
- Possibilité de les ajouter à un autre nœud

Les nœuds sont organisés sous forme d'un *arbre de scènes (ou Scene Tree)*. Pour chaque nœud, il y a des "enfants", ce qui permet de regrouper plusieurs fonctionnalités au sein d'un même objet.

Par exemple, un personnage contrôlable pourrait avoir l'organisation suivante :

```text
Player (CharacterBody2D)
├── Sprite2D
├── CollisionShape2D
└── Camera2D
```

Ici, Player est un nœud qui représente le personnage principal. Il contient 3 nœuds enfants : Sprite (apparence), CollisionShape (gérer les collisions) et Camera (suivre les déplacements avec une caméra)

> **Les scènes** : Ce sont des ensembles de nœuds organisés dans un arbre (Player). Les scènes peuvent aussi devenir des nœuds qu'on peut joindre et ajouter à d'autres nœuds en tant qu'enfants.

Les scènes permettent de structurer le code du jeu comme la personne le souhaite. On peut aussi composer des nœuds pour des tâches complexes, comme l'exemple :

![Scène 3D](../../images/nodes_and_scenes_3d_scene_example.webp)

L'éditeur Godot est essentiellement un **éditeur de scènes**. Il sert à éditer des scènes 2D et 3D et des interfaces utilisateur.

Les scènes ont les caractéristiques suivantes :

- Toujours un nœud racine
- On peut les enregistrer sur le disque dur de la machine et les charger plus tard, donc on peut copier et coller des scènes facilement
- On peut créer autant d'instances de scène qu'on veut. Si on suit l'exemple de la scène *Player*, on peut créer 10 personnages à partir de celle-ci


### Architecture interne

Voici le diagramme de Godot qui décrit les aspects les plus importants de l'architecture de Godot.

![Diagramme](../../images/godot-architecture-diagram.webp)

Comme on peut le voir, il existe 5 couches :

> **Couche "Scene"** : Le plus haut niveau de l'architecture. Elle fournit le système de scènes, qui représente le principal moyen de construire les applications et les jeux. Leur code source : [scene](https://github.com/godotengine/godot/tree/master/scene)

> **Couche "Server"** : Implémentent la plupart des sous-systèmes de Godot, comme les rendus graphiques, les audio, etc. Ce sont en fait des objets singleton initialisés au démarrage du moteur. Leur code source : [servers](https://github.com/godotengine/godot/tree/master/servers)

> **"Drivers/Platform Interface"** : Abstrait les détails de bas niveau propres à chaque plateforme et regroupe les pilotes des API graphiques, les systèmes audio ainsi que les interfaces avec les systèmes d'exploitation. Leur code source : [drivers](https://github.com/godotengine/godot/tree/master/drivers) et [platform](https://github.com/godotengine/godot/tree/master/platform)

> **"Core"** : C'est le cœur du moteur. Il regroupe les fonctionnalités essentielles et les structures de données utilisées dans l'ensemble du moteur. Leur code source : [core](https://github.com/godotengine/godot/tree/master/core)

> **Couche Principale** : Le composant *Main* qui est responsable d'initialiser et gérer le cycle de vie du moteur.

### Les signaux
Il existe aussi un troisième concept dans Godot : les signaux. Ce sont des messages que les nœuds émettent quand une action est réalisée, par exemple la pression d'un bouton. Ce signal peut être capté par d'autres nœuds et appeler une fonction.

Sans un signal, le nœud ne peut pas réagir à un changement ou un événement qui vient d'un autre nœud sans qu'il n'ait à stocker des références l'un de l'autre. C'est pour cela que les signaux limitent le *couplage*, qui détermine le niveau d'interaction entre deux composants (dans ce cas-ci, deux nœuds).

Comment ça fonctionne :

1. Le nœud a un signal (par exemple, détecter l'entrée dans une maison).
2. Dès que l'action est déclenchée, le signal envoie un message.
3. Le nœud qui est supposé recevoir le signal s'y connecte, soit dans l'éditeur (l'onglet des signaux du nœud), soit dans le code.
4. Une fois connecté (ou reçu), la fonction appropriée est exécutée

## Fonctionnalités de Godot
<!-- Features https://docs.godotengine.org/en/stable/about/list_of_features.html -->

Text temp

## Programmation avec GDScript
<!-- https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/index.html -->

Text temp

## Différences entre jeu 2D et jeu 3D dans Godot

Text temp

## Sources

https://docs.godotengine.org/en/stable/
https://docs.godotengine.org/fr/4.x/getting_started/step_by_step/nodes_and_scenes.html?trk=article-ssr-frontend-pulse_little-text-block
https://docs.godotengine.org/fr/4.x/engine_details/architecture/godot_architecture_diagram.html
https://docs.godotengine.org/fr/4.x/getting_started/step_by_step/signals.html
https://fr.wikipedia.org/wiki/Couplage_(informatique)