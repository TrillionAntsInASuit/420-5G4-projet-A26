+++
title = "Notes de cours"
weight = 2
+++

## Introduction à Godot.
<!-- https://docs.godotengine.org/en/stable/about/introduction.html -->
Quand on veut developper un jeu video, il existe plusieurs plateformes qu'on peut utiliser. Un de ceux-ci est Godot Engine. Godot est un moteur de développement de jeux vidéos 2D et 3D, Open Source et communautaire. C'est un outil puissant, qui permet de developper tout type de jeu, pour tout type de platforme et sans aucune limitation d'utilisation.

Le site officiel de Godot le decrit ainsi: "Godot Engine est un moteur de jeu multi-plateforme riche en fonctionnalités pour créer des jeux 2D et 3D à partir d'une interface unifiée. Il fournit un ensemble d'outils usuels afin que les utilisateurs puissent se concentrer sur la création de jeux sans avoir à réinventer la roue." Les jeux sont exportables via les systemes d'exploitation d'ordinateurs (Linux, Windows, etc.), les platformes mobiles (Androis, iOS) et les consoles.

Godot est open source sous la licence permissive du MIT. Le financement de Godot est fait par la fondation a but non lucratif de Godot Foundation.

### Avantages et inconvénients.

Text temp

## Architecture de Godot.
<!-- https://docs.godotengine.org/en/stable/engine_details/architecture/godot_architecture_diagram.html -->

L'architecture de godot est faite en sorte que les responsabilites du moteur sont separes. Elle peut être comprise sous deux angles: **l'architecture interne** et **son système de scènes et de nœuds**.

### Le système de scènes et de nœuds

> **Les nœuds**: Les éléments fondamentaux du jeu. Ils permettent de créer des objets, de gérer leurs propriétés et de définir leurs comportements. (Afficher une image, jouer un son, etc.)

![noeuds](../../images/nodes_and_scenes_nodes.webp)

### Architecture interne

Voici le diagramme de Godot qui decrit les aspects les plus importants de l'architecture de Godot.

![Diagrame](../../images/godot-architecture-diagram.webp)

Comme on peut voir, il existe 5 couches:

> **Couche "Scene"**: Le plus haut niveau de l'architecture. Elle fournit le système de scènes, qui représente le principal moyen de construire les applications et les jeux. Leur code source: [scene](https://github.com/godotengine/godot/tree/master/scene)

> **Couche "Server"**: Implémentent la pluspart des sous-systèmes de Godot, comme les rendus graphiques, les audio, etc. Ce sont en fait des objets singleton initialisés au démarrage du moteur. Leur code source: [servers](https://github.com/godotengine/godot/tree/master/servers)

> **"Drivers/Platform Interface"**: Abstrait les détails de bas niveau propres à chaque plateforme et regroupe les pilotes des API graphiques, les systèmes audio ainsi que les interfaces avec les systèmes d’exploitation. Leur code source: [drivers](https://github.com/godotengine/godot/tree/master/drivers) et [platform](https://github.com/godotengine/godot/tree/master/platform)

> **"Core"**: C'est le coeur du moteur. Il regroupe les fonctionnalités essentielles et les structures de données utilisées dans l’ensemble du moteur. Leur source code: [core](https://github.com/godotengine/godot/tree/master/core)

> **Couche Principale**: Le composant *Main* qui est responsable d'initialiser et gerer le cycle de vie du moteur.



### Fonctionnalités de Godot.
<!-- Features https://docs.godotengine.org/en/stable/about/list_of_features.html -->
Text temp

### Programmation avec GDScript.
<!-- https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/index.html -->
Text temp

### Différences entre jeu 2D et jeu 3D dans Godot.

Text temp

### Sources.

https://docs.godotengine.org/en/stable/