---
source: re-enquête du pipeline (tâche unique « Kortex — le pipeline », passage du 2026-12-28 16:00, heure de Douala)
mis-à-jour: 2026-12-28
valid-until: 2027-01-28
méthode: lecture pure — catalogue public et docs officiels seuls ; zéro génération, zéro frais
canal: la clé du CLI (auth status) et les sondes anonymes ; aucune génération n'a servi l'étude
---

# Investigation Pollinations — la re-enquête du terrain

L'enquête précédente datait du 2026-11-05 (au module `tandard`) ;
l'échéance `valid-until` du 2026-12-05 étant passée, la re-enquête
rejoignit la pile du passage — priorité haute. La présente étude
réfute et complète les faits de novembre par les canaux gratuits du
2026-12-28 : le catalogue public (`GET /v1/models`, 171 entrées), les
docs officielles du jour (`APIDOCS.md`, README du dépôt — à jour au
2026-12-27) et l'état du compte par `auth status`. Aucune génération :
la facture ne s'applique qu'aux agents et modèles déployés.

## 1. Ce qui a été vérifié (le 2026-12-28)

- **Monnaie** : le pollen est le dollar — « Amounts are in US
  dollars: a `balance` of `12.5` is $12.50. Fields and values named
  `pollen` … are US dollars too » (APIDOCS §account). Le ratio
  1 Pollen = 1 $ tient.
- **Tarifs en direct** : chaque entrée du catalogue porte son
  `pricing` en pollen par unité facturée — `promptTextTokens`,
  `promptCachedTokens`, `completionTextTokens` ; les tokens cachés,
  d'écriture de cache et d'image en entrée se facturent au tarif du
  prompt ; un `"0"` se lit gratuit ; les appels d'outils payants
  d'un agent se facturent en sus (APIDOCS §models). Repères relevés
  (pollen/token, tous `paid_only: false`) :
  - `openai/gpt-5.4-nano` — prompt 0.00000015, completion 0.0000009375 ;
  - `openai/gpt-6-luna` — prompt 0.000000075, completion 0.000000375 ;
  - `openai/gpt-6.3-astra` — prompt 0.000006, completion 0.00003 ;
  - `z-ai/glm-5.3-flash` — prompt 0.0000001125, completion 0.000000375 ;
  - `x-ai/grok-4.7` — prompt 0.0000015, completion 0.0000045 ;
  - `mistralai/mistral-large-4` — prompt 0.000000525, completion 0.000001575 ;
  - `meta/llama-3.3-70b-instruct` — 0.0000005325 aux deux bouts.
- **Catalogue** : 171 modèles à catégorie `text` (les audio compris —
  la catégorie ne distingue pas encore les modalités de sortie) ;
  les générations gpt-5.4/5.5/5.6 et 6.x en ligne (nano, mini, luna,
  sol, terra, astra, codex), grok-4.x, glm-5.3 et 5.3-flash,
  kimi-k3 et k3.1-pro, mistral-large-3/4, llama-4-maverick et
  llama-3.3-70b, minimax-m3, nemotron-3.x ; audio
  (`openai/gpt-audio-1.5`, `gpt-audio-mini`) et MIDI
  (`pollinations/midijourney`, `midijourney-large`) ; les entrées
  portent `input_modalities`, `output_modalities`, `capabilities`
  (tool_calling, reasoning), `supported_endpoints`
  (`/v1/chat/completions`, `/text`, `/text/{prompt}`, `/v1/responses`,
  `/v1/messages`) et le pricing — le catalogue est public sans clé ;
  avec clé, il se filtre aux permissions de la clé et les modèles
  `paid_only` se cachent sans solde payant (APIDOCS §models).
- **Endpoints** : Chat Completions (`/v1/chat/completions`),
  Responses (`/v1/responses`), Messages compatible Anthropic
  (`/v1/messages` — bearer ou `x-api-key`), les routes texte brutes
  (`/text/{prompt}`) et les routes image (`/v1/images`,
  `image.pollinations.ai`). Mêmes garde-fous partout : solde,
  permissions de clé, rate limits, cache, facturation.
- **Image — la flotte a changé de tête** : le défaut est désormais
  `tongyi-mai/z-image-turbo` (APIDOCS §image) — plus `flux`. La
  flotte citée au jour : familles flux.1/2/3 (kontext-pro, schnell,
  klein-4b, flex, max, pro), gemini-image (2.5/3.1 flash, nano-banana
  2.1/3, 3-pro-image), seedream 4.0→5.5 (lite, flash, pro),
  gpt-image (1-mini → 2.6), qwen-image (2.1 → 3), wan-2.7-image,
  ideogram-v4, recraft-v4.1 (flash, vector, pro), muse-image-2,
  minimax-h3-image, krea-2-medium, stable-diffusion-3.5. Un appel
  peut porter jusqu'à quatre modèles à la virgule, essayés dans
  l'ordre, chacun à son prix, seul le répondant se facture.
