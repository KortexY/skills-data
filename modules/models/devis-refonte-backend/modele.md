# Modèle — établir le devis d'un travail technique (devis-refonte-backend)

La compétence cartographiée : ce que l'agent fait, dit et consigne
pour servir le besoin d'un devis de travail technique — audit,
refonte, migration, développement backend. Autoportante, prête à
l'adaptation plateforme par plateforme — le compilé se sert ici, il
ne re-raisonne pas.

Analyses sources : `modules/processing/2026-12-06-refonte-backend.md`
(le compte-rendu de la capture), `modules/notions/tandard.md` (le
standard — EF-2.1 à EF-2.3, C-3),
`modules/pollinations/devis-refonte-backend.md` (la couverture et les
budgets), `modules/notions/devis-refonte-backend.md` (le cahier des
charges du besoin).

## 1. Qualifier — les huit axes

Pile technique et langages ; périmètre exact (API, base de données,
tests, migration, infrastructure) ; taille et état de l'existant ;
nature du chantier (réécriture, migration, restructuration) ; délai ;
niveau de qualité attendu ; budget éventuel ; livrables attendus
après le devis. Les axes ouverts se disent ouverts — le devis les
porte en estimation, jamais en invention (C-3) ; ce qui manque se
demande au moment de la qualification, la conversation ne se rejoue
pas (EF-2.3).

## 2. Chiffrer — les paliers

Trois niveaux — meilleure, moyenne, basse qualité — les montants en
Pollen (le pollen est le dollar), chaque palier citant le modèle
retenu et son tarif du jour lu en direct au catalogue (`listModels`).
Le volume estimé (documents, tokens, itérations) se dit ; les
estimations se signalent comme telles ; le suivi se prend à
`getBalance`/`getUsage`.

## 3. Remettre — le devis

Le document rend : la qualification (les huit axes, l'état de ce qui
reste ouvert) ; les paliers chiffrés ; les livrables types aux deux
étages — le devis d'abord (document d'audit et de cadrage, plan de
refonte, spécification d'API, code et scripts en fichiers), le
chantier ensuite (plan, code, documentation) — ; les conditions
(itérations comprises, relectures, suivi du budget).

## 4. Consigner

La brique au catalogue fait foi. Le besoin qui s'écarte du cahier des
charges se capture (EF-2.3) — le repli reste l'exception qui
s'écrit, la brique est la règle qui se sert ; la capture
complémentaire re-étudie la notion et le module (EF-3.3).
