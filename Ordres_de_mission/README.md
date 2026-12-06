# Ordres de mission — Inflouz

Ce dossier décrit les **sprints exécutables** du projet. Il complète la documentation de conception de `Docs/`, sans la remplacer.

## Règles des missions

- Un sprint possède un **objectif jouable**, des tâches ordonnées, des liens vers ses dépendances et une définition de terminé (DoD).
- Les achats d'assets sont **interdits dans le Sprint 01** : coût réel ciblé **0 €**.
- La monnaie **dans le jeu** est le dollar américain (**USD, $**), même si les coûts réels de développement sont comptés séparément.
- Ne pas créer de systèmes d'audience ou d'économie dépendant directement d'un `MonoBehaviour` de la scène.
- L'import de ressources externes doit être tracé avec sa source et sa licence ; ne pas redistribuer sans droit.
- Les tâches non faites restent décochées. Ce dossier est un ordre de mission, **pas** un compte-rendu d'exécution.

## Sprints

1. **[SPRINT_01 — Fondations + scène prototype Gaming](SPRINT_01_GAMING_PROTOTYPE.md)** : Unity 6.3 LTS URP, ressources gratuites précisément listées, avatar et chambre, ordinateur interactif, workflow Gaming Découverte/Let's Play, montage et premier tableau d'analytics.

## Critères communs de validation

- Le projet ouvre dans la version Unity définie et compile sans erreurs.
- La scène de test est jouable depuis **Play** avec une indication claire des commandes.
- Une personne qui clone le dépôt peut reproduire l'installation avec les consignes documentées.
- Les règles de gameplay se testent indépendamment de la scène 3D.
- La documentation et les scripts sont versionnés ; les licences tiers sont respectées.

## Rythme de travail conseillé

Branche `feature/sprint-01-gaming`, commits petits et explicites, tests à chaque fonctionnalité, puis pull request de validation et merge dans `main`.

Voir aussi : [Architecture](../Docs/TECHNICAL_DESIGN.md), [Tournage/montage](../Docs/RECORDING_EDITING.md), [Audience](../Docs/AUDIENCE_SYSTEM.md), [Économie USD](../Docs/ECONOMY.md).
