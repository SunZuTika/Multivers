# Axiomes et définitions de travail

## Statut du document

Ce document établit le vocabulaire et les postulats provisoires utilisés pour construire les modèles de Multivers. Il ne présente pas comme acquis des faits qui restent à démontrer. Les éléments ci-dessous sont des conventions de formalisation initiales, susceptibles d'être précisés, modifiés ou abandonnés.

## 1. Définitions préliminaires

### 1.1 État

Un **état** est un élément d'un ensemble mathématique spécifié décrivant la configuration d'un système à un instant ou à un indice donné.

On note généralement un état (x\in X), où (X) est l'espace d'états du modèle.

### 1.2 Temps ou ordre d'évolution

Une structure temporelle (T) est un ensemble muni d'une relation d'ordre ou d'une structure plus riche, selon le modèle étudié. Le temps peut être discret, continu ou partiellement ordonné ; le choix doit être explicite dans chaque formalisation.

### 1.3 Trajectoire

Une **trajectoire** est une application décrivant une succession d'états. Dans un modèle simple, elle peut être représentée par une fonction (h:T\to X).

### 1.4 Univers

Le terme **univers** désigne, dans le cadre mathématique, une structure ou une histoire complète définie par les objets et relations du modèle. Il ne présuppose pas que chaque élément mathématique corresponde à un univers physique réel.

### 1.5 Bifurcation

Une **bifurcation** est une situation dans laquelle, à partir d'un état ou d'une histoire commune, le modèle autorise plusieurs évolutions distinctes. Il faut préciser si ces évolutions sont des possibilités abstraites, des branches d'un modèle probabiliste ou des branches interprétées comme physiquement réelles.

### 1.6 Observateur ou agent

Un **observateur** est un système auquel le modèle associe un état interne, des interactions ou des informations accessibles. L'emploi de ce terme ne suppose pas une théorie particulière de la conscience.

### 1.7 Historique

L'**historique** d'un système est la suite ordonnée des états et événements retenus par le modèle. Il peut être complet ou limité à une fenêtre temporelle.

### 1.8 Mémoire

La **mémoire** est une représentation interne ou externe d'informations relatives à des états ou événements antérieurs. Elle doit être distinguée de l'historique objectif défini par le modèle.

## 2. Cadre structurel provisoire

On considère la structure :

\[
\mathcal{M}=(U,T,A,C,D,H)
\]

avec les interprétations de travail suivantes :

- (U) : collection des univers, histoires ou trajectoires considérés ;
- (T) : structure temporelle ou ordre d'évolution ;
- (A) : collection des agents ou observateurs ;
- (C) : espace des configurations ou états ;
- (D) : relations ou règles de décision et de bifurcation ;
- (H) : historiques associés aux trajectoires et aux observateurs.

Cette notation ne suffit pas encore à définir une structure mathématique complète. Il reste notamment à préciser les types de chaque ensemble, les fonctions, les relations, les conditions de compatibilité et les axiomes qui les relient.

## 3. Principes de formalisation

Les principes suivants guident la construction du modèle :

1. **Non-ambiguïté :** chaque terme technique reçoit une définition stable.
2. **Typage :** chaque variable, ensemble, fonction et relation possède un domaine et un codomaine explicites.
3. **Cohérence :** les axiomes ne doivent pas conduire à une contradiction logique.
4. **Traçabilité :** chaque résultat indique les définitions et hypothèses dont il dépend.
5. **Réfutabilité :** les hypothèses physiques doivent, lorsque possible, conduire à des conséquences confrontables à l'observation.
6. **Séparation des niveaux :** une possibilité mathématique, une interprétation physique et un fait expérimental sont trois statuts distincts.

## 4. Questions axiomatiques ouvertes

- La notion d'univers doit-elle être primitive ou définie à partir d'une histoire maximale ?
- Les trajectoires sont-elles des fonctions sur un temps commun ou des objets pouvant posséder leurs propres paramètres temporels ?
- Une bifurcation représente-t-elle une relation de possibilité, une évolution probabiliste ou une pluralité ontologique ?
- Quelles conditions définissent un passé commun ?
- Quelle relation permet de comparer ou d'identifier des états appartenant à des trajectoires différentes ?
- Comment formaliser la conservation, la transformation et la perte d'information ?
- Quelles propriétés minimales caractérisent un observateur dans le modèle ?
- Quelles conditions définissent une continuité d'identité fonctionnelle ?

## 5. Règle de publication

Aucun énoncé ne doit être qualifié de théorème sans preuve complète. Les conjectures, intuitions, hypothèses et résultats négatifs doivent être conservés avec leur statut clairement indiqué. Toute modification d'un axiome doit entraîner une vérification des résultats qui en dépendent.
