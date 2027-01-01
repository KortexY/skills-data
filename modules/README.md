# modules — la structure du dossier : l'exemple d'un modèle de savoir

Ce document consigne la structure du dossier `modules/` — l'exemple
complet d'un modèle de savoir, de la capture au modèle. Il est la
référence du dépôt pour la structure : ce qui vit où, sous quel nom,
avec quelles clés ; toute évolution de la structure s'y consigne. La
doctrine vit aux instructs du pipeline (kortex-pipeline.instruct.md et
les instructs d'étage, par l'index du store) ; le standard de
référence du système vit à `notions/tandard.md` ; le catalogue
`_index.yaml` demeure le point d'entrée unique. Les clés des YAML
sont anglaises — la convention machine ; la prose est française — la
maison.

Le modèle de savoir ne se confond pas avec le modèle IA : celui-ci est
la connaissance organisée — l'étude scrupuleuse d'un sujet, le
fichier fini qui se suffit —, né du pipeline (la transformation, la
notion, la modélisation) ; le modèle IA, lui, vit à sa plateforme — le
compilé seul lui est destiné, comme à l'agent.

## 1. L'exemple — le modèle de savoir « devis-refonte-backend »

L'exemple suit un savoir réel : le devis d'une refonte backend, né
d'une capture du 2026-12-06. La chaîne en six étages le sert ainsi
(les produits de l'exemple naquirent au passage du 2026-12-29, puis
s'effacèrent à la remise du 2027-01-01 — la matière fraîche attend le
prochain passage ; le dossier vit aujourd'hui au strict minimum : le
catalogue, le standard de référence, le terrain) :

```
modules/
├── _index.yaml                                ← le catalogue — le point d'entrée unique
├── notions/
│   ├── tandard.md                             ← le standard de référence (la première chaîne — le gouvernail du dépôt)
│   └── devis-refonte-backend.md               ← la notion — le questionnement du sujet
├── processing/
│   └── 2026-12-06-refonte-backend.md          ← le compte-rendu — la capture interprétée, prête à l'étude
├── models/
│   └── devis-refonte-backend/
│       ├── recherche.md                       ← l'étude — les pièces, les sources, les notes
│       └── modele.md                          ← le modèle de savoir — la connaissance organisée, le fichier fini
└── pollinations/                              ← le dossier de plateforme — l'agent y consulte ses modules
    ├── _meta.yaml                             ← les dates du dossier de plateforme
    ├── tandard.md                             ← le module standard — la couverture EF-1 à EF-5 et les budgets
    └── devis-refonte-backend.md               ← le module plateforme — la couverture du besoin et les budgets

platforms/
└── pollinations/                              ← le terrain — l'enquête de la plateforme (hors de modules/)
    ├── _meta.yaml                             ← les dates du terrain
    └── investigation.md                       ← l'étude vive — canaux, sondes, citations
```

La capture, elle, ne vit pas ici : le dépôt des entrées brutes
(privé) la garde — `skills/modules/captures/2026-12-06-refonte-backend.md`.
Le compilé non plus : il naît au repo officiel de l'agent et du
modèle IA — `modules/compiled/pollinations/` —, jamais au dépôt de
données.

## 2. Les six étages — où chaque produit vit

| L'étage | Le produit | L'adresse |
|---|---|---|
| 1. l'enquête | la capture | `skills/modules/captures/` au dépôt des entrées brutes (privé) |
| 1. l'enquête | le terrain | `platforms/<plateforme>/` du dépôt de données |
| 2. la transformation | le compte-rendu | `modules/processing/` |
| 3. la notion | le questionnement | `modules/notions/` |
| 4. la modélisation | le modèle de savoir | `modules/models/<slug>/` — la recherche et le modèle |
| 5. l'adaptation | le compilé | `modules/compiled/<plateforme>/` au repo officiel de l'agent et du modèle IA |
| 6. les adaptations propres | le prompt d'étage | `platforms/<plateforme>/pipeline-adapt.instruct.md` au fabric de chacun |

Le module plateforme (`modules/<plateforme>/<slug>.md`) est la face
publiée de la chaîne (EF-1.3) : l'agent d'une plateforme y consulte
ses modules — le catalogue l'y sert (EF-1.4, CR-4). Le sensible ne vit
pas ici : en cas de doute, le produit naît au miroir `-unsafe`, mêmes
chemins — le privé pour seul public.

## 3. Les schémas — les clés anglaises, la prose française

Chaque produit porte son frontmatter ; les dossiers portent leurs
dates à leur `_meta.yaml`. Les schémas ci-dessous sont la référence —
un fichier vivant qui porte encore les clés françaises de la
première chaîne se traduit au passage qui le reprend.

