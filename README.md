# Inflouz

> Simulation de vie 3D cartoon et gestion/incrémental autour d'une carrière de créateur de contenu.

**Phase :** préproduction — documentation v0.2.0. **Économie du jeu : dollars américains (USD, $).** Stack envisagée : **Unity LTS + C# + URP**. Documentation de conception uniquement : aucun système Unity n'est encore implémenté.

## Vision

Commencer dans un petit appartement, produire des vidéos en préparant le sujet, le tournage et le montage, développer des communautés aux goûts différents, acheter du matériel, interagir avec des PNJ et construire progressivement une entreprise médiatique. **Les audiences ne croissent pas automatiquement** : stagnation et décroissance sont possibles, même avec une cadence régulière.

## Boucle principale

```mermaid
flowchart TD
A[Choisir un format et un sujet] --> B[Préparer lieu, budget et matériel]
B --> C[Tournage avec choix par séquence]
C --> D[Montage : structure, rythme, son]
D --> E[Titre, miniature, publication]
E --> F[Diffusion sur plusieurs jours]
F --> G[Analytics : CTR, rétention, vues, revenus, fans]
G --> H{Objectifs et trésorerie}
H -->|Investir et vivre| A
H -->|Stagner ou perdre| I[Identifier les causes, expérimenter]
I --> A
```

## Architecture de développement

**Unity 6.3 LTS · C# · URP · Modular Monolith + Clean Architecture simplifiée.** Dossiers par fonctionnalité (`ContentCreation`, `Audience`, `Economy`, `Character`, etc.) avec domaine C# pur sans `UnityEngine`, use cases pour les actions du joueur, ScriptableObjects pour les définitions de gameplay, MonoBehaviours pour scène/animations/interactions et UI Toolkit pour les interfaces. L'économie est stockée en **cents USD entiers** ; le temps simulé et la génération aléatoire seedée sont indépendants du framerate.

Privilégier **la composition plutôt que l'héritage profond**, les dépendances explicites au bootstrap, et des événements métier pour notifier des opérations déjà validées. Éviter les `GameManager` monolithiques, Singletons omniprésents et règles de simulation dans `Update()`. Tests EditMode de logique, PlayMode pour la scène.

📖 [Spécification complète de l'architecture Unity](Docs/UNITY_ARCHITECTURE.md)

## Bibliothèques d'assets gratuites pour prototyper

- [Guide de téléchargement des bibliothèques et packs gratuits](Docs/PROTOTYPING_ASSET_LIBRARIES.md) : Kenney, Quaternius, packlist P0/P1/P2, liens officiels, licences et protocole d'import dans Unity. **Aucun achat nécessaire pour le Sprint Gaming.**

## Ordres de mission

Le développement est organisé par sprints exécutables. **Sprint 01 : assets gratuits, première chambre et boucle jouable Gaming**, sans achat de pack payant.

- [Index des ordres de mission](Ordres_de_mission/README.md)
- [Sprint 01 — ressources gratuites précises et première scène Gaming](Ordres_de_mission/SPRINT_01_GAMING_PROTOTYPE.md)

Les missions publiées sont **à réaliser** : aucune ressource téléchargée, scène Unity créée ou test exécuté n'est supposé accompli.

## Documentation

| Sujet | Fichier |
|---|---|
| Vision et vie quotidienne | [Game design](Docs/GAME_DESIGN.md) |
| Pipeline de création | [Content creation](Docs/CONTENT_CREATION.md) |
| **Paramètres de tournage et montage** | [Recording & editing](Docs/RECORDING_EDITING.md) |
| **Croissance, stagnation, perte d'audience** | [Audience system](Docs/AUDIENCE_SYSTEM.md) |
| **Économie en dollars $** | [Economy](Docs/ECONOMY.md) |
| Réputation, confiance | [Reputation](Docs/REPUTATION_SYSTEM.md) |
| Événements dynamiques | [Dynamic events](Docs/DYNAMIC_EVENTS.md) |
| Progression et automatisation | [Incremental system](Docs/INCREMENTAL_SYSTEM.md) |
| Ressources, prix et licences | [Assets](Docs/ASSETS.md) |
| Architecture Unity | [Architecture de développement](Docs/UNITY_ARCHITECTURE.md) et [Technical design](Docs/TECHNICAL_DESIGN.md) |
| Premier prototype | [Roadmap](Docs/ROADMAP.md) |
| Historique | [Changelog](Docs/CHANGELOG.md) |

## Spécialisations

- [Gaming](Docs/SPECIALIZATIONS/GAMING.md) : découverte, Let's Play, narratif, rétro, exclusivités.
- [Mode](Docs/SPECIALIZATIONS/FASHION.md) : OOTD, haul, lookbook, GRWM, relooking.
- [Cuisine](Docs/SPECIALIZATIONS/COOKING.md) : recettes, dégustations, cuisine originale, critiques.
- [Vlog](Docs/SPECIALIZATIONS/VLOG.md) : ville, voyages, galères, débats, discussions.
- [Collectionneur](Docs/SPECIALIZATIONS/COLLECTOR.md) : sous-classe transversale.
- [Critique](Docs/SPECIALIZATIONS/CRITIC.md) : sous-classe transversale, enquêtes.
- [Événements](Docs/SPECIALIZATIONS/EVENTS.md) : conventions, concours, soirées, tournois.

## Décisions et incertitudes

**Validé :** jeu simulation de vie + création de contenu + gestion/incrémental ; monnaies du jeu en **USD** ; spécialisations ci-dessus ; progression non garantie. **Proposé :** Unity LTS/C#/URP, scoring par format et simulation de cohortes. **À prototyper :** coefficients des formules, paramètres du montage et du tournage, seuils économiques, difficulté. **À vérifier :** prix, licences et compatibilité des assets candidats.

Le budget réel des packs (objectif de **100 EUR**) est distinct de l'argent du jeu. Aucun asset tiers non redistribuable ne doit être committé dans le dépôt public.

**Prochaine étape :** prototype d'une vidéo Gaming Découverte/Let's Play, 3 décisions de tournage + 3 de montage, diffusion sur 30 jours et analytics montrant aussi les pertes d'abonnés.
