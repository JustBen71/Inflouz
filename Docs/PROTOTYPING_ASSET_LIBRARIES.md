# Bibliothèques d'assets gratuites — Prototypage Inflouz

**Version :** 2026-12-06. **Objectif :** disposer d'une sélection précise, gratuite, légère et adaptée à la **vertical slice Gaming**. Cette liste recense des **sources** à télécharger manuellement, pas des fichiers importés ou possédés. Budget de ressources du sprint **0 € / $0**. La monnaie **dans le jeu** reste **USD ($)**.

> **Téléchargement réellement gratuit (0 €) :** sur **Kenney**, cliquer `Download`, puis **Continue without donating...** (don facultatif ; ne pas choisir `Get All-in-1 bundle`). Sur **Quaternius**, choisir **Just give me the Download** / `Download` de la version gratuite ; les offres `Source`, `Member Rewards` et Patreon sont payantes ou optionnelles. Pour le Sprint 01, **aucun pack Unity Asset Store n'est nécessaire** : le PC est assemblé à partir de primitives Unity gratuites. Si le téléchargement gratuit n'est pas proposé, ne rien payer et utiliser des primitives de remplacement. Vérifier la licence fournie dans l'archive.

## Bibliothèques de référence

| Bibliothèque | Catalogue officiel | Usage pour Inflouz | Licence / précaution |
|---|---|---|---|
| **Kenney** | https://kenney.nl/assets | Furniture, UI, boutons, icônes, sons, kits de blocage. **Notre base visuelle de prototype.** | Packs listés CC0 ; vérifier chaque fiche |
| **Quaternius** | https://quaternius.com/ | Avatar humanoïde, animations, plus tard ville et décors. | Vérifier mention sur la page du pack **et** licence associée à la version téléchargée ; la licence générale QAL 2026 permet les jeux commerciaux mais pas la redistribution des assets seuls : https://quaternius.com/license.html |
| **Unity Asset Store — gratuit** | https://assetstore.unity.com/ | Packs PC stylisés, objets tests / placeholders. | Unity Asset Store Standard EULA : intégration au jeu permise sous conditions, **pas** redistribution des fichiers sources : https://unity.com/legal/as-terms |
| **Adobe Mixamo (facultatif)** | https://www.mixamo.com/ | Complément d'animations Humanoid si un geste manque. | Vérifier termes Adobe ; aucune connexion au service requise si Quaternius suffit |

**Pas besoin de télécharger des bibliothèques complètes** : chaque pack est une dépendance séparée. Ne pas importer tous les objets dans la scène.

## Packlist de départ — Sprint 01

### Priorité P0 : téléchargement recommandé

| ID | Pack officiel | URL directe | Pourquoi | Type |
|---|---|---|---|---|
| P0-1 | **Kenney — Furniture Kit** (140 fichiers, CC0) | https://kenney.nl/assets/furniture-kit | Lit, chaise, table, éléments d'appartement. Vérifier les objets réellement fournis avant de choisir. | 3D |
| P0-2 | **Quaternius — Universal Base Characters** (6 personnages de base, coiffures, rig humanoïde ; fiche CC0) | https://quaternius.com/packs/universalbasecharacters.html | Premier avatar, avatar remplaçable plus tard par BoZo. **Version gratuite** suffisante pour tests ; éléments avancés Source potentiellement non inclus. | 3D |
| P0-3 | **Quaternius — Universal Animation Library** (120+ animations annoncées pour le kit ; fiche CC0) | https://quaternius.com/packs/universalanimationlibrary.html | Idle, locomotion et autres clips de test. Vérifier clips inclus dans la version gratuite. | Animation |
| P0-4 | **Kenney — UI Pack** (430 éléments, CC0) | https://kenney.nl/assets/ui-pack | Écrans d'idée, record, montage et analytics ; UI Toolkit reste la couche technique. | 2D |

### Priorité P1 : ajout très utile, non bloquant

| ID | Pack | URL | Usage |
|---|---|---|---|
| P1-1 | **Kenney — Input Prompts** (CC0) | https://kenney.nl/assets/input-prompts | « E — Interagir », touches et tutoriel |
| P1-2 | **Kenney — Interface Sounds** (100 sons, CC0) | https://kenney.nl/assets/interface-sounds | Clic, validation, erreur, publication |
| P1-3 | **Kenney — Game Icons** (105 icônes, CC0) | https://kenney.nl/assets/game-icons | Gaming, compétences, actions, inventaire |
| P1-4 | **Kenney — Prototype Kit** (145 fichiers, CC0) | https://kenney.nl/assets/prototype-kit | Volumes et prototypes supplémentaires |

### Priorité P2 : alternatives spécifiques au matériel informatique

Ces exemples sont **non nécessaires** et leur gratuité ou disponibilité peut changer. **Ne pas les télécharger pour le Sprint 01**. Si exploration ultérieure, choisir un seul pack maximum pour éviter des incohérences artistiques. Ils ne sont pas nécessaires : le PC peut être créé en primitives Unity.

