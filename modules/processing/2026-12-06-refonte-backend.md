---
source: KortexY/captures — skills-base/modules/captures/2026-12-06-refonte-backend.md
capture-date: 2026-12-06
transformed: 2026-12-28
projet: skills
destination: public — ce compte-rendu se montre : il décrit un besoin de service et l'état du catalogue, sans dialogue ni personne
forme: compte-rendu de transformation (processing) — l'original ne bouge plus au repo des entrées brutes
---

# Compte-rendu — le devis de refonte backend hors catalogue

## Le besoin tel que consigné

Un utilisateur a demandé, le 2026-12-06 (plateforme Pollinations), un
**devis pour une refonte backend** — et il a demandé explicitement de
consulter l'index des compétences pour établir ce devis. La demande
porte donc sur le catalogue lui-même : l'agent devait trouver un
module et coter le travail sur ses paliers.

## Ce qui s'est passé

Le catalogue consulté ce jour-là (`modules/_index.yaml`) ne listait
qu'un seul module actif côté Pollinations — `tandard`, le standard des
besoins (couverture EF-1 à EF-5 et budgets). **Aucun module ne
couvrait le développement logiciel, l'audit ou la refonte d'un
backend** : le devis ne pouvait pas s'établir à partir de paliers de
module. L'agent a tenu le repli honnête prescrit par le standard
(EF-2.3) : informer que le catalogue n'a pas encore cette couverture,
proposer un accompagnement *best effort* avec la boîte à outils
standard (document d'audit et de cadrage, plan de refonte,
spécification d'API, code et scripts livrés en fichiers), les
montants présentés comme estimations, et des questions de
qualification posées.

## La lacune de couverture (la matière de l'étude)

La capture révèle un trou du catalogue : la chaîne `notions →
pollinations` ne couvre que le standard du système, pas les besoins
de développement logiciel. Trois angles pour l'étude qui suivra :

1. **Un module de devis développement** : la famille des besoins
   « refonte backend / audit / migration » réclame un module dédié —
   ses paliers de qualité, sa grille de montants (les tarifs réels
   Pollinations se lisent au catalogue, cf. le module `tandard`
   révisé le même jour), ses livrables types (audit, plan,
   spécification, code).
2. **La grille de qualification** : la capture liste les précisions
   à recueillir — pile technique et langages, périmètre exact (API,
   base de données, tests, migration, infrastructure), taille et état
   de l'existant, délai, niveau de qualité attendu, budget, nature
   (réécriture, migration, restructuration), livrables après devis.
   Cette liste est le squelette des questions de qualification du
   futur module.
3. **La forme du devis** : la capture note « forme finale du devis à
   préciser » — le livrable même du devis (document ? conversation ?
   fichier ?) reste ouvert et relève du tranchage de l'auteur.

## Ce que l'étude ultérieure doit savoir

- La capture d'origine porte le frontmatter `source: pollinations`,
  date 2026-12-06 — l'application qui tournait n'y figure pas.
- Le repli s'est tenu sans invention de prix (contrainte C-3 du
  standard) : les montants sont restés des estimations explicitement
  signalées.
- La capture sous le dossier `skills-base/` désigne le projet skills
  (le nom d'avant le transfert à l'org KortexY) : la destination du
  traitement est ce dépôt-ci, `KortexY/skills-data`.
- Complément inter-sessions éventuel : une capture ultérieure qui
  complète ce besoin entrerait comme sa propre capture (EF-2.5) —
  la fusion se rejouerait ici, la chaîne redérivant les notions.
