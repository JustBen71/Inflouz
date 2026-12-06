# Croissance, stagnation et décroissance crédibles
**Modèle fictif à équilibrer, pas reproduction de l'algorithme d'une plateforme réelle.**
## Audiences par cohortes agrégées
Intérêts, langue/région, format préféré, durée préférée, statut nouveau/occasionnel/fidèle/inactif, confiance, satisfaction, fatigue. Les abonnés ne regardent pas toutes les vidéos ; les vues peuvent venir de non-abonnés.
## Simulation quotidienne par vidéo et cohorte
1. `PotentialImpressions = Base × Reach × Affinity × Trend × Novelty × Competition × TimeDecay`.
2. Impressions plafonnées par audience réellement atteignable (éviter la création infinie de spectateurs) et variant par **bruit aléatoire seedé**.
3. `CTR = clamp(sigmoid(packaging + affinity + trust − misleading), 0.005, 0.20)` (bornes uniquement pour prototype).
4. `Views = Binomial(Impressions, CTR)` ou approximation pour gros volumes.
5. `WatchTime = Views × Duration × Retention(format, quality, hook, pacing, cohort)`.
6. `SatisfiedViews = Views × Satisfaction(quality, promiseMatch, originality, fatigue)`.
7. Distribution du lendemain évolue selon signaux lissés, taille du marché et concurrence ; ne pas surestimer un échantillon de 10 vues.
8. `NetSubs = SatisfiedNonSubscribers × ConversionRate − ExistingSubs × ChurnRate − SeriesAbandonmentPenalty`.
9. `RevenueUSD = EligibleMonetizedViews / 1000 × RPM_USD + SponsorsUSD + SalesUSD − ExpensesUSD`.
Les coefficients sont **paramétrables**, revenus jamais automatiques pour chaque abonné.
## Stagnation
Quand gains ≈ pertes, impressions plafonnent et coûts continuent : plateau naturel. Baisse réelle si fatigue, inactivité, promesses trompeuses, répétitions, abandon de séries ou concurrence. Des vidéos excellentes peuvent progresser lentement dans une petite niche ; une vidéo virale ne fidélise pas nécessairement.
## Courbes par format
Découverte/exclusivité : pic puis chute ; Let's Play : épisodes et fidélité ; recettes/tutoriels/rétro : recherches et longue traîne ; vlog : dépendance aux événements et à la personnalité.
## Exemple inventé (pour illustrer)
Chaîne 1 200 abonnés ; vidéo A : 18 000 impressions × 5 % CTR = 900 vues, +12 / −3 abonnés ; B : 8 000 × 7 % = 560 vues mais déception, +2 / −8 ; C : 6 000 × 4 % = 240 vues et longue traîne, +5 / −2. **Solde = +6 abonnés**, pas croissance proportionnelle aux vues.
## Tableau de bord
Impressions, CTR, rétention globale/par chapitre, watch-time, satisfaction estimée, vues abonnés/non-abonnés, abonnements gagnés/perdus, crédibilité, recettes nettes **$**, comparaison 7 et 30 jours. Diagnostics présentés comme hypothèses si échantillon insuffisant.
## Tests Monte-Carlo
100+ seeds sur 12 mois ; créateur médiocre peut stagner ou reculer, bon créateur gagne parfois mais non linéairement, gros PC + mauvais script reste faible, viralité rare, marché fini, pénalité série ciblée sur spectateurs concernés.
