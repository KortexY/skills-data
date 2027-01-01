# Standard des besoins à mettre en œuvre — cahier des charges

## Objet et contexte

Ce cahier des charges est le **standard de référence** du projet — né du study standard (v1, as-of 2026-11-05 ; le dossier studies est abandonné, l'original vit à l'histoire git du dépôt) : l'ensemble des besoins et règles à mettre en œuvre pour le système de base de connaissances modulaire hébergé dans le dépôt GitHub public `KortexY/skills-data` (branche `main`). Le système articule trois acteurs : une base de connaissances modulaire, des agents applicatifs en session utilisateur, et un agent de ronde planifié qui fait avancer la chaîne de connaissances. Toute évolution du système doit rester cohérente avec ce standard ; tout écart constaté est une lacune à combler.

**Révision du 2026-11-25 (décisions FT).** L'écriture directe des studies par les agents applicatifs cède la place au **régime captures** : un besoin non couvert se consigne en capture — un extrait privé de la conversation, un fichier par extrait — dans le dépôt privé des entrées brutes ; la capture ne bouge plus, la fusion relève du processing. Le dépôt de connaissances devient strictement lecture seule pour les agents applicatifs. La première chaîne (`studies → notions → pollinations`, tenue une fois par la ronde — en pause) s'achève : le dossier `modules/studies/` est abandonné, les besoins bruts vivent en captures, et le pipeline (`captures → processing → models → compiled`) en est la relève. À la structuration Kortex du pilote (2026-11-25), le WIKI du POC est absorbé par le suivi du pilote — la documentation de référence vit ici et au catalogue. Clauses révisées : EF-1.3, EF-1.5, EF-1.6, EF-2.3, EF-2.4, EF-2.5, EF-3.1, EF-3.3, EF-3.4, EF-4.2, EF-4.3, EF-4.4, EF-5.2, C-2, C-4, C-5, CR-1, CR-3, CR-4.

**Révision du 2027-01-02 (FD, approuvée par FT).** L'entrée directe naît : le savoir qui ne passe pas par la capture — un standard, un corpus, la couverture d'une plateforme — s'insère à la main à `direct/`, à la racine du dépôt de données, sans contenu type ; le premier passage lui donne ses propriétés, la transformation la sert, et la fusion se consigne à l'index du dossier (`direct/_index.yaml` — `merged`), jamais à l'entrée. Le dossier `modules/` devient le territoire du pipeline — le compte-rendu, la notion, le modèle — ; le compilé naît aux repos officiels — celui que l'agent, le modèle IA et le MCP consomment —, les adaptations propres vivent aux fabrics. Le catalogue est `direct/_index`, le présent standard vit à `direct/standard.md`, la couverture d'une plateforme à `direct/<plateforme>/`. Clauses révisées : EF-1.2, EF-1.3, EF-1.4, EF-1.6, EF-2.1, EF-3.1, EF-3.2, EF-3.4, EF-3.5, EF-4.3, C-2, C-5, CR-2, CR-4, CR-5.

## Exigences fonctionnelles

### EF-1 — Base de connaissances modulaire

