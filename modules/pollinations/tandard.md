---
source: modules/notions/tandard.md
mis-à-jour: 2026-12-28
révision: 2026-12-28 — la re-enquête du pipeline (échéance du 2026-12-05 passée) : les faits du jour servent, les tombés se consignent ; l'étude vive vit à platforms/pollinations/investigation.md
---

# Standard des besoins — couverture Pollinations et budget

Ce fichier suit l'organisation du cahier des charges `modules/notions/tandard.md` (exigences EF-1 à EF-5) : pour chaque exigence, la couverture Pollinations (modèles / endpoint / MCP concernés), puis un budget à trois niveaux reposant sur la qualité du travail et/ou le montant que l'utilisateur est prêt à payer.

## 1. Ce qui a été vérifié (le 2026-12-28 — la re-enquête)

L'étude vive (canaux, sondes, citations) vit au terrain
`platforms/pollinations/investigation.md` — ce module ne garde que la
couverture. Les faits du jour :

- **Monnaie** : le pollen est le dollar (docs du jour) — 1 Pollen = 1 $,
  la donnée ne se fonde plus sur une source tierce.
- **Tarifs en direct** : le catalogue public (`GET /v1/models`, 171
  modèles à jour du jour) porte le `pricing` de chaque modèle en
  pollen par token (prompt, prompt caché, completion) — la grille
  vivante remplace les estimations au palier. Repères : `gpt-5.4-nano`
  à 0.0000009375 pollen/token de completion ; `gpt-6-luna` à
  0.000000375 ; `z-ai/glm-5.3-flash` à 0.000000375 ; `grok-4.7` à
  0.0000045 ; `gpt-6.3-astra` à 0.00003 — tous `paid_only: false`.
- **Texte** : les générations gpt-5.4→6.3 (nano, mini, luna, sol,
  terra, astra, codex), grok-4.x, glm-5.3, kimi-k3, mistral-large-4,
  llama-4-maverick, minimax-m3 ; audio (`gpt-audio-1.5`,
  `gpt-audio-mini`) et MIDI (`midijourney`) ; vision et tool-calling
  largement portés ; endpoints `/v1/chat/completions`, `/v1/responses`,
  `/v1/messages` (compatible Anthropic), `/text/{prompt}`.
- **Image** : le défaut est `tongyi-mai/z-image-turbo` — plus `flux`.
  La flotte du jour : flux.2/3 (pro, max, flex, klein), gemini
  nano-banana-3, seedream-5 (flash/pro), gpt-image-2.x, qwen-image-3,
  wan-2.7-image, ideogram-v4, recraft-v4.1. **Une génération image
  exige une clé** — le « flux illimité et gratuit sans clé » de
  novembre est tombé ; sans clé, seule une URL déjà cachée se rend.
- **Économie du solde** : les paliers nommés (Spore/Seed/Flower/Nectar)
  ne paraissent plus au docs ; le régime du jour est **solde payé +
  solde Quest** : `pollenBudget` borné par clé (les filles héritent
  dans la limite de la mère), `questPollenOnly`, erreurs 402
  `QUEST_POLLEN_*`, clés prépayées x402, permissions fines
  `account:usage` / `account:keys`. Les recharges périodiques de
  novembre ne se confirment plus — à trancher au guichet.
- **Sûreté** : les contrôles `safe` activés ajoutent des frais à
  l'appelant ; le cache partagé répond aux requêtes identiques (les
  Nova facturent un hit à 25 % du prompt).
- **Agents** : appel par nom — `owner/agent-name` ; les agents gérés
  ne facturent que les modèles et outils consommés ; une clé secrète
  unique sert tout. Sept entrées de l'auteur au registre du jour
  (skill, seli, drew, charly, stely, waltz, pica) ; fabel n'y
  paraît pas encore — suivi à la veille.
- **Serveur MCP officiel Pollinations-MCP** : `https://gen.pollinations.ai/mcp/pollinations`
  (Streamable HTTP), authentification `Authorization: Bearer <clé>`,
  appels débités du portefeuille de la clé — outils de génération
  (texte, image, vidéo, audio, transcription, 3D, embeddings) et de
  suivi (`listModels` — tarifs en direct, `getBalance`, `getUsage`,
  `getEarnings`), plus la gestion des clés. Le connecteur
  « Add to Claude » (2026-12-27) épargne la copie de clé.
