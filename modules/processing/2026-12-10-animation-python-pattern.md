---
source: skills/modules/captures/2026-12-10-animation-python-pattern.md (dépôt des entrées brutes, KortexY/captures)
date-capture: 2026-12-10
mis-à-jour: 2026-12-29
destination: public — le compte-rendu décrit la mécanique du besoin, aucune parole d'utilisateur ne s'y cite
---

# Compte-rendu — l'animation d'une séquence de caractères en Python (capture du 2026-12-10)

## Le besoin exprimé

Créer une animation Python qui affiche la séquence de caractères
fournie — une figure ASCII rendue vivante, l'animation visuelle de la
figure.

## Les contraintes

Les outils standards de Python seuls — aucune bibliothèque externe ne
sert le besoin.

## Le livrable attendu

Un script Python qui affiche ou anime la figure de manière répétitive.

## Les ouvertures stdlib (l'étude de l'étage)

Trois familles d'outils standards animent en Python :

1. **la console** — la réécriture de ligne (retour chariot, curseur en
   tête de ligne), les séquences ANSI CSI (position du curseur,
   effacement d'écran), la cadence à `time.sleep` ; la plus portable,
   la plus sobre ;
2. **turtle** — le dessin piloté, `tracer` et `update` pour le rendu
   pas à pas, `ontimer` pour la cadence ; le graphique natif, fenêtre
   à soi ;
3. **tkinter** — le canevas rafraîchi (`Canvas`, méthode `after`),
   le contrôle plein de la fenêtre ; le plus riche, le plus verbeux.

La capture hésitait entre console et turtle — le choix de l'ouverture
fait partie des paramètres à qualifier avec le besoin.

## À préciser (consigné tel quel à la capture)

vitesse d'animation ; choix de l'outil (turtle ou console) ; taille de
la fenêtre si turtle.
