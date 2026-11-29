# Modèle mathématique initial

## 1. Objet

Ce document rassemble les premières structures mathématiques envisagées pour étudier les trajectoires, les bifurcations, l'information et les observateurs. Il s'agit d'un cadre de travail, non d'une théorie achevée.

## 2. Structure générale

On utilise provisoirement la notation :

\[
\mathcal{M}=(U,T,A,C,D,H).
\]

Les objets sont interprétés dans [axiomes.md](axiomes.md). Pour obtenir une structure mathématique bien définie, il faudra préciser les ensembles, leurs relations et les applications qui les relient.

## 3. Trajectoires et passé commun

Soit (T) un ensemble ordonné et (X) un espace d'états. Deux trajectoires peuvent être représentées par :

\[
h_1:T\to X,\qquad h_2:T\to X.
\]

Pour un instant (t_0\in T), elles partagent un passé jusqu'à (t_0) si :

\[
\forall t\leq t_0,\quad h_1(t)=h_2(t).
\]

Elles divergent après (t_0) si :

\[
\exists t>t_0,\quad h_1(t)\ne h_2(t).
\]

Ces relations décrivent une propriété de trajectoires dans un modèle. Elles ne démontrent pas que les trajectoires correspondent à des univers physiquement distincts.

## 4. Bifurcation

Une représentation élémentaire d'une bifurcation peut être donnée par une relation de transition :

\[
R\subseteq X\times X.
\]

Pour un état (x\in X), l'ensemble de ses successeurs est :

\[
\operatorname{Succ}(x)=\{y\in X\mid (x,y)\in R\}.
\]

Une bifurcation au sens relationnel apparaît lorsque :

\[
|\operatorname{Succ}(x)|>1.
\]

Cette définition est purement structurelle. Elle ne dit pas si plusieurs successeurs sont tous réalisés, si l'un est sélectionné, ou si une distribution de probabilité leur est associée. Ces interprétations doivent être étudiées séparément.

## 5. Information et mémoire

On distingue :

- l'historique (H), qui décrit les états antérieurs retenus par le modèle ;
- la mémoire (M), qui décrit l'information effectivement stockée ou accessible à un agent.

Une mémoire peut être représentée par une application :

\[
m:A\times T\to \mathcal{I},
\]

où \(\mathcal{I}\) est un espace d'informations à définir.

Il reste à spécifier les règles de mise à jour, les pertes d'information, les erreurs, les compressions et les éventuelles contraintes de conservation.

## 6. Observateur et continuité fonctionnelle

Un observateur (a\in A) peut être décrit par un état interne (s_a(t)) et une mémoire (m_a(t)). Une représentation provisoire est :

\[
S_a(t)=(H_a(t),M_a(t),E_a(t)),
\]

où (H_a(t)) désigne l'historique associé, (M_a(t)) la mémoire disponible et (E_a(t)) un état interne ou expérientiel défini par le modèle.

Cette écriture est un schéma de variables. Elle ne constitue pas une définition scientifique de la conscience. Une relation de continuité fonctionnelle devra être définie à partir de critères explicites : persistance de l'information, relations causales, transformations admissibles et conditions d'identité.

## 7. Axes M1 à M4

### M1 — Bifurcation décisionnelle

Formaliser les états de décision, les contraintes, les transitions et les ensembles de trajectoires accessibles. Distinguer choix, hasard, déterminisme et indétermination.

### M2 — Continuité informationnelle

Étudier les informations communes à plusieurs trajectoires, leurs transformations et les conditions permettant de mesurer leur conservation ou leur perte.

### M3 — Autonomie de l'observateur

Définir les agents, leurs états internes, leurs interactions avec l'environnement et les informations auxquelles ils ont accès. Distinguer autonomie mathématique et libre arbitre au sens philosophique ou physique.

### M4 — Continuité vécue

Étudier les critères de continuité fonctionnelle d'un système au cours du temps, notamment la mémoire, l'évolution des états internes et les relations entre états successifs. Toute conclusion sur l'expérience subjective exige des hypothèses supplémentaires.

## 8. Proposition de travail M-P1

**Énoncé exploratoire — continuité fonctionnelle locale**

On cherche à définir des conditions suffisantes sous lesquelles deux états successifs d'un même système peuvent être reliés par une relation de continuité fonctionnelle, compte tenu de l'historique, de la mémoire et des transformations autorisées.

À ce stade, M-P1 n'est pas un théorème : la relation de continuité, les hypothèses et les conditions suffisantes restent à définir. Aucun résultat sur la persistance d'une conscience entre des univers ou des branches n'est établi par cet énoncé.

## 9. Programme de vérification mathématique

Pour chaque définition ou proposition :

1. vérifier que les objets sont correctement typés ;
2. rechercher les ambiguïtés et les hypothèses implicites ;
3. tester les cas limites et les contre-exemples ;
4. vérifier la cohérence logique des axiomes ;
5. établir les preuves formelles ;
6. comparer les formulations équivalentes ;
7. documenter les résultats négatifs et les limites.

## 10. Questions mathématiques prioritaires

- Construire une définition complète de la structure \(\mathcal M\).
- Définir une relation d'équivalence ou de compatibilité entre trajectoires.
- Préciser les conditions de passé commun et de divergence.
- Déterminer si la dynamique est fonctionnelle, relationnelle ou probabiliste.
- Construire une mesure pertinente de l'information partagée entre trajectoires.
- Définir rigoureusement les observateurs et leurs états internes.
- Formuler M-P1 sous forme d'un énoncé vérifiable et rechercher sa démonstration ou un contre-exemple.
