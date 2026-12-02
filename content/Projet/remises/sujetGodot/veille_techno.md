+++
title = "Veille technologique"
weight = 1
+++

## Information sur la requete

- **Outil**: Claude
- **Modele et Version**: Sonnet 5.5 
- **Mode actif**: Medium
- **Date**: 1 dec 2026, 6:25 PM

## Prompt

Explique-moi le fonctionnement de Godot, ses caractéristiques ainsi que ses différences avec les autres moteurs de jeu.

## Réponse de LLM

##### **Godot Engine : fonctionnement, caractéristiques et comparaison**
**Ce que c'est**

Godot est un moteur de jeu gratuit et open source (licence MIT, d'après mes connaissances générales), développé par une communauté de contributeurs. Il permet de faire des jeux 2D et 3D et d'exporter vers PC, mobile et web.

**Version actuelle** : d'après le site officiel, Godot 4.6 ouvre une phase de polissage, d'améliorations de confort et d'optimisation des performances. Une première version de maintenance, la 4.6.1, est sortie en février 2026. Je n'ai pas trouvé de version plus récente, mais je ne peux pas exclure qu'il en existe une. Vérifie sur godotengine.org. [godotengine](https://godotengine.org/blog/release/) [godotengine](https://godotengine.org/blog/release/)


**Comment ça fonctionne**

**Nœuds et scènes**. C'est le cœur de la philosophie de Godot.

Un **nœud** est une brique avec une fonction précise (sprite, caméra, collision, son, bouton d'interface…).
Une **scène** est un arbre de nœuds sauvegardé comme un ensemble réutilisable. Un joueur, un ennemi, un niveau ou un menu sont chacun une scène.
Les scènes s'imbriquent : un niveau contient des instances d'ennemis, qui sont elles-mêmes des scènes.

**Signaux.** Un nœud peut émettre un événement (« bouton cliqué », « ennemi mort ») auquel d'autres nœuds s'abonnent. Cela évite de coupler le code directement.

**Langages de script**

**GDScript** : langage maison, proche de Python, intégré à l'éditeur.
**C#** : via la version « .NET » du moteur.
**C++ et autres langages** : via GDExtension, pour ajouter des modules natifs sans recompiler le moteur (d'après mes connaissances générales).

**Rendu.** Godot 4 propose plusieurs moteurs de rendu. D'après la page de la version 4.3, les backends Forward+ et Mobile reposent sur le RenderingDevice, et le backend Compatibility était considéré comme complet à partir de cette version. Le choix dépend de la cible : Forward+ pour le haut de gamme, Mobile pour les appareils modestes, Compatibility pour le matériel ancien et le web. [godotengine](https://godotengine.org/releases/4.3/) [godotengine](https://godotengine.org/releases/4.3/)


**Éditeur.** L'éditeur est léger et très intégré (code, scènes, animations, shaders, débogage). Il est lui-même construit avec le moteur, avec le même système de nœuds.

![Tableau](../../images/tableau.png)

Les points forts, les licences et les langages viennent de mes connaissances générales et peuvent avoir changé. Les conditions de licence d'Unity et d'Unreal ont notamment évolué plusieurs fois ces dernières années, donc vérifie les tarifs actuels avant de t'engager.

**Ce qui distingue vraiment Godot :**

>**Open source sans condition.** Tu peux lire, modifier et redistribuer le moteur. Il n'y a ni redevance, ni compte obligatoire.

>**Léger.** Il se lance sans installation lourde, ce qui change beaucoup par rapport aux moteurs plus gros.

>**2D vraiment native.** La 2D n'est pas de la 3D aplatie : elle travaille en pixels réels, ce qui est un vrai avantage pour les jeux en pixel art.

>**Architecture simple à apprendre.** Tout passe par le même concept (nœud/scène), alors que d'autres moteurs empilent davantage de systèmes.



**Limites à connaître**

>**3D moins avancée qu'Unreal** pour le photoréalisme et les très gros mondes. Godot est correct en 3D, mais pas son terrain de prédilection.

>**Écosystème plus petit** : moins de plugins, d'assets et de tutoriels qu'Unity.

>**Consoles** : à ma connaissance, il n'y a pas d'export console officiel intégré, à cause des accords de confidentialité des constructeurs. Il faut passer par des prestataires tiers. À vérifier si c'est ta cible.

>**C# sur le web**: à ma connaissance, l'export web n'était pas supporté pour C# dans Godot 4, mais je ne sais pas si cela a changé depuis.

Si tu me dis le type de jeu que tu veux faire (2D, 3D, mobile, etc.), je peux te dire si Godot est un bon choix.

## Sources citees par le LLM

https://godotengine.org/blog/release/ (Blog de Godot, versions. La version actualle est 4.6/4.6.1)

https://godotengine.org/releases/4.3/ (Page de la version 4.3) Moteurs de rendu (Forward+, Mobile, Compatibility)


## Dicussion

- Nous pouvons remarquer d'abord quels themes le LLM a aborde: Il nous a donne la version actuelle, ainsi qu'une petite definition ce *Godot Engine*. Il nous a ensuite explique comment ca fonctionne avec les noeuds et les scenes, le langage de script qu'il faut utiliser, les moteurs de rendu et l'editeur, qui est construit par le moteur. Nous pouvons voir aussi une comparaison du moteur Godot avec les autres moteurs, dont *Unity*, *Unreal Engine* et *GameMaker* au sujet du cout de la license, les points forts, l'architecture, le langage principal et le code source. Il donne finalement les limites de Godot ainsi que ce qui distingue Godot des autres.
- Malheureusement, il a oublie certains themes importants:
> **Le moteur de physique**: Deplace les objets selon des lois simulees et detecte quand ils se touchent. Il existe des moteurs 2D et 3D

> **L'animation**: Les outils utilises pour animer des choses, comme une personne qui marche, un menu qui glisse, etc. AnimationPlayer est un lecteur d'animations qui enregistres les changemenets et AnimationTree, des abres d'animations pour melanger ou enchainer des animations.

> **Le reseau**: Sert a rendre le multijoueur possible, Godot integre une API de multijoueur de haut niveau et des protocoles de bas niveau.

> **Godot 3 vs Godot 4**: Les principales differences entre les deux versions

> **Le Financement**: Comment c'est possible qu'un moteur gratuit et open source soit financie. (Godot foundation)

- Nous pouvons aussi remarque quelques problemes d'exactitude: La version la plus recente de Godot est *4.7*, loin du 4.6 ou 4.3 donne par Claude. A cause du melange de versions, les informations sont melangees et perimees. Par exemple, *4.7* a *AreaLight3D*, un nouveau noeud pour les sources de lumieres rectangulaires, ainsi qu'un changement d'interface avec plus d'informations. Il demande aussi si l'exportation web C# est devenu supporte dans Godot 4, sans le savoir lui-meme.

Nous n'avons jamais utilise Godot avant, donc vous allez nous suivre avec l'apprentissage.

### Audit des citations.

Text temp

### Comparaison méthodologique.

Text temp

### Source pivot.

Text temp

### Le corpus pour les notes de cours.

https://docs.godotengine.org/en/stable/

Cette source est choisie parce qu’il s’agit de la documentation officielle de Godot.

### Quelques sources réseaux sociaux / chaine youtube.

Text temp