# Sprint 01 — Mise en place du prototype Gaming

**Mission :** créer la première scène jouable d'**Inflouz**, en **3D stylisée**, entièrement avec des ressources gratuites. La vertical slice doit permettre de s'approcher d'un PC dans une petite chambre, de choisir un format Gaming (**Découverte** ou **Let's Play**), tourner, monter, publier et observer des statistiques cohérentes. **Aucun asset payant requis.**

**Date du brief :** 2026-12-06. **Statut :** À faire (aucune scène ni asset n'est déclaré installé). **Coût d'achat des assets : $0 / 0 €**. Le jeu, lui, affiche **uniquement des montants en dollars américains (USD, $)**.

## 0. Périmètre et décisions

### Inclus
- Projet Unity 6.3 LTS, template **Universal 3D / URP**, C#.
- Une scène `SCN_GamingPrototype.unity` avec sol, 4 murs simples ou 3 murs pour voir l'intérieur, caméra, éclairage, poste Gaming et avatar.
- Un ordinateur interactif qui ouvre une interface de création vidéo.
- 2 formats : Gaming **Découverte** et **Let's Play** ; 3 décisions de tournage, 3 de montage.
- Simulateur de diffusion sur 30 jours avec impressions, CTR, vues, rétention, gain/perte d'abonnés et revenus **USD**. Possibilité réelle de stagnation et décroissance.
- Tests unitaires déterministes, sauvegarde facultative au Sprint 01.

### Hors périmètre
Monde ouvert, magasins, romance, véritables mini-jeux enregistrés en vidéo, vidéo réelle encodée, Blender obligatoire, vrais YouTube/API, packs Mnostva/BoZo/Lukami payants, production de contenu Cuisine/Mode/Vlog et immobilier complet.

**Décision essentielle :** le « tournage » et le « montage » du sprint sont des **interfaces interactives et des séquences simulées**, pas un enregistreur vidéo ni un logiciel de montage réel. L'écran d'ordinateur peut montrer une interface sans reproduire une vidéo rendue.

**Catalogue de référence et procédure d'import : [Bibliothèques d'assets gratuites](../Docs/PROTOTYPING_ASSET_LIBRARIES.md).** Cette page ajoute les bibliothèques Kenney / Quaternius, packs recommandés P0, ajouts P1 et ordinateurs P2 optionnels ; la liste ci-dessous définit le strict nécessaire.

> **Téléchargement réellement gratuit (0 €) :** sur **Kenney**, cliquer `Download`, puis **Continue without donating...** (don facultatif ; ne pas choisir `Get All-in-1 bundle`). Sur **Quaternius**, choisir **Just give me the Download** / `Download` de la version gratuite ; les offres `Source`, `Member Rewards` et Patreon sont payantes ou optionnelles. Pour le Sprint 01, **aucun pack Unity Asset Store n'est nécessaire** : le PC est assemblé à partir de primitives Unity gratuites. Si le téléchargement gratuit n'est pas proposé, ne rien payer et utiliser des primitives de remplacement. Vérifier la licence fournie dans l'archive.

## 1. Téléchargements gratuits et vérifiés

Télécharger les packs **sur leur page officielle**, conserver la licence avec le fichier téléchargé et n'importer que les ressources utiles. Les modèles Quaternius sont gratuits pour les projets commerciaux, mais il faut lire la licence actuelle (QAL / conditions du pack) : ne pas redistribuer les modèles bruts comme un pack. Les éléments Kenney ci-dessous sont **CC0**.