**La capture** — `skills/modules/captures/<date>-<slug>.md`, au dépôt
des entrées brutes :

```yaml
---
source: pollinations        # la plateforme où la capture est née
app: <id>                   # l'application qui tournait, si connue
date: 2026-12-06            # le jour de la capture
---
```

**L'index des captures** — `_index.yaml` du dossier des captures ; la
fusion s'y consigne, jamais à la capture — elle ne bouge pas :

```yaml
catalog: captures
project: skills
updated: '2027-01-01'
entries:
  - file: 2026-12-06-refonte-backend.md
    date: '2026-12-06'
    source: pollinations
    merged: false           # true dès que la transformation l'a servie
```

**Le compte-rendu** — `modules/processing/<date>-<slug>.md` :

```yaml
---
source: skills/modules/captures/2026-12-06-refonte-backend.md   # la capture d'origine
capture-date: 2026-12-06    # le jour de la capture
updated: 2026-12-29         # le jour de la transformation
destination: data           # data — le dépôt de données ; mirror — le miroir sensible -unsafe
---
```

**La notion** — `modules/notions/<slug>.md` :

```yaml
---
source:                     # les captures dont la notion naît
  - skills/modules/captures/2026-12-06-refonte-backend.md
analyses: modules/processing/2026-12-06-refonte-backend.md   # les analyses sources
updated: 2026-12-29         # la dernière interrogation
valid-until: 2027-01-28     # l'échéance à laquelle la notion ne se fie plus
---
```

**Le modèle de savoir** — `modules/models/<slug>/modele.md` (la
recherche, `recherche.md`, est la matière du dossier — elle ne porte
pas de frontmatter) :

```yaml
---
notion: modules/notions/devis-refonte-backend.md    # la notion qui gouverne le modèle
analyses:                                          # les analyses sources
  - modules/processing/2026-12-06-refonte-backend.md
updated: 2026-12-29         # la dernière étude
valid-until: 2027-01-28     # l'échéance à laquelle le modèle ne se fie plus
---
```

**Le module plateforme** — `modules/<plateforme>/<slug>.md` :

```yaml
---
source: modules/notions/devis-refonte-backend.md   # la notion couverte
updated: 2026-12-29         # la dernière étude
revision: 2026-12-29 — la brique naît de la capture (CR-1) ; les tarifs cités se relisent en direct au catalogue au moment du devis
---
```

**Le dossier de plateforme** — `modules/<plateforme>/_meta.yaml` :

```yaml
platform: pollinations          # la plateforme du dossier
project: skills                 # le projet servi
updated: '2027-01-01'           # la dernière enquête
valid-until: '2027-01-28'       # l'échéance de confiance
modules:                        # les modules du dossier
  - tandard
catalog: modules/_index.yaml    # le catalogue qui les sert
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

**Le compilé** — `modules/compiled/<plateforme>/<slug>.md`, au repo
officiel :

```yaml
---
model: modules/models/devis-refonte-backend/modele.md   # le modèle traduit
platform: pollinations                                  # la plateforme de destination
updated: 2026-12-29                                     # le jour de l'adaptation
---
```

**Le catalogue** — `modules/_index.yaml`, le point d'entrée (le
schéma complet vit au fichier) :

```yaml
catalog: modules
repo: KortexY/skills-data
generated: '2027-01-01'
count: 1
platforms:
  pollinations:
    - slug: tandard
      path: modules/pollinations/tandard.md
      chain: modules/notions/tandard.md
      # … name, covers, updated, valid-until, status, tag
```

## 4. Le nommage — la clause C-2

kebab-case ; le même slug de base tout au long de la chaîne (la
notion, le module plateforme, le dossier du modèle) ; suffixe
distinctif en cas de collision ; sous-dossiers aplatis. La capture et
le compte-rendu portent la date en tête —
`2026-12-06-refonte-backend.md` ; le dossier du modèle porte le slug
nu — `modules/models/devis-refonte-backend/`.

## 5. La fraîcheur — updated et valid-until

Le savoir vivant se date : `updated` — la dernière étude ;
`valid-until` — l'échéance à laquelle il ne se fie plus. La notion et
le modèle portent les deux à leur frontmatter ; les dossiers de
plateforme et le terrain les portent à leur `_meta.yaml` ; le
catalogue les porte aussi. L'échéance se tranche à l'éclosion d'une
enquête : le projet la fixe à son mémo ; faute de mot, le mois
suffit. L'échéance passée, la re-enquête rejoint la pile du pipeline,
priorité haute.
