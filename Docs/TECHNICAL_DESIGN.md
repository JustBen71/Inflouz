# Architecture technique (proposition non implémentée)
## Stack
Unity LTS + URP + C# ; Blender pour modèles ; ScriptableObjects pour données de formats/objets ; sauvegardes JSON versionnées ; Input System, Cinemachine, AI Navigation, Animation Rigging et Addressables seulement si nécessaires ; Git/Git LFS pour fichiers autorisés.
## Modules Unity
```text
Assets/_Inflouz/
  Core/           # temps, RNG seedé, sauvegardes, événements métiers
  Simulation/     # besoins, compétences, journée, PNJ
  Content/        # briefs, rushes, montage, publication
  Audience/       # cohortes, diffusion, analytics
  Economy/        # ledger en cents USD, coûts et contrats
  Social/         # relations, réputation, romance
  World/          # appartement, ville, interactions
  UI/             # tableau de bord, montage, inventaire
  Art/ Audio/ Tests/
Assets/ThirdParty/  # assets tiers importés localement, jamais commit sans droit
```
## Entités
`VideoBrief`, `ContentFormatDefinition`, `ShootTake`, `EditingChoice`, `PublishedVideo`, `AudienceCohort`, `DailyAnalytics`, `EconomyLedger`, `CharacterState`, `DynamicEvent`.
Simulation **découplée du framerate**, RNG seedée, génération agrégée de spectateurs, fonctions testables hors MonoBehaviour. Monnaie stockée en cents USD `long`. Journal de transactions auditable, paramètres de balancing externalisés.