| Priorité | Asset exact | URL officielle | Prix | Usage précis dans la scène |
|---|---|---|---:|---|
| Obligatoire | **Kenney — Furniture Kit** | https://kenney.nl/assets/furniture-kit | Gratuit, CC0 | Bureau, chaise et décor de chambre **si les modèles correspondants sont présents** ; vérifier le contenu après extraction. |
| Obligatoire | **Quaternius — Universal Base Characters** | https://quaternius.com/packs/universalbasecharacters.html | Gratuit, licence du site | Un avatar humanoïde de test (6 modèles dont proportions Regular). |
| Obligatoire | **Quaternius — Universal Animation Library** | https://quaternius.com/packs/universalanimationlibrary.html | Gratuit, licence du site | 120+ animations compatibles avec retargeting humanoid : idle, marche et éventuellement assise ; vérifier clips effectivement présents. |
| Obligatoire | **Kenney — UI Pack** | https://kenney.nl/assets/ui-pack | Gratuit, CC0 | Panneaux et boutons du mockup de tournage, montage et analytics ; UI Toolkit peut utiliser directement ses propres styles aussi. |
| Optionnel utile | **Kenney — Input Prompts** | https://kenney.nl/assets/input-prompts | Gratuit, CC0 | Icônes « E »/clavier/souris sur le poste interactif. |
| Optionnel utile | **Kenney — Interface Sounds** | https://kenney.nl/assets/interface-sounds | Gratuit, CC0 | Clics de menus et retours de validation. |
| Optionnel utile | **Kenney — Prototype Kit** | https://kenney.nl/assets/prototype-kit | Gratuit, CC0 | Substituts pour éléments de blocage/volumes si nécessaire. |

### Poste informatique : solution obligatoire sans achat
**Ne pas supposer que le Furniture Kit contient une tour PC, un clavier, un écran ou une souris précis.** Pour éviter tout blocage, construire des placeholders à l'aide de primitives Unity (`Cube`, `Cylinder`, `Plane`) et de matériaux URP unis : écran, clavier, souris, tour PC, bureau et chaise si manquants. Cette solution vaut **$0** et peut ensuite être remplacée par des packs payants sans modifier les interfaces de gameplay.