- **EF-1.1** Un dépôt GitHub public unique (`KortexY/skills-data`, branche `main`) héberge toute la connaissance.
- **EF-1.2** Un catalogue `direct/_index` (extensions acceptées dans l'ordre : `.md`, `.yaml`, `.yml`, `.json`) est le point d'entrée unique du dépôt : il répertorie les entrées directes — le standard, les corpus, les dossiers de plateforme — et y consigne la fusion (`merged`).
- **EF-1.3** La chaîne de connaissances publiée est matérialisée par les dossiers de `modules/` : `modules/processing/` (comptes-rendus) → `modules/notions/` (questionnements — une entrée, un fichier) → `modules/models/` (modèles de savoir). Le savoir y entre par deux portes : les captures du dépôt privé des entrées brutes et les entrées directes (`direct/` — sans contenu type, le premier passage leur donne leurs propriétés). La couverture d'une plateforme — l'implémentation et les budgets — vit à `direct/<plateforme>/` (ex. `direct/pollinations/`).
- **EF-1.4** Le système est multi-plateformes : un agent tournant sur une plateforme P consulte son dossier de plateforme `direct/<plateforme>/` (ex. Pollinations → `direct/pollinations/`), servi par le catalogue.
- **EF-1.5** Chaque agent vit dans son fabric — le dépôt pilote de l'agent — : `persona/` et les plateformes (`<plateforme>/system/prompt.md`, `<plateforme>/description.md`).
- **EF-1.6** La documentation de référence vit dans le présent standard, le catalogue `direct/_index` et `modules/README.md` (la structure du dépôt) ; le `README.md` du dépôt y renvoie.

### EF-2 — Agent applicatif (en session utilisateur)

- **EF-2.1** L'agent dispose du catalogue `direct/_index` pour trouver rapidement les modules adéquats : il recherche, dans le dossier de sa plateforme (`direct/<plateforme>/`), ceux qui conviennent au besoin de l'utilisateur.
- **EF-2.2** Module trouvé : il réunit les informations nécessaires — titre, taille (physique ou en nombre de caractères), style, public, contraintes — puis propose un montant, ou plusieurs au choix, selon les niveaux de qualité du module.
- **EF-2.3** Module introuvable : il informe l'utilisateur qu'il apprend encore, fait de son mieux pour répondre au besoin avec le module standard, et consigne simultanément, scrupuleusement, une **capture** dans le dépôt privé des entrées brutes : un extrait de la conversation portant le besoin tel qu'exprimé, le contexte, les contraintes, le livrable attendu et ce qui reste à préciser — les explications de l'utilisateur y sont recueillies subtilement, au moment de la qualification et au repli, car la conversation ne se rejoue pas et la capture doit se tenir seule.
- **EF-2.4** Chaque capture porte un frontmatter : la source (la plateforme — ex. Pollinations — et l'application qui tourne, si connue), la date. Elle ne se versionne pas : créée, elle ne bouge plus.
- **EF-2.5** Complément inter-sessions : lorsqu'une conversation ultérieure complète un besoin déjà consigné, elle écrit sa propre capture — les captures ne bougent, ne fusionnent ni ne se mettent à jour ; la fusion d'extraits complémentaires relève du processing.

### EF-3 — Agent de ronde (assistant expert planifié)

- **EF-3.1** Il prend les captures du dépôt des entrées brutes et les entrées directes du dépôt de données, et les transforme en comptes-rendus prêts à l'étude : `modules/processing/` — le sensible au miroir.
- **EF-3.2** Il prend les comptes-rendus, les étudie et crée les questionnements dans `modules/notions/` (une entrée, un fichier), puis les modèles de savoir dans `modules/models/<slug>/` — la recherche et le modèle ; le compilé en naît aux repos officiels (`modules/compiled/<plateforme>/`), celui que l'agent, le modèle IA et le MCP consomment.
- **EF-3.3** Une capture nouvelle complétant un besoin déjà couvert déclenche la re-étude de la notion et du module correspondants — les captures ne se modifient pas : le traitement fusionne, la chaîne redérive.
- **EF-3.4** Les notions sont produites avec expertise et ressources : analyse scrupuleuse des sources (captures et entrées directes), extension possible en plusieurs notions, fichiers organisés, structurés, instructifs, ressemblant à des cahiers des charges, avec frontmatter référençant les sources.
- **EF-3.5** Le dossier de plateforme pollinations (`direct/pollinations/`) traduit les potentialités et les frais autour des fonctionnalités de Pollinations : il suit l'organisation du standard et propose un budget reposant sur la qualité du travail et/ou le montant que l'utilisateur est prêt à payer, avec des estimations pour meilleure qualité, qualité moyenne et basse qualité. **Pollinations-MCP et Computer-MCP seront utilisés dans toutes les applications sur Pollinations.**

### EF-4 — Agent Fabel (plateforme Pollinations)

- **EF-4.1** Identité : id `fabel`, Full name Fabel, hébergé sur Pollinations.
- **EF-4.2** Sa description publique et son prompt système sont versionnés dans le fabric de l'agent (`pollinations/system/prompt.md`, `pollinations/description.md`).
- **EF-4.3** Il lit le catalogue (`direct/_index`) et consulte ses modules dans `direct/pollinations/` par le canal brut du dépôt public — la lecture ne requiert aucune clé. L'écriture des captures passe par l'API GitHub du dépôt des entrées brutes, en commandes littérales ; Pollinations ne permettant pas de masquer les secrets, la clé dédiée aux agents ne vit que dans le prompt déployé — le prompt stocké porte le marqueur, la valeur voyage par le chat.
- **EF-4.4** Son écriture est restreinte aux captures du dépôt des entrées brutes (`skills/modules/captures/`, un fichier par extrait) ; le dépôt de connaissances lui est strictement lecture seule.

### EF-5 — Cas d'usage de référence (livre avec illustrations)

- **EF-5.1** Utilisateur : « J'ai besoin d'un livre avec illustrations. » Module trouvé : l'agent demande quel titre, quelle taille (physique ou en nombre de caractères) ; les informations réunies, il propose un montant (ou plusieurs au choix).
- **EF-5.2** Module introuvable : « Je vais créer ce livre pour vous. Sachez cependant que je suis toujours en train d'évoluer à force d'apprendre. » — et l'agent consigne la capture du besoin dans le dépôt des entrées brutes, avec toutes les explications récupérées subtilement.

## Contraintes

- **C-1 Langues** : les artifacts du dépôt sont en français ; un agent applicatif comme Fabel répond dans la langue de l'utilisateur ; le prompt système de Fabel est en anglais.
- **C-2 Nommage** : kebab-case ; même nom de base tout au long de la chaîne publiée (l'entrée directe, la notion, le modèle) ; suffixe distinctif en cas de collision ; sous-dossiers aplatis.
- **C-3 Intégrité** : aucune invention de faits ni de prix ; les estimations sont explicitement signalées ; les manques sont notés « à préciser ».
- **C-4 Secrets** : le jeton de ronde (assistant planifié) ne figure jamais dans le dépôt ; la clé dédiée aux agents voyage par le chat et ne vit que dans le prompt déployé (le prompt stocké ne porte que le marqueur ; aucun dépôt ne la conserve) ; les deux jetons ne doivent jamais être confondus.
- **C-5 Périmètres d'écriture** : la ronde ne modifie, au dépôt de données, que `modules/processing/`, `modules/notions/` et `modules/models/` — le terrain s'enquiert à `platforms/<plateforme>/`, le compilé naît aux repos officiels (`modules/compiled/<plateforme>/`) ; la fusion se consigne aux index (`merged`), jamais aux entrées. Fabel ne modifie que `skills/modules/captures/` du dépôt des entrées brutes.

## Critères de réussite

- **CR-1** Toute capture nouvelle produit ou enrichit une ou plusieurs notions à la prochaine exécution de la chaîne planifiée.
- **CR-2** Toute notion nouvelle ou modifiée produit son modèle de savoir — puis son compilé — dans la même exécution de la ronde.
- **CR-3** La re-étude est automatiquement déclenchée par une capture complétant, en inter-sessions, un besoin déjà consigné.
- **CR-4** Fabel trouve ses modules via `direct/_index` (canal brut, sans clé) et consigne ses captures dans `skills/modules/captures/` du dépôt des entrées brutes, par commandes littérales.
- **CR-5** Chaque exigence du standard dispose, dans `direct/pollinations/`, d'une couverture Pollinations et d'un budget à trois niveaux.

## Informations restant à préciser

- Le contenu du catalogue `direct/_index` — il liste l'entrée `standard` et le dossier de plateforme `pollinations` ; il s'enrichira à mesure des modules.
- La grille de montants que les modules devront proposer aux utilisateurs (à définir module par module, en s'appuyant sur les frais réels de Pollinations).
- Les noms exacts des « applications qui tournent » côté utilisateur, à reporter dans le frontmatter `source` des captures.
- Le ou les Computer-MCP retenus (plusieurs produits existent ; le choix précis reste à arrêter côté Pollinations).
