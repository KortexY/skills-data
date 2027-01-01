# modules — la structure du savoir : deux entrées, une chaîne

Ce document consigne la structure du dossier `modules/` et de son
adjacent `direct/` — l'exemple vivant d'un modèle de savoir, de
l'entrée au modèle. Il est la référence du dépôt pour la structure :
ce qui vit où, sous quel nom, avec quelles clés ; toute évolution de
la structure s'y consigne. La doctrine vit aux instructs du pipeline
(`kortex-pipeline.instruct.md` et les instructs d'étage, par l'index
du store) ; le catalogue des entrées directes `direct/_index.yaml`
est le point d'entrée unique du dépôt — le standard de référence du
système vit à `direct/standard.md`. Les clés des YAML sont anglaises —
la convention machine ; la prose est française — la maison.

Le modèle de savoir ne se confond pas avec le modèle IA : celui-ci est
la connaissance organisée — l'étude scrupuleuse d'un sujet, le
fichier fini qui se suffit —, né du pipeline (la transformation, la
notion, la modélisation) ; le modèle IA, lui, vit à sa plateforme — le
compilé seul lui est destiné — à l'agent, comme au MCP également.

## 1. Les deux entrées — la capture et le direct

Le savoir entre de deux façons dans la chaîne :

- **la capture** — la matière vive d'une conversation : l'agent de la
  plateforme la consigne au dépôt privé des entrées brutes
  (`skills/modules/captures/`) ; elle ne bouge plus, et la fusion se
  consigne à l'index du dossier — `merged`
  (`kortex-pipeline-investigation.instruct.md`).
- **le direct** — le savoir qui ne passe pas par la capture : un
  standard, un corpus, la couverture d'une plateforme — inséré à la
  main par l'auteur, à `direct/`, à la racine du dépôt de données
  (`kortex-pipeline-direct.instruct.md`).

Les fichiers de `direct/` sont sans contenu type : aucun frontmatter à
l'insertion. Au premier passage, le fichier prend ses propriétés — la
création, la fraîcheur —, puis l'entrée passe par `processing` comme
une capture : la fusion se consigne à l'index du dossier
(`direct/_index.yaml` — `merged`). Quelle que soit la structure de
l'entrée — fichier unique ou dossier —, la notion qui en résulte est
TOUJOURS un seul fichier : `modules/notions/<slug>.md`.

## 2. L'exemple — l'état réel du dépôt (2027-01-01)

```
direct/                                   ← le savoir inséré à la main — sans contenu type
├── _index.yaml                           ← le catalogue des entrées directes — le point d'entrée unique (la fusion s'y consigne)
├── standard.md                           ← le standard de référence — le cahier des charges (entrée : fichier unique)
└── pollinations/                         ← le dossier de plateforme — la couverture EF-1 à EF-5 et les budgets (entrée : dossier)
    ├── _meta.yaml                        ← les dates du dossier
    └── standard.md                       ← le module standard

modules/                                  ← les produits de la chaîne — le pipeline y écrit
├── README.md                             ← le présent — la structure consignée
├── processing/                           ← les comptes-rendus — captures et entrées directes interprétées (à naître au passage)
├── notions/                              ← les notions — une entrée, un fichier (à naître au passage)
└── models/<slug>/                        ← l'étude (recherche.md) et le modèle fini (modele.md) (à naître au passage)

platforms/
└── pollinations/                         ← le terrain — l'enquête de la plateforme
    ├── _meta.yaml                        ← les dates du terrain
    └── investigation.md                  ← l'étude vive — canaux, sondes, citations
```

La capture, elle, ne vit pas ici : le dépôt des entrées brutes
(privé) la garde — `skills/modules/captures/`. Le compilé non plus :
il naît au repo officiel de l'agent et du modèle IA —
`modules/compiled/pollinations/` —, jamais au dépôt de données.

## 3. Les étages — où chaque produit vit

| L'étage | Le produit | L'adresse |
|---|---|---|
| 1. l'enquête | la capture | `skills/modules/captures/` au dépôt des entrées brutes (privé) |
| 1. l'enquête | le terrain | `platforms/<plateforme>/` du dépôt de données |
| 1. le direct | l'entrée directe | `direct/<entrée>` — fichier unique ou dossier |
| 2. la transformation | le compte-rendu | `modules/processing/` |
| 3. la notion | le questionnement | `modules/notions/<slug>.md` — toujours un seul fichier |
| 4. la modélisation | le modèle de savoir | `modules/models/<slug>/` — la recherche et le modèle |
| 5. l'adaptation | le compilé | `modules/compiled/<plateforme>/` au repo officiel de l'agent, du modèle IA et du MCP |
| 6. les adaptations propres | le prompt d'étage | `platforms/<plateforme>/pipeline-adapt.instruct.md` au fabric de chacun |

