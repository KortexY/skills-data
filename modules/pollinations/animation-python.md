---
source: modules/notions/animation-python.md
mis-à-jour: 2026-12-29
révision: 2026-12-29 — la brique naît de la capture du 2026-12-10 (CR-1) ; les tarifs cités sont ceux relevés à l'enquête du 2026-12-28 (platforms/pollinations/investigation.md), ils se relisent en direct au catalogue au moment du devis
---

# Animation Python — couverture Pollinations et budget

Ce fichier suit l'organisation de la notion
`modules/notions/animation-python.md` : la couverture Pollinations du
besoin, puis le budget à trois niveaux.

## 1. La couverture Pollinations

L'animation vit chez l'utilisateur — Python s'exécute en local ; ce
que Pollinations couvre, c'est la naissance du script : du besoin au
code, la génération de texte suffit. Aucune image, aucun audio.

- **le script** : `generateText` (MCP) ou `/v1/chat/completions` aux
  modèles texte du jour — le script complet, l'ouverture demandée
  (console, turtle ou tkinter) servie selon la qualification ;
- **les réglages** : vitesse, boucle, taille de fenêtre — itérés en
  dialogue, le script se régénère au besoin ;
- **les tarifs au moment du devis** : `listModels` (MCP) rend le
  `pricing` en direct (C-3) ;
- **le suivi du budget** : `getBalance` / `getUsage` (MCP) ;
- **la livraison** : le script se rend au chat ; Computer-MCP pour les
  commandes littérales quand aucun outil natif ne sert —
  Pollinations-MCP et Computer-MCP dans toutes les applications (le
  standard, EF-3.5).

## 2. Le budget à trois niveaux

Le script est petit — quelques centaines de lignes au plus ; le coût
tient au nombre d'itérations, non au volume. Repère d'arithmétique sur
le relevé du 2026-12-28 : un script de 6 000 tokens de completion
coûte ≈ 0.002 pollen à `gpt-6-luna` (0.000000375 pollen/token) —
**estimation** fondée sur le tarif relevé, le devis vrai cite le
tarif du jour.

### Niveau basse qualité — ≈ 0 $ (Quest et gratuit)

- **ce que ça couvre** : texte aux modèles `paid_only: false` (ex.
  `gpt-5.4-nano` — completion 0.0000009375 pollen/token au relevé du
  jour) ; une passe, l'ouverture demandée servie telle quelle ;
- **limites** : rate limits publics, pas d'itération, les réglages
  fins (vitesse, fenêtre) restent à la main de l'utilisateur ;
- **pour qui** : l'animation jetable, la démonstration.

### Niveau qualité moyenne — ≈ 1 $/mois (estimation)

- **ce que ça couvre** : clé au solde payé, `pollenBudget` borné ;
  texte courant (`gpt-6-luna` 0.000000375, `mistral-large-4`
  0.000001575 pollen/token au relevé du jour) ; 1 à 2 itérations de
  réglage (vitesse, ouverture, fenêtre) ;
- **pour qui** : le script propre, réglé, remis tel quel.

### Niveau meilleure qualité — ≈ 5 $/mois (estimation)

- **ce que ça couvre** : modèles premium (`gpt-6.3-astra` 0.00003,
  `grok-4.7` 0.0000045 pollen/token au relevé du jour) ; plusieurs
  itérations, l'ouverture robuste — le script teste la plateforme
  (encodage console, clignotement, sortie propre à l'interruption) et
  porte les trois ouvertures en options commentées ;
- **pour qui** : l'animation destinée à durer, la figure complexe.

## 3. Informations restant à préciser

- les vitesses types (la grille se règlera aux premiers besoins
  servis) ;
- l'ouverture par défaut (la capture hésitait entre console et
  turtle — la console faute de mot, la plus portable).
