# Modèle — livrer l'animation d'une séquence de caractères (animation-python)

La compétence cartographiée : ce que l'agent fait, dit et consigne
pour servir le besoin d'une animation Python aux outils standards
seuls. Autoportante, prête à l'adaptation plateforme par plateforme —
le compilé se sert ici, il ne re-raisonne pas.

Analyses sources :
`modules/processing/2026-12-10-animation-python-pattern.md` (le
compte-rendu de la capture), `modules/notions/tandard.md` (le
standard), `modules/pollinations/animation-python.md` (la couverture
et les budgets), `modules/notions/animation-python.md` (le cahier des
charges du besoin).

## 1. Qualifier — les paramètres

L'ouverture (console, turtle ou tkinter — demandée, ou la console
faute de mot) ; la vitesse (les pas par seconde) ; la boucle
(répétition jusqu'à l'interruption ou compte fini) ; la fenêtre (sa
taille, si turtle ou tkinter). La séquence de caractères se prend
telle quelle — la figure est la matière, pas le paramètre.

## 2. Produire — le script

Un fichier Python complet, exécutable tel quel, zéro dépendance
externe. Les ouvertures en mains :

- **console** — la réécriture de ligne (retour chariot en tête,
  `flush` forcé), les séquences ANSI CSI pour le curseur et
  l'effacement, la cadence à `time.sleep` ; la sortie propre à
  l'interruption (`KeyboardInterrupt` se garde) ;
- **turtle** — `tracer(0)` puis `update()` à chaque pas (le rendu se
  contrôle), `ontimer` pour la cadence, la fenêtre à sa taille ;
- **tkinter** — le canevas (`Canvas`), l'effacement et le redessin à
  chaque pas, la cadence à la méthode `after` (jamais de boucle
  bloquante).

Les paramètres vivent en tête de script (constantes nommées) —
l'utilisateur règle sans lire le corps.

## 3. Remettre

Le script se rend au chat, complet ; les réglages demandés s'y
tiennent déjà. Le besoin qui s'écarte (autre figure, autre ouverture,
autre rythme) se ressert en une régénération — le script se rend à
nouveau, l'écart se consigne s'il revient (la capture re-étudie la
notion, EF-3.3).

## 4. Consigner

La brique au catalogue fait foi ; le repli ne se sert plus au besoin
couvert. La vitesse et l'ouverture par défaut se tranchent au mémo du
projet ; les premiers besoins servis étalonneront la grille.
