# Architecture de développement Unity — Inflouz

**Décision de conception proposée pour le MVP Gaming (2026-12-06).** Unity 6.3 LTS + C# + URP, architecture **modular monolith** organisée par fonctionnalité et Clean Architecture **simplifiée**, sans sur-ingénierie.

## Les quatre responsabilités

1. **Domain (C# pur)** : entités, invariants, value objects et calculs — aucune référence `UnityEngine`.
2. **Application** : use cases et orchestration : acheter un jeu, enregistrer, terminer montage, publier, avancer un jour. Injecter les dépendances nécessaires, opérations explicites.
3. **Infrastructure** : ScriptableObjects de **configuration**, adaptateurs d'horloge/RNG, repositories, JSON de sauvegarde et contenu Unity, convertis vers des modèles du domaine.
4. **Presentation** : GameObjects, MonoBehaviours, input, caméra, animation et UI Toolkit. Transforme les actions utilisateur en appels des use cases ; affiche les résultats sans refaire les calculs.

**Sens des dépendances :** présentation → application → domaine ; infrastructure implémente les interfaces attendues par les couches internes. Le domaine n'importe jamais le namespace `UnityEngine`.

## Dossiers (scalable, pas à tout créer à vide)

```text
Assets/_Inflouz/
  Bootstrap/         # GameBootstrap, assemblage des services
  Core/              # temps, RNG, événements, persistence, types communs
  Features/
    ContentCreation/
      Domain/ Application/ Infrastructure/ Presentation/
    Audience/
      Domain/ Application/ Infrastructure/
    Economy/
      Domain/ Application/ Infrastructure/
    Character/
    Equipment/
    Social/
    Housing/
    WorldEvents/
    Business/
  Presentation/
    UI/ World/ Animation/ Camera/
  Content/
    Scenes/ Prefabs/ Definitions/ Materials/
  Tests/
    EditMode/ PlayMode/
Assets/ThirdParty/   # ressources téléchargées en local avec droit d'usage vérifié
```

## Méthodes de conception de classes

| Rôle | Exemple | Responsabilité |
|---|---|---|
| Entity | `VideoProject` | Identité, statut Draft/Recorded/Edited/Published, transitions valides |
| Value Object | `MoneyUsd` | Montants en cents USD entiers, opérations contrôlées |
| Domain Service | `AudienceSimulator` | Simuler impressions, vues, rétention, abonnements nets |
| Use Case | `PublishVideoUseCase` | Valider règles et publier |
| ScriptableObject | `VideoFormatDefinitionSO` | Paramètres auteur non mutables en runtime |
| MonoBehaviour | `ComputerInteractable` | Interaction physique, transfert à l'application |
| Repository | `ISaveRepository` | Lecture/écriture des sauvegardes versionnées |
| Presenter/ViewModel | `VideoAnalyticsViewModel` | Préparer les données pour l'affichage |

**Composition plutôt qu'héritage profond.** Exemple : `GamingComputer` combine `Interactable`, `PowerConsumer`, `Upgradeable` et un contrôleur visuel ; pas une cascade de sous-classes d'objets.

**Services directs quand résultat nécessaire**, événements métier uniquement pour notifier des faits confirmés. Exemple : `BuyGameUseCase` débite le ledger puis ajoute le jeu, sans dépendre d'un EventBus pour assurer la transaction. Un `GamePurchased` peut ensuite notifier UI/tutoriel.

## Conventions

- Pas de logique d'économie ou d'audience dans `Update()` ni de `GameManager.Instance` global pour tout.
- Le tick du simulateur de journées est indépendant du framerate et **seedé** pour rendre les tests reproductibles.
- Les variables de jeu (formats, poids des critères, tendances et prix) vivent dans des définitions configurables, pas des nombres codés en dur dans les MonoBehaviours.
- Les classes C# de domaines sont testées en **EditMode** ; les interactions Unity en **PlayMode**.
- Définir des interfaces aux frontières utiles (`IClock`, `IRandomSource`, `ISaveRepository`) ; éviter d'en créer pour chaque classe.
- Des `.asmdef` pour les modules importants lorsque leur contenu existe ; dependencies orientées vers les domaines.
- Sauvegardes DTO JSON versionnées ; ne pas sauvegarder l'état runtime dans des ScriptableObjects d'assets.
- Des identifiants stables pour formats, jeux, vidéos et cohortes ; coûts sous `MoneyUsd` ou `long cents`.
- Éviter les couplages circulaires : Audience n'accède pas au `RecordingController` ; elle reçoit un résultat de production indépendant.
- Dépendances explicites au bootstrap, pas de `FindObjectOfType` partout.

## Première vertical slice

1. **Core** : jour simulé + RNG + monnaie USD.
2. **ContentCreation** : `VideoProject`, définition de formats Gaming, résultats de tournage et montage.
3. **Audience** : cohortes agrégées, 30 ticks journaliers, gains et pertes, tendance et fatigue.
4. **Economy** : coût d'achat de jeu, revenus publicitaires fictifs si admissibles.
5. **Presentation** : scène chambre + interaction au PC + UI de la boucle.
6. **Tests** : mauvaise qualité peut stagner ; bon contenu a un potentiel mais pas viralité garantie ; même seed = mêmes résultats.

### Priorité des tests
- Interdire la publication avant montage.
- Refuser un achat si les fonds sont insuffisants.
- Une série interrompue affecte **sa** cohorte fidèle, pas uniformément tous les abonnés.
- Améliorer le PC n'améliore pas directement l'originalité ou le public.
- Le titre trompeur peut avoir CTR↑ et satisfaction↓.
- Vérifier le plafonnement de l'audience et l'absence de double comptabilisation USD.

Le Sprint 01 est détaillé dans [l'ordre de mission](../Ordres_de_mission/SPRINT_01_GAMING_PROTOTYPE.md).

**Statut :** architecture et conventions définies. Pas encore d'implémentation Unity, tests ou scène effectivement réalisés.