- **Computer-MCP** : les candidats de novembre tiennent (Agent360
  macOS local ; Perplexity cloud) — le choix reste à trancher.

## 2. Couverture exigence par exigence

### EF-1 — Base de connaissances modulaire

Hors périmètre Pollinations : le dépôt GitHub public, le catalogue `modules/_index` et la chaîne publiée `notions → pollinations` (les besoins bruts vivent en captures au dépôt privé des entrées brutes) vivent sur GitHub (hébergement et versionnage). Pollinations n'est pas mobilisé pour cette exigence ; il intervient à partir de EF-2.

### EF-2 — Agent applicatif

- Un agent applicatif sur Pollinations se configure avec `systemPrompt` + `baseModel` (+ `mcpServers`) — vérifié, toujours.
- La qualification du besoin (titre, taille, style, public, contraintes) et la proposition de montants sont de la génération de texte : `generateText` (MCP) ou endpoint `/v1/chat/completions` — vérifié.
- Les montants proviennent des niveaux de qualité définis dans chaque module de `modules/<plateforme>/`, exprimés en Pollen (le pollen est le dollar) — **les tarifs par modèle se lisent en direct au catalogue (`pricing`)** : la grille d'un module cite le modèle retenu et son tarif du jour, l'estimation n'invente plus un prix.

### EF-3 — Agent de ronde

- La ronde s'exécute hors Pollinations (tâche planifiée de l'assistant expert) : Pollinations ne l'héberge pas aujourd'hui.
- Pollinations fournit en revanche la matière première des fichiers de ce dossier : potentialités et frais réels, consultables en direct — le catalogue public (`pricing` par modèle) et `getModelStatus` (fiabilité/latence) — vérifié.
- Si la ronde devait être portée sur Pollinations, Pollinations-MCP et Computer-MCP seraient mobilisables via `mcpServers`.

### EF-4 — Agent Fabel (Pollinations)

- Fabel est un agent Pollinations natif : `systemPrompt` + `baseModel` + `mcpServers` ; le prompt déployé porte la clé aux marqueurs (`<GITHUB_TOKEN>`, `<GITHUB_TOKEN_UNSAFE>` — la règle stricte des trois périmètres, le prompt stocké ne garde que le marqueur).
- **Pollinations-MCP** (officiel) : génération texte/image des livrables, plus `listModels` (tarifs à jour pour les devis) et `getBalance`/`getUsage` (suivi du budget Pollen) — vérifié.
- **Computer-MCP** : exécution des commandes GitHub littérales quand aucun outil shell natif n'est disponible ; deux candidats vérifiés — **choix final à préciser**.
- Écriture restreinte aux captures du dépôt des entrées brutes (contrainte du standard) ; le dépôt de connaissances est lecture seule.
- Au registre du jour : pica y figure, fabel n'y paraît pas encore — la veille re-sonde.

### EF-5 — Cas d'usage « livre avec illustrations »

- Rédaction du livre : `generateText` avec les modèles texte du jour (claude/gemini/openai en catégories, les IDs exacts se lisent au catalogue) — vérifié.
- Illustrations (couverture, scènes) : **génération image avec clé** — défaut `tongyi-mai/z-image-turbo`, hauts de gamme `gemini-nano-banana-3`, `bytedance/seedream-5.0-pro`, `openai/gpt-image-2.6`, `black-forest-labs/flux-3-image` ; jusqu'à quatre modèles à la virgule essayés dans l'ordre, seul le répondant se facture.
- Option livre parlant : `generateAudio` (`gpt-audio-1.5`, `gpt-audio-mini`).
- Montants proposés à l'utilisateur : directement en Pollen (le pollen est le dollar) ou convertis en devise par le module.

## 3. MCP dans toutes les applications

