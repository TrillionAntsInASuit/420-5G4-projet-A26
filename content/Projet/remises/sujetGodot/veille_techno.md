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

https://godotengine.org/blog/release/

https://godotengine.org/releases/4.3/


#### Dicussion

Text discussion

### Audit des citations.

Text temp

### Comparaison méthodologique.

Text temp

### Source pivot.

Text temp

### Le corpus pour les notes de cours.

Text temp

### Quelques sources réseaux sociaux / chaine youtube.

Text temp