# Kylliann Larcher

**Data & IA · Marseille.** Ce qui prend une heure, je le ramène à un clic.

Étudiant en Bachelor Data & IA à [La Plateforme_](https://laplateforme.io), alternant analyste des données d'essai chez TechnicAtome (2025 → 2027). Je construis des projets IA de bout en bout : faire travailler des agents ensemble, automatiser une production, livrer une application testée jusqu'en production.

[Portfolio](https://kylliann-larcher.students-laplateforme.io/) · [LinkedIn](https://www.linkedin.com/in/kylliann-larcher/) · [CV (PDF)](https://kylliann-larcher.students-laplateforme.io/cv/CV_Kylliann_Larcher_Data_IA.pdf) · kyllianno.larcher@gmail.com

## Projets à la une

### Brain, un second cerveau pour deux IA · IA, multi-agents · code privé

Une mémoire commune où deux agents IA, Claude Code et Codex, travaillent ensemble sur tous mes projets, avec une carte en direct pour voir tout ce qu'ils font.

- **Deux IA, deux rôles** : Claude planifie, tranche et relit ; Codex prend en charge le gros volume de code. Un plan de tâches partagé, un journal unique et des passations quand un travail s'interrompt.
- **Mémoire et compétences partagées** en Markdown : une fiche par projet, des procédures réutilisables (skills) et des outils externes branchés en ligne de commande.
- **Tout est visible** : une carte en direct, alimentée par des hooks, montre en temps réel les fichiers lus et écrits, les skills et les tâches de chaque agent, avec chronologie, bilan par demande et alertes de conflit ou d'action sensible.

`Node.js` `D3.js` `Python` `PowerShell` `Claude Code` `Codex`

### [Production vidéo automatisée](https://github.com/kylliann-larcher/archives-sombres) · IA, automatisation · open source

Des chaînes de production qui transforment un script validé en vidéo courte prête à publier sur TikTok, Instagram et YouTube Shorts.

- **Archives Sombres** : pipeline Python qui monte images animées, voix et sous-titres mot à mot en MP4 vertical 1080×1920. Plus de 20 vidéos produites et programmées.
- **Studio animé** : vidéos en HTML rendues avec HyperFrames, en français et en anglais, avec voix off, musique et export par plateforme.
- **Validation humaine** obligatoire avant chaque voix et chaque publication.

`Python` `FFmpeg` `NumPy` `Pillow` `Node.js` `HyperFrames` `Claude Code`

### [CarOutremer](https://caroutremer.com) · web, full-stack · en ligne (code privé)

Plateforme de location de voitures entre particuliers pour les 11 territoires d'Outre-mer : les propriétaires publient, les locataires cherchent sur la carte, réservent par dates et laissent un avis.

- **Réservation transactionnelle**, messagerie temps réel, notifications, favoris synchronisés, modération admin.
- **Testé à trois niveaux** : tests unitaires, règles de sécurité Firestore sur émulateurs, parcours de bout en bout Playwright.
- **Déployé** sur Firebase Hosting et Cloud Functions, mesure d'audience sans cookie.

`React 18` `TypeScript` `Vite` `Tailwind` `Firebase` `Leaflet` `Playwright`

### Atelier-IA · IA, multi-agents · code privé

Un atelier logiciel autonome : on lui donne une spécification en langage naturel, et une équipe d'agents IA spécialisés conçoit, code, teste et documente le projet.

- **Six agents** (chef de projet, analyste, architecte, développeur, reviewer, RAG) qui ne se parlent que par un bus de messages pub/sub.
- **API FastAPI** avec streaming WebSocket des réponses, mémoire et recherche documentaire vectorielle.
- **Indépendant du fournisseur** de LLM grâce à LiteLLM.

`Python` `FastAPI` `asyncio` `Redis` `LiteLLM` `RAG`

## Labo : projets d'école

Projets réalisés à La Plateforme_, du plus récent au plus ancien. Les projets d'équipe sont des forks des dépôts communs.

| Projet | Ce qu'il fait | Stack | Cadre |
|---|---|---|---|
| [Apartment Hunter](https://github.com/kylliann-larcher/apartment-hunter) | Estime le prix d'une maison de Seattle sur 21 613 ventes réelles. Le meilleur modèle, un gradient boosting, se trompe d'environ 13 % ; une application Flask donne l'estimation en un clic | Python, scikit-learn, Flask | En équipe |
| [Le marchand ambulant](https://github.com/kylliann-larcher/travelling-merchant) | Voyageur de commerce sur 20 villes françaises. Christofides trouve 3 446 km, à 9 % de l'optimum ; l'algorithme génétique atteint l'optimum, 3 157 km | Python, optimisation | En équipe |
| [Eye of Emergency](https://github.com/kylliann-larcher/eye-of-emergency) | NLP : distingue les tweets qui signalent une vraie catastrophe de ceux qui emploient les mêmes mots au sens figuré. 82 % bien classés sur 7 613 tweets | Python, NLP | En équipe |
| [Customer Personality Analysis](https://github.com/kylliann-larcher/customer-personality-analysis) | Segmentation de 2 208 clients en 4 profils marketing : trois algorithmes comparés, K-Means codé à la main | Python, scikit-learn | En équipe |
| [Risque cardio-vasculaire](https://github.com/kylliann-larcher/cardio-vasc-risks) | Régression logistique sur 70 000 patients, codée à la main puis avec scikit-learn | Python, NumPy | En équipe |
| [Dazzle Dash](https://github.com/kylliann-larcher/dazzle-dash) | Application Dash de plusieurs pages pour un directeur marketing : espérance de vie (OMS), échanges alimentaires et retards de vols racontés en tableaux de bord | Python, Dash, Plotly | En équipe |
| [Amazing Mazes](https://github.com/kylliann-larcher/amazing-mazes) | Génère (DFS, Kruskal) et résout (DFS, A*) des labyrinthes, puis compare les algorithmes : temps, mémoire, optimalité, limites de la récursion | Python, pytest | Seul |
| [Dr Death](https://github.com/kylliann-larcher/dr-death) | Enquête Power BI sur l'affaire Harold Shipman : 215 victimes analysées. Ses heures de décès déclarées se concentrent en milieu d'après-midi, bien plus que chez les autres médecins | Power BI | En équipe |
| [Auto Sokoban](https://github.com/kylliann-larcher/auto-sokoban) | Résout seul les niveaux de Sokoban en explorant l'espace des états (BFS, DFS, A*), solution affichée coup par coup | Python | En équipe |
| [Budget Buddy](https://github.com/kylliann-larcher/Budget_buddy) | Gestion de comptes avec interface graphique : dépôts, retraits, virements, authentification, graphique du solde. MySQL, architecture MVC | Python, MySQL, Tkinter | Seul |

**Autres projets d'école** : [Le miel et les abeilles](https://github.com/kylliann-larcher/miel-abeilles) (algorithme génétique : tournoi, croisement OX, mutation, élitisme) · [Zeno Paradoxes](https://github.com/kylliann-larcher/zeno-paradoxes) (3 simulations Pygame) · [Bank Marketing](https://github.com/kylliann-larcher/bank-marketing) (classification avec PyCaret) · [Bac France Dashboard](https://github.com/kylliann-larcher/bac-france-dashboard) (R, Shiny) · [Iris en R](https://github.com/kylliann-larcher/iris-r) · [Lingua Franca](https://github.com/kylliann-larcher/lingua-franca) (traduction, Flask) · [Netflix Insights](https://github.com/kylliann-larcher/netflix-insights) · [Sorting Visualizer](https://github.com/kylliann-larcher/sorting-algorithms) · [Sudoku Solver](https://github.com/kylliann-larcher/Sudoku-solver) · [Tours de Hanoï](https://github.com/kylliann-larcher/hanoi-tower) · [Typing Game](https://github.com/kylliann-larcher/typing-game)

## Compétences

- **Data & ML** : Python, Pandas, NumPy, SciPy, scikit-learn, PyTorch, Jupyter, R
- **IA appliquée** : évaluation de modèles, RAG, juge LLM, systèmes multi-agents, FastAPI, LiteLLM
- **Visualisation** : Matplotlib, Plotly, Dash, Power BI, traitement du signal
- **Web** : TypeScript, React, Vite, Tailwind CSS, Firebase, Node.js
- **Qualité & outillage** : pytest, Vitest, Playwright, GitHub Actions, Git, SQL / MySQL, Linux, Docker (bases)

## Parcours

- **2025 → 2027** · Alternant analyste & traitement des données d'essai, TechnicAtome
- **2024 → 2027** · Bachelor IT, spécialité Data & IA, La Plateforme_ (Marseille)
