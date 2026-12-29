# Recherche — le modèle « animation-python »

Les pièces de l'étude — ce qui a servi la naissance du modèle. Le
modèle fini vit à `modele.md` ; le dossier se referme sur les deux.

## 1. La matière

- la capture :
  `skills/modules/captures/2026-12-10-animation-python-pattern.md`
  (dépôt des entrées brutes) — animer une séquence de caractères
  fournie, les outils standards seuls, le script répétitif attendu ;
- l'analyse :
  `modules/processing/2026-12-10-animation-python-pattern.md` — le
  compte-rendu, les trois ouvertures stdlib, les paramètres à
  préciser ;
- le standard : `modules/notions/tandard.md` — EF-2.1 à EF-2.3, C-2
  (le nommage), C-3 (aucune invention), CR-1 (la capture produit sa
  notion à l'exécution suivante de la chaîne) ;
- le module tandard : `modules/pollinations/tandard.md` — la méthode
  des budgets, les outils MCP du jour ;
- le terrain : `platforms/pollinations/investigation.md` (enquête du
  2026-12-28) — les tarifs relevés qui fondent les ordres de grandeur.

## 2. Les questions de l'étude

- **que couvre la brique ?** La naissance du script : la figure
  fournie devient animation — l'ouverture choisie (console, turtle,
  tkinter), la vitesse, la boucle, la fenêtre. L'exécution vit chez
  l'utilisateur (Python local) ; Pollinations couvre la génération,
  pas l'exécution.
- **les trois ouvertures ?** L'étude de l'étage (au compte-rendu) les
  porte : la console (réécriture de ligne, ANSI CSI, `time.sleep`) —
  la plus portable ; turtle (`tracer`/`update`, `ontimer`) — le
  graphique natif ; tkinter (`Canvas`, `after`) — le plus riche. La
  capture hésitait entre console et turtle : la brique sert
  l'ouverture demandée, la console faute de mot.
- **pourquoi une brique et non le repli ?** Le besoin est réel,
  réclamé, contraint (stdlib seule) — CR-1 : la notion naît à cette
  exécution, son fichier plateforme avec (CR-2). Aucun critère
  d'éclosion différée ne tient contre le standard.
- **le coût ?** Le script est petit — le coût tient aux itérations,
  non au volume ; l'arithmétique du relevé du jour le borne (un
  script de 6 000 tokens de completion : ≈ 0.002 pollen à
  `gpt-6-luna`).

## 3. La décision

La brique naît en deux files — la notion
(`modules/notions/animation-python.md`) et le module
(`modules/pollinations/animation-python.md`) —, le catalogue gagne
l'entrée. Le présent dossier tient l'étude et la compétence : comment
l'agent sert le besoin, de la qualification au script remis.

## 4. Ce qui reste ouvert

les vitesses types (la grille se règlera aux premiers besoins
servis) ; l'ouverture par défaut (console faute de mot — la question
remonte au mémo du projet) ; les figures types (la capture porte une
figure ASCII — d'autres matières viendront avec leurs captures, la
notion s'enrichira, EF-3.3).