### Installation Unity
- [ ] Installer [Unity Hub](https://unity.com/download).
- [ ] Installer **Unity 6.3 LTS** via Hub (version exacte de patch inscrite dans `ProjectSettings/ProjectVersion.txt` après création).
- [ ] Créer **Universal 3D** (URP), projet nommé `Inflouz` ; cible PC/Mac/Linux.
- [ ] Vérifier Render Pipeline Asset dans Graphics/Quality.
- [ ] Ajouter l'**Input System** par Package Manager si retenu ; définir **Active Input Handling** correctement.
- [ ] Ajouter **Cinemachine** uniquement si besoin, ne pas installer toute la pile de packages facultatifs.
- [ ] Configurer **Visible Meta Files** et **Force Text** dans Editor settings ; sauvegarder la scène.
- [ ] Créer `.asmdef` pour `Core`, `ContentCreation`, `Audience`, `Economy`, `Tests` lorsque les premiers scripts sont ajoutés.

### Vérification légale
- Kenney : https://kenney.nl/support (assets CC0, utilisation commerciale permise).
- Quaternius : https://quaternius.com/license.html ; https://quaternius.com/faq.html (vérifier licence de chaque téléchargement et restrictions de redistribution).
- **Ne pas** copier de fichiers tiers sans vérifier les droits dans un GitHub public. Par défaut, les importer localement sous `Assets/ThirdParty/`, documenter la procédure, mais **ne pas les committer**. Conserver métadonnées/licences locales.

## 2. Initialisation du projet et architecture

Structure de travail dans Unity :

```text
Assets/
  _Inflouz/
    Bootstrap/
      GameBootstrap.cs
    Core/
      Time/
      Random/
      Persistence/
    Features/
      ContentCreation/
        Domain/
        Application/
        Infrastructure/
        Presentation/
      Audience/
        Domain/
        Application/
      Economy/
        Domain/
      Character/
    Presentation/
      Interactions/
      UI/
      Camera/
    Content/
      Scenes/SCN_GamingPrototype.unity
      Prefabs/
      Materials/
    Tests/
      EditMode/
      PlayMode/
  ThirdParty/                  # imports locaux (vérifier licence)
```

**Architecture :** classes C# de domaine sans `UnityEngine`, use cases pour actions, ScriptableObjects pour **définitions immuables** (formats de vidéo/jeux), MonoBehaviours uniquement pour interactions, animations et affichage, repositories pour sauvegarde. Services raccordés dans un `GameBootstrap` explicite. **Pas** de `GameManager` monolithique, pas d'abus de Singletons, pas de calculs d'audience dans `Update()`.

## 3. Scène `SCN_GamingPrototype`

### Hiérarchie de référence

```text
SCN_GamingPrototype
├── _Systems
│   ├── GameBootstrap
│   ├── SimulationClock
│   └── UI_Root
├── _Environment
│   ├── Floor
│   ├── Walls
│   ├── Desk
│   ├── Chair
│   ├── GamingComputer
│   │   ├── Monitor
│   │   ├── Keyboard
│   │   ├── Mouse
│   │   └── Tower
│   └── DecorativeProps
├── _Characters
│   └── PlayerCharacter
├── _Lights
│   ├── DirectionalLight
│   └── RoomLight
└── _Camera
    └── MainCamera
```

### Critères visuels et contrôles
- Chambre simple et lisible, proportions cohérentes avec l'avatar, surfaces non traversables.
- Caméra **troisième personne fixe à angle 3/4**, orbitage facultatif. Déplacement **WASD / ZQSD** (axes remappables), interaction par **E** lorsque le personnage se trouve près du bureau ; fallback : clic sur poste.
- Interagir avec PC ouvre « Studio de création ». Quitter l'UI revient à la scène sans rechargement ; le mouvement du joueur est désactivé pendant le menu.
- Avatar visible (animations idle/marche), chaise et matériel en place. Ne pas bloquer le sprint si le retargeting d'animation assise est complexe.

## 4. Prototype de gameplay Gaming — première boucle

### Données de démonstration
Créer 3 jeux fictifs, par exemple `Pixel Quest` (RPG narratif), `Turbo Circuit` (course), `Galaxy Arena` (multijoueur), avec `priceUSD`, `hype`, `genre`, `narrativeFit`, `competition`, `releaseDay`. Départ de partie **$600** (valeur provisoire de test), 0 abonnés, PC basique, un jeu déjà possédé pour ne pas empêcher le premier essai. Aucun prix ne doit être traité comme une valeur réelle du marché.

### Étape A — Idée
- Choisir jeu possédé (les autres coûtent des $), sujet et format **Découverte** ou **Let's Play**.
- Afficher audience visée, hype et contraintes de contenu sans exposer la note secrète.

### Étape B — Record (3 choix)
- Choisir angle (spontané / expert / narratif).
- Choisir niveau de préparation (improvisation / notes / script).
- Choisir prise et configuration (micro/visuel/qualité/temps ; matériel initial limité).
- Produire un `RecordingResult` et un ensemble simple de rushes avec qualité, énergie, pertinence et durée. Temps et fatigue augmentent si on multiplie les prises.

### Étape C — Montage (3 choix)
- Hook : présentation, moment fort ou teaser fidèle.
- Rythme : lent, moyen ou rapide.
- Structure : chronologique, temps forts ou narration ; option de coupes avec compromis.
- Résultat `EditingResult` + estimation en **fourchette** sur le public cible.

### Étape D — Publier
- Choisir titre et miniature parmi 2–3 variantes (fidèle, faible, trompeuse). Une promesse trompeuse **peut** augmenter les clics mais réduire la satisfaction.
- Coût/durée de production enregistrés ; vidéo passe à l'état **Published**.

### Étape E — Analytics
- Bouton « Simuler 1 jour » et « Simuler 30 jours » ; afficher **impressions, CTR, vues, durée moyenne, rétention, fans gagnés, fans perdus, solde net et revenus en $**.
- Hype et concurrence évoluent avec le temps ; la même vidéo doit produire des courbes différentes selon cible et format.
- Le joueur peut réessayer un contenu en changeant ses décisions pour apprendre.

## 5. Règles de simulation et tests

**En C# pur** : `VideoProject`, `VideoFormatDefinition`, `RecordingResult`, `EditingResult`, `ProductionQualityCalculator`, `AudienceCohort`, `AudienceSimulator`, `MoneyUsd`, `EconomyLedger`.

Démarrer avec des **cohortes agrégées** (Gaming curieux, Gaming fidèle, RPG narratif) plutôt que des GameObjects par spectateur.

### Tests EditMode obligatoires
- [ ] Une vidéo ne peut pas être publiée avant montage.
- [ ] Un achat jeu ne peut pas rendre le solde négatif, le débit est en **cents USD entiers**.
- [ ] Deux simulations avec la même seed et les mêmes choix retournent les mêmes résultats.
- [ ] L'audience est plafonnée ; abonnés gagnés **et** perdus peuvent exister.
- [ ] Des vidéos médiocres répétées **peuvent** stagner ou reculer : aucune croissance automatique par publication.
- [ ] Une belle miniature trompeuse donne parfois plus de CTR, **moins de satisfaction/confiance**.
- [ ] La meilleure carte graphique ne rend pas une vidéo sans intérêt performante.
- [ ] Les deux formats Gaming ont des priorités distinctes : Découverte = hype/timing ; Let's Play = continuité/fidélisation.
- [ ] Revenus publicitaires `monetizedViews / 1000 × RPM_USD`, nuls si non monétisé ; dépenses enregistrées séparément.

### Tests PlayMode / manuels
- [ ] Scène chargée sans erreurs Console.
- [ ] Avatar se déplace, caméra suit, collisions avec murs.
- [ ] Interact `E` ouvre et ferme l'écran PC sans déplacement parasite.
- [ ] Scénario complet : idée → record → montage → publication → simulation 30 jours.
- [ ] Dashboard affiche aussi des pertes et des valeurs USD correctes (ex. `$0.00`).

## 6. Ordre opérationnel (tickets)

| ID | Mission | Livrable |
|---|---|---|
| S01-01 | Installer Unity 6.3 LTS URP, créer projet et régler Git/Meta | Projet ouvert sans erreurs |
| S01-02 | Télécharger exactement les **4 packs gratuits obligatoires** ci-dessus | Packs locaux + licences conservées |
| S01-03 | Télécharger facultativement Input Prompts / Interface Sounds / Prototype Kit | Imports uniquement si utiles |
| S01-04 | Créer arborescence et premiers `.asmdef`, composants de bootstrap | Assemblies compilables |
| S01-05 | Construire scène chambre + poste informatique en primitives si besoin | `SCN_GamingPrototype` |
| S01-06 | Importer avatar Quaternius, configurer rig Humanoid, idle/marche | Avatar visible et mobile |
| S01-07 | Créer caméra et interaction avec ordinateur | Ouverture/fermeture menu |
| S01-08 | Modéliser VideoProject / formats et UI idée/record/montage | Pipeline de vidéo local |
| S01-09 | Simuler diffusion par cohorte, seed, stagnation, revenus $ | Simulation sur 30 jours |
| S01-10 | Analytics, tests, démonstration et README lancement | Vertical slice reproductible |

## 7. Definition of Done / résultat attendu

Une personne qui clone `Inflouz`, installe la version Unity notée et télécharge les 4 packs obligatoires suit le README, lance `SCN_GamingPrototype`, se déplace jusqu'au PC et produit **une vidéo Gaming de A à Z**. Elle voit les statistiques après 30 jours, y compris si le résultat est mauvais, **sans qu'aucune donnée soit artificiellement toujours positive**.

La simulation doit rester testable en dehors de la scène, et les ressources payantes ne doivent pas être nécessaires. Aucun script ou scène n'est encore créé par le présent ordre de mission : **c'est le plan d'exécution**.

## Sources officielles utiles

- Unity LTS : https://unity.com/releases/unity-6/support
- Guide Unity 6.3 : https://docs.unity.com/en-us/engine/6000.3/manual
- Quaternius Universal Base Characters : https://quaternius.com/packs/universalbasecharacters.html
- Quaternius Universal Animation Library : https://quaternius.com/packs/universalanimationlibrary.html
- Licence Quaternius : https://quaternius.com/license.html
- Kenney Furniture : https://kenney.nl/assets/furniture-kit
- Kenney UI : https://kenney.nl/assets/ui-pack
- Kenney Input Prompts : https://kenney.nl/assets/input-prompts
- Kenney Interface Sounds : https://kenney.nl/assets/interface-sounds
- Kenney Prototype Kit : https://kenney.nl/assets/prototype-kit
- Kenney support/licences : https://kenney.nl/support