Conformément au standard : **Pollinations-MCP** (officiel : génération + suivi Pollen + tarifs live) et **Computer-MCP** (contrôle d'ordinateur/terminal pour les commandes littérales) seront intégrés dans **toutes** les applications de l'utilisateur sur Pollinations, via le tableau `mcpServers` de la configuration d'agent.

## 4. Budget à trois niveaux

Base du jour : le pollen est le dollar ; les tarifs par modèle se lisent
en direct au catalogue ; le régime du solde est payé + Quest (les
paliers nommés sont tombés) ; l'image exige une clé. Les montants
mensuels ci-dessous restent des **estimations d'ordre de grandeur**,
calées sur la consommation réelle mesurée via `getBalance`/`getUsage`.

### Niveau basse qualité — ≈ 0 $ (Quest et gratuit)

- **Ce que ça couvre** : texte sur les modèles `paid_only: false` (la
  quasi-totalité du catalogue, du nano au llama) au niveau anonyme ou
  Quest ; images à `z-image-turbo` au tarif de base avec clé Quest ;
  production en une passe, sans itération ni relecture.
- **Limites** : soumises aux rate limits publics ; pas d'itération ;
  le Quest se borne (`questPollenOnly`) et peut se verrouiller
  (402 `QUEST_POLLEN_RESTRICTED`).
- **Pour qui** : tests, prototypes, validation de concept.

### Niveau qualité moyenne — ≈ 5 à 10 $/mois (estimation)

- **Ce que ça couvre** : clé secrète au solde payé, `pollenBudget`
  borné (les clés filles héritent) ; texte courant (`gpt-6-luna`,
  `glm-5.3-flash`, `mistral-large-4`) ; images `z-image-turbo` /
  `qwen-image-2.1` / `gpt-image-1.5` dimensionnées ; 1 à 2 itérations
  par livrable ; suivi du budget via `getBalance`/`getUsage`.
- **Pour qui** : productions régulières de bonne facture (ex. livre
  illustré standard), budget maîtrisé.

### Niveau meilleure qualité — ≈ 20 à 50 $/mois (estimation)

- **Ce que ça couvre** : clé secrète sans budget (solde du compte) ;
  modèles premium côté texte (`gpt-6.3-astra`, `grok-4.7`,
  `kimi-k3.1-pro`) et image (`nano-banana-3`, `seedream-5.0-pro`,
  `gpt-image-2.6`, `flux-3`) ; plusieurs itérations et relectures
  (vision) ; option audio ; suivi Pollen systématique, tarifs lus en
  direct au catalogue au moment du devis.
- **Pour qui** : livrables aboutis destinés à la diffusion, exigence
  de qualité maximale.

## 5. Synthèse budgétaire

| Niveau | Texte (exemples du jour) | Image (exemples du jour) | Itérations | Coût estimé/mois | Accès |
|---|---|---|---|---|---|
| Basse qualité | `gpt-5.4-nano`, `glm-5.3-flash`, `llama-3.3-70b` | `z-image-turbo` (défaut) | 0 | ≈ 0 $ (Quest) | anonyme, clé Quest |
| Qualité moyenne | `gpt-6-luna`, `glm-5.3`, `mistral-large-4` | `qwen-image-2.1`, `gpt-image-1.5` | 1–2 | ≈ 5–10 $ | clé secrète, budget borné |
| Meilleure qualité | `gpt-6.3-astra`, `grok-4.7`, `kimi-k3.1-pro` | `nano-banana-3`, `seedream-5.0-pro`, `flux-3` | 3+ | ≈ 20–50 $ | clé secrète sans budget |

## 6. Informations restant à préciser

- Les montants de recharge du régime Quest/payé (les paliers nommés
  sont tombés) : à trancher au guichet `enter.pollinations.ai` — voie
  facturée ou session connectée, jamais à la ronde.
- Les prix image par image : le `pricing` de chaque entrée du
  catalogue `/image/models` se relève au prochain besoin concret.
- Le choix du Computer-MCP retenu (Agent360 macOS local vs
  Perplexity cloud) : à trancher selon les applications visées.
- L'absence de fabel au registre des agents du jour : à re-sonder à
  la veille (cachet d'inscription, autre nom d'appel, ou geste à
  porter au chat).