| Pack | Lien | Contenu / limite |
|---|---|---|
| **[FREE] Low Poly Sci-Fi Computers Demo — 4 Retro Sample Props** | https://assetstore.unity.com/packages/3d/environments/sci-fi/free-low-poly-sci-fi-computers-demo-4-retro-sample-props-322860 | 4 ordinateurs/terminaux stylisés, compatibles URP ; visuel rétro-futuriste plutôt que PC moderne. |
| **Free Low Poly Retro Computer — 3 Screen Variants** | https://assetstore.unity.com/packages/3d/props/electronics/free-low-poly-retro-computer-3-screen-variants-436198 | Un PC cathodique + clavier, 3 variantes d'écran, **une seule mesh**, pas d'animation ni pièces séparées. Pour le décor seulement, **pas** pour système de construction de PC. |

### P3 : bibliothèque de décors pour un sprint futur (ne pas importer maintenant)

- **Kenney — City Kit (Suburban)** : https://kenney.nl/assets/city-kit-suburban ; ville/extérieur.
- **Kenney — Building Kit** : https://kenney.nl/assets/building-kit ; modules de bâtiment.
- **Quaternius — catalogue complet** : https://quaternius.com/assets.html ; chercher une future ville et des boutiques, une fois que la boucle Gaming est validée.

## Règles d'installation

1. Créer le projet **Unity 6.3 LTS — Universal 3D (URP)**. Tester la compilation avant les imports.
2. Télécharger **P0-1 à P0-4** depuis les pages officielles et lire les licences incluses.
3. Mettre les ZIP d'origine et les fichiers de licence dans un dossier **local hors du dépôt public** ; noter source, URL, date, version et mention de licence dans `ASSET_IMPORT_LOG.local.md`.
4. Importer d'abord **Furniture Kit**, tester les matériaux ; puis **Universal Base Characters** en FBX avec rig Humanoid ; ensuite animations (retarget) ; enfin interface.
5. Pour `Kenney` CC0, les fichiers peuvent être versionnés lorsque la fiche et les droits sont vérifiés ; **par politique de projet**, garder par défaut tous les assets tiers hors Git tant que ce choix n'est pas confirmé.
6. Pour Quaternius, ne pas redistribuer les modèles/animations seuls dans le dépôt public si les termes QAL s'appliquent. Installer localement dans `Assets/ThirdParty/Quaternius/` (exclu du suivi Git par le développeur si nécessaire).
7. Ajouter au besoin l'ordinateur rétro P2 via **Window → Package Manager → My Assets** (après ajout au compte Unity). Ne pas forcer HDRP ; convertir les matériaux si nécessaire.
8. Prototyper le PC moderne en **primitives Unity** si les alternatives ne correspondent pas au style. Les scripts d'interaction doivent être attachés à un prefab `PC_Interactable` indépendant des meshes.
9. Ajouter les sons/icônes P1 lorsque la boucle est jouable.

## Checklist de sélection avant intégration

- [ ] Licence commerciale compatible et conditions de redistribution vérifiées.
- [ ] Format FBX/GLB/OBJ ou import Unity utilisable.
- [ ] Pipeline URP : matériaux corrects.
- [ ] Échelle et orientation cohérentes avec un personnage humain.
- [ ] Animations retargetées sur le rig humanoïde (en particulier déplacements).
- [ ] Modèle découpé en sous-objets si besoin d'animation/interactions. **Un seul mesh = modification Blender potentiellement nécessaire**.
- [ ] Nombre de matériaux, textures, draw calls et polygones raisonnable.
- [ ] Couleurs et shading harmonisés (Kenney + Quaternius + futurs Mnostva/BoZo).

## Ce que l'on construit même sans asset 3D spécifique

| Objet du prototype | Source de départ | Remplacement ultérieur |
|---|---|---|
| Chambre / lit / décor | Kenney Furniture + Cubes Unity | Mnostva Retro Apartments |
| Avatar animé | Quaternius Universal Base Characters / Animations | BoZo Modular Characters |
| Bureau + chaise | Furniture Kit ou primitives Unity | Mnostva |
| Tour, écran, clavier, souris | Cubes/Cylinders Unity ; P2 optionnel | Pack Gaming Room / modèles custom |
| Panneaux tournage, montage, analytics | UI Toolkit + Kenney UI Pack | Design UI maison |
| Feedback de boutons | Kenney Interface Sounds | Audio direction finale |
| Interaction E | Input System + Kenney Input Prompts | Même gameplay final |

## Mise à jour du sprint

- [Sprint 01 — prototype Gaming](../Ordres_de_mission/SPRINT_01_GAMING_PROTOTYPE.md) : utiliser cette packlist comme source de référence, **P0 obligatoires**, P1/P2 facultatifs.
- [Architecture Unity](UNITY_ARCHITECTURE.md).
- [Budget et candidats payants futurs](ASSETS.md).

**État :** références vérifiées sur les pages éditeurs ; **aucun téléchargement, import Unity ni test de compatibilité inter-packs réalisé** à cette étape.
