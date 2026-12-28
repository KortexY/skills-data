---
mis-à-jour: 2026-12-28
références:
  - KortexY/skills-data — modules/processing/2026-12-06-refonte-backend.md
  - KortexY/skills-data — modules/processing/2026-12-10-animation-python-pattern.md
  - KortexY/skills-data — modules/notions/tandard.md (EF-2.3, EF-5.2, C-3, EF-2.5)
  - KortexY/skills-data — modules/pollinations/tandard.md (le budget du jour)
  - KortexY/skills-data — platforms/pollinations/investigation.md (la re-enquête du 2026-12-28)
destinations-possibles: public — le modèle organise la conduite de service, sans dialogue ni personne
---

# Le modèle — devis hors module : le repli qui apprend

Un besoin arrive qui ne se trouve pas au catalogue : le modèle ici
organise ce que l'agent sait faire, dit et consigne dans ce cas —
la doctrine du standard (EF-2.3, EF-5.2), transformée en conduite
complète par les deux premières captures du projet.

## 1. La doctrine du repli

Le standard la fixe et elle ne se discute pas :

- **Module trouvé** — réunir les informations (titre, taille, style,
  public, contraintes), proposer un montant, ou plusieurs au choix,
  selon les niveaux de qualité du module.
- **Module introuvable** — trois gestes simultanés :
  1. **Dire** : « je suis toujours en train d'évoluer à force
     d'apprendre » — la couverture manque, pas la volonté ;
  2. **Faire de son mieux** : répondre au besoin avec le module
     standard (`tandard`) — accompagnement *best effort*, boîte à
     outils de la plateforme ;
  3. **Consigner** : la capture scrupuleuse au repo des entrées
     brutes — le besoin tel qu'exprimé, le contexte, les contraintes,
     le livrable attendu, ce qui reste à préciser. Les explications
     se recueillent subtilement, à la qualification et au repli :
     la conversation ne se rejoue pas.

## 2. La grille de qualification — recueillir pour apprendre

La capture ne vaut que par ce qu'elle retient. Deux familles de
besoins ont déjà traversé le repli, chacune sa grille :

**Besoins de développement logiciel** (devis, refonte, audit — la
capture du 2026-12-06) :
- la pile technique et les langages ;
- le périmètre exact — API, base de données, tests, migration,
  infrastructure ;
- la taille et l'état de l'existant ;
- le délai, le niveau de qualité attendu, le budget éventuel ;
- la nature du travail — réécriture, migration, restructuration ;
- les livrables attendus après le devis — plan, code, documentation,
  et la forme même du devis (à trancher par l'auteur).

**Besoins de production technique ad hoc** (animation, visualisation,
outillage — la capture du 2026-12-10) :
- l'outil imposé ou préféré — bibliothèque standard seule, framework
  permis ;
- l'environnement d'exécution — console, fenêtre, navigateur ;
- les paramètres d'usage — vitesse, taille, fréquence.

La règle : la grille se pose **au moment de la qualification**, pas
après le repli — une capture riche épargne à l'étude un retour à
l'utilisateur qui ne viendra pas.

## 3. Le couplage au budget réel

Le repli propose des montants, jamais une invention :

- le pollen est le dollar — le ratio est confirmé aux docs
  Pollinations du jour ;
- les tarifs par modèle se lisent **en direct au catalogue public**
  (le champ `pricing` de `/v1/models` et `/image/models`) — le devis
  cite le modèle retenu et son tarif du jour ;
- les montants restent **des estimations explicitement signalées**
  (contrainte C-3 : aucune invention de prix) ;
- les trois niveaux de qualité du module `tandard` (Quest/gratuit,
  moyenne, meilleure) servent de paliers par défaut ;
- l'image exige une clé au jour — un devis qui la porte le dit.

## 4. Les livrables types du repli

Le *best effort* ne s'improvise pas — la boîte à outils standard
livre :

- **Besoin de développement** : document d'audit et de cadrage, plan
  de refonte, spécification d'API, code et scripts livrés en
  fichiers ;
- **Besoin de production technique** : le script ou le livrable
  demandé, avec la notice d'exécution (l'environnement, les
  commandes) ;
- **Toujours** : le rappel honnête de la couverture manquante et la
  promesse de capture — l'apprentissage se voit.

## 5. L'éclosion d'un module

Le repli n'est pas une destination : c'est un sas. Deux captures
signalent le même trou de couverture (développement logiciel,
production technique) — l'étude qui suit ce modèle peut faire naître :

- un **module de devis développement** (paliers, grille de
  qualification, livrables types, montants couplés au tarif réel) ;
- un **module de production à la bibliothèque standard** (recettes
  ANSI/turtle, grille d'usage, limites).

Le critère d'éclosion : la famille de besoins **revient** — une
capture complémentaire (EF-2.5) confirme la récurrence, la chaîne
redérive (EF-3.3), le module naît au `modules/pollinations/` et le
catalogue l'indexe. Un seul passage de repli ne fait pas un module ;
la répétition le fait.

## 6. Les gardes

- la capture ne bouge plus : créée, elle attend le processing — ce
  modèle cite, il ne modifie pas ;
- le débat sur le traitement lui-même (sensibilité, forme) remonte à
  l'auteur via le chat : la capture douteuse ne se traite pas ;
- le modèle se date : une capture nouvelle qui complète ses sources
  relance son étude — l'échéance du dossier se lit au terrain
  (`platforms/pollinations/_meta.yaml`) tant que le modèle n'a pas
  la sienne propre.