Le dossier de plateforme (`direct/<plateforme>/`) est la face publiée
de la couverture (EF-1.3) : l'agent d'une plateforme y consulte son
module — le catalogue `direct/_index.yaml` l'y sert (EF-1.4, CR-4).
Le sensible ne vit pas ici : en cas de doute, le produit naît au
miroir `-unsafe`, mêmes chemins — le privé pour seul public.

## 4. Les schémas — les clés anglaises, la prose française

Chaque produit porte son frontmatter ; les dossiers portent leurs
dates à leur `_meta.yaml`. Les entrées directes font exception à la
naissance : sans contenu type, elles prennent leurs propriétés au
premier passage. Les schémas ci-dessous sont la référence.

**L'entrée directe** — `direct/<slug>.md` ; les propriétés que le
premier passage lui donne (un dossier les porte à son `_meta.yaml`) :

```yaml
---
created: 2027-01-01           # le jour de l'insertion — la création
updated: 2027-01-01           # la dernière étude
valid-until: 2027-01-28       # l'échéance à laquelle l'entrée ne se fie plus
---
```

**L'index des entrées directes** — `direct/_index.yaml` ; la fusion
s'y consigne, comme aux captures — l'entrée, fichier ou dossier, ne se
distingue pas :

```yaml
catalog: direct
project: skills
updated: '2027-01-01'
entries:
  - slug: standard
    path: direct/standard.md
    kind: file
    merged: false           # true dès que la transformation l'a servie
  - slug: pollinations
    path: direct/pollinations/
    kind: folder
    merged: false
```

**Le compte-rendu d'une entrée directe** — `modules/processing/<slug>.md` ;
il réfère son original comme celui d'une capture
(`kortex-pipeline-processing.instruct.md`) :

```yaml
---
source: direct/standard.md     # l'entrée d'origine, au dépôt de données
updated: 2027-01-01            # le jour de la transformation
destination: data              # data — le dépôt de données ; mirror — le miroir sensible -unsafe
---
```

**Le dossier de plateforme** — `direct/<plateforme>/_meta.yaml` :

```yaml
platform: pollinations          # la plateforme du dossier
project: skills                 # le projet servi
updated: '2027-01-01'           # la dernière enquête
valid-until: '2027-01-28'       # l'échéance de confiance
entries:                        # les entrées du dossier
  - standard
catalog: direct/_index.yaml     # le catalogue qui les sert
field: platforms/pollinations/  # le terrain de l'enquête
```

**Le terrain** — `platforms/<plateforme>/_meta.yaml` :

```yaml
platform: pollinations
project: skills
updated: '2026-12-28'
valid-until: '2027-01-28'
files:
  - investigation.md
deadline-source: faute de mot du projet, le mois suffit (l'instruct du pipeline)
```

Les autres produits — la capture, la notion, le modèle, le compilé —
portent le frontmatter que leur étage prescrit à son instruct ; les
clés anglaises, la prose française.

## 5. Le nommage — la clause C-2

kebab-case ; le même slug de base tout au long de la chaîne (l'entrée
directe, la notion, le dossier du modèle) ; suffixe distinctif en cas
de collision ; sous-dossiers aplatis. La capture et le compte-rendu
d'une capture portent la date en tête — `2026-12-06-refonte-backend.md` ;
l'entrée directe porte son slug nu — `direct/standard.md` ; le dossier
du modèle porte le slug nu — `modules/models/devis-refonte-backend/`.

## 6. La fraîcheur — updated et valid-until

Le savoir vivant se date : `updated` — la dernière étude ;
`valid-until` — l'échéance à laquelle il ne se fie plus. L'entrée
directe les reçoit à son premier passage ; les dossiers de plateforme
et le terrain les portent à leur `_meta.yaml` ; la notion et le modèle
les portent à leur frontmatter. L'échéance se tranche à l'éclosion
d'une enquête : le projet la fixe à son mémo — un référentiel stable
(un corpus de fiches) peut en porter une longue — ; faute de mot,
le mois suffit. L'échéance passée, la re-enquête rejoint la pile du
pipeline, priorité haute.
