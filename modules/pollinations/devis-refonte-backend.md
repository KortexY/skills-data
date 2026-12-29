---
source: modules/notions/devis-refonte-backend.md
mis-à-jour: 2026-12-29
révision: 2026-12-29 — la brique naît de la capture du 2026-12-06 (CR-1) ; les tarifs cités sont ceux relevés à l'enquête du 2026-12-28 (platforms/pollinations/investigation.md), ils se relisent en direct au catalogue au moment du devis
---

# Devis de refonte backend — couverture Pollinations et budget

Ce fichier suit l'organisation de la notion
`modules/notions/devis-refonte-backend.md` : la couverture Pollinations
du besoin, puis le budget à trois niveaux.

## 1. La couverture Pollinations

Le devis de travail technique est de la génération de texte et de
code — aucune image, aucun audio : le besoin vit au canal texte.

- **la qualification du chantier** : `generateText` (MCP) ou
  `/v1/chat/completions` — les questions de qualification (pile,
  périmètre, taille, délai, qualité) se tiennent en dialogue, le
  modèle texte les porte ;
- **le devis lui-même** : le document d'audit et de cadrage, le plan
  de refonte, la spécification d'API — `generateText` aux modèles
  texte du jour ; le code et les scripts se livrent en fichiers ;
- **les tarifs au moment du devis** : `listModels` (MCP) rend le
  `pricing` de chaque modèle en direct — la grille du devis cite le
  modèle retenu et son tarif du jour (C-3 : le prix ne s'invente
  pas) ;
- **le suivi du budget** : `getBalance` / `getUsage` (MCP) ;
- **la livraison** : Computer-MCP pour les commandes littérales et les
  fichiers quand aucun outil shell natif ne sert — Pollinations-MCP et
  Computer-MCP dans toutes les applications (le standard, EF-3.5).

## 2. Le budget à trois niveaux

Le pollen est le dollar ; les tarifs par modèle se lisent en direct au
catalogue (`pricing`). Les montants ci-dessous sont des **estimations
d'ordre de grandeur** — le devis vrai cite les tarifs du jour et le
volume estimé du chantier.

### Niveau basse qualité — ≈ 0 $ (Quest et gratuit)

- **ce que ça couvre** : texte aux modèles `paid_only: false` (ex.
  `gpt-5.4-nano`, completion 0.0000009375 pollen/token au relevé du
  2026-12-28) ; production en une passe, sans itération ni relecture ;
- **limites** : rate limits publics, pas d'itération ; le Quest se
  borne (`questPollenOnly`) et peut se verrouiller (402) ;
- **pour qui** : un cadrage rapide, un devis indicatif.

### Niveau qualité moyenne — ≈ 5 à 10 $/mois (estimation)

- **ce que ça couvre** : clé au solde payé, `pollenBudget` borné ;
  texte courant (`gpt-6-luna` — completion 0.000000375 pollen/token au
  relevé du jour ; `mistral-large-4` — 0.000001575) ; 1 à 2
  itérations par document ; suivi `getBalance`/`getUsage` ;
- **pour qui** : les devis de chantier réalistes — le plan et la
  spécification livrés.

### Niveau meilleure qualité — ≈ 20 à 50 $/mois (estimation)

- **ce que ça couvre** : clé sans budget ; modèles premium
  (`gpt-6.3-astra` — completion 0.00003 pollen/token au relevé du
  jour ; `grok-4.7` — 0.0000045) ; itérations et relectures (vision),
  revue de code ; tarifs relus au catalogue à chaque devis ;
- **pour qui** : les chantiers aboutis — audit, plan, spécification,
  code et documentation.

## 3. Informations restant à préciser

- la forme finale du devis (le mémo du projet tranchera) ;
- la grille des montants par type de chantier : elle s'étalonnera aux
  premiers devis servis — les tarifs, eux, vivent au catalogue.
