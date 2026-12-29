---
source: capture 2026-12-10 — skills/modules/captures/2026-12-10-animation-python-pattern.md (dépôt des entrées brutes, KortexY/captures)
analyses: modules/processing/2026-12-10-animation-python-pattern.md
mis-à-jour: 2026-12-29
---

# Notion — l'animation d'une séquence de caractères en Python

## Le besoin

Animer une séquence de caractères fournie — une figure ASCII rendue
vivante — en Python, aux outils standards seuls : aucune bibliothèque
externe ne sert le besoin.

## Les exigences du besoin servi

- **le script livré** : un fichier Python complet, exécutable tel
  quel, qui affiche ou anime la figure de manière répétitive ;
- **l'ouverture choisie et dite** : la console (réécriture de ligne,
  séquences ANSI, `time.sleep`), turtle (`tracer`/`update`,
  `ontimer`), ou tkinter (canevas, `after`) — le choix se qualifie
  avec le besoin, les trois se valent selon le rendu voulu ;
- **les paramètres réglables** : la vitesse d'animation, la boucle
  (répétition), la taille de la fenêtre (si turtle ou tkinter) ;
- **la contrainte tenue** : zéro dépendance externe — le script ne
  mobilise que la bibliothèque standard de Python.

## Le critère de réussite

Le besoin revient : l'agent trouve la brique au catalogue, qualifie
l'ouverture et la vitesse, livre le script en une passe — la figure
s'anime chez l'utilisateur, sans installation.

## À préciser

les vitesses types (la grille se règlera aux premiers besoins
servis) ; l'ouverture par défaut (la capture hésitait entre console et
turtle — la brique sert l'ouverture demandée, la console faute de
mot).