- **Image anonyme — le gratuit sans clé est mort** : « Without a
  key, only an already cached URL returns an image. Generating a
  new … » (APIDOCS §image) — une génération image nouvelle exige
  désormais une clé. Le fait de novembre (« flux illimité et gratuit
  ») ne tient plus au jour. Le listing legacy
  (`image.pollinations.ai/models`) ne rend plus que `sana` sans
  davantage ; le catalogue canonique est `/image/models`.
- **Économie du solde — les paliers ont cédé la place** : ni
  Spore ni Seed ni Flower ni Nectar ne paraissent au docs du jour ;
  le modèle du jour est **solde payé + solde Quest** : `pollenBudget`
  par clé (nul = illimité pour les clés secrètes, les clés filles
  héritent dans la limite de la mère), `questPollenOnly` (une clé
  bornée au Quest), 402 `QUEST_POLLEN_ONLY` / `QUEST_POLLEN_RESTRICTED`
  (le Quest se débloque d'un premier achat), clés prépayées **x402**
  (signer les termes, la clé naît avec son budget), création limitée
  à une clé par 10 s, permissions `account:usage` (lecture) et
  `account:keys` (administration). Les recharges horaires/quotidiennes
  de novembre ne se confirment plus — la question des paliers passe
  au guichet `enter.pollinations.ai` pour être tranchée.
- **Sûreté facturée** : les contrôles `safe` activés (privacy,
  secrets, sexual, violence, shield) ajoutent des frais payés par
  l'appelant — le défaut n'active rien.
- **Cache partagé** : les requêtes identiques se répondent du cache ;
  les modèles Nova facturent les hits à 25 % du prompt (création de
  cache gratuite, TTL ~5 min).
- **Agents** : les agents publiés s'appellent par nom —
  `owner/agent-name` (README du jour) ; les agents gérés ne facturent
  l'appelant que les modèles et outils consommés ; une clé secrète
  unique sert modèles officiels, modèles communautaires et agents.
  Le connecteur MCP « Add to Claude » (2026-12-27) remplit les
  détails du connecteur Pollinations-MCP ; les clients à connexion
  dépensent les crédits sans copier de clé API.
- **Le registre des agents au jour** : sept entrées de l'auteur —
  `community/fabricetayou/skill`, `seli`, `drew`, `charly`, `stely`,
  `waltz`, `pica` (owned_by KortexY, l'étiquette `agent` sur cinq) —
  **fabel n'y paraît pas**, alors que pica y figure et que les deux
  agents furent déployés au même soir. Le fait se consigne tel quel :
  l'inscription au registre peut suivre le déploiement d'un pas ; le
  suivi se rend à la pile de veille.
- **Le portefeuille du compte au jour** (lecture gratuite `auth
  status`) : pollen 1.0312, budget de la clé 0.1 — la clé du CLI vit
  bornée à 0.1 $ de budget.

## 2. Les corrections portées au module

1. Le budget à trois niveaux se re-cale sur le régime du jour : le
   niveau basse qualité vit au **solde Quest** et aux modèles
   `paid_only: false` (la quasi-totalité des textes du catalogue) ;
   les niveaux moyen et meilleure vivent au **solde payé** avec
   `pollenBudget` borné par clé. Les montants mensuels restent des
   estimations — les tarifs par modèle se lisent en direct au
   catalogue (`pricing`), la donnée vivante n'a plus besoin de
   palier pour être vraie.
2. Les illustrations d'un livre : le défaut image est
   `z-image-turbo` ; les hauts de gamme du jour (nano-banana-3,
   seedream-5-pro, gpt-image-2.6, flux-3) remplacent la liste de
   novembre ; une génération image exige une clé — le niveau
   « gratuit sans clé » ne couvre que le texte (anonyme) et les URLs
   déjà cachées.
3. La monnaie est confirmée au docs du jour (pollen = $) — le ratio
   1:1 ne se fonde plus sur une source tierce.

## 3. Ce qui reste à préciser

- Les montants de recharge : le régime Quest/payé remplace les
  paliers nommés ; les valeurs exactes de recharge (et leur
  persistance) se vérifient au guichet `enter.pollinations.ai` —
  voie facturée ou session connectée, jamais à la ronde.
- La flotte image exacte et ses prix par image : `/image/models`
  rend les IDs canoniques ; les prix par image se lisent au
  `pricing` de chaque entrée (à relever au prochain besoin concret).
- L'absence de fabel au registre des agents : à re-sonder au
  prochain passage de veille (cachet d'inscription, autre nom
  d'appel, ou geste à porter au chat).
- Le Computer-MCP retenu (Agent360 local vs Perplexity cloud) :
  tranchage encore ouvert, inchangé depuis novembre.
