# Kylliann Larcher

**Data & IA · Marseille.** L'IA est en train de tout changer. Je compte bien en faire partie.

Étudiant en Bachelor Data & IA à La Plateforme_, alternant analyste des données d'essai chez TechnicAtome (2025 → 2027). J'aime les projets où l'on mesure : évaluer un modèle, comparer des algorithmes, tester une application jusqu'en production.

[Portfolio](https://portefolio-weld-six.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/kylliann-larcher/) · [CV (PDF)](https://portefolio-weld-six.vercel.app/cv/CV_Kylliann_Larcher_Data_IA.pdf) · kylliann.larcher@laplateforme.io

## Projets à la une

Quatre projets qui couvrent ce que je sais faire : faire travailler des IA ensemble, automatiser, orchestrer, et livrer une application complète.

### Brain, un second cerveau pour deux IA · IA, multi-agents · code privé

Une mémoire commune où deux agents IA, Claude Code et Codex, travaillent ensemble sur tous mes projets, avec une carte en direct pour voir tout ce qu'ils font.

- Deux IA, deux rôles : Claude planifie, tranche et relit ; Codex prend en charge le gros volume de code. Un plan de tâche partagé, un journal unique et des passations quand un travail s'interrompt.
- Mémoire et compétences partagées en Markdown : une fiche par projet, des procédures réutilisables (skills) et des outils externes branchés par ligne de commande.
- Tout est visible : une carte en direct, alimentée par des hooks, montre en temps réel les fichiers lus et écrits, les skills et les tâches de chaque agent, avec chronologie, bilan par demande et alertes de conflit ou d'action sensible.

`Node.js` `D3.js` `Python` `PowerShell` `Claude Code` `Codex`

### [Production vidéo automatisée](https://github.com/kylliann-larcher/archives-sombres) · IA, automatisation · open source

Des chaînes de production qui transforment un script validé en vidéo courte prête à publier, pour TikTok, Instagram et YouTube Shorts.

- Archives Sombres : pipeline Python de montage (images, voix, sous-titres animés) en MP4 vertical 1080×1920, programmation des publications.
- Studio animé : vidéos en HTML rendues avec HyperFrames, en français et en anglais, avec voix off locale, musique et export par plateforme.
- Validation humaine obligatoire avant chaque voix et chaque publication.

`Python` `FFmpeg` `Node.js` `HyperFrames` `Claude Code`

### [CarOutremer](https://caroutremer.com) · web, full-stack · en ligne (code privé)

Plateforme de location de voitures entre particuliers pour les 11 territoires d'Outre-mer : les propriétaires publient, les locataires cherchent sur la carte, réservent par dates et laissent un avis.

- Réservation transactionnelle, messagerie temps réel, notifications, favoris synchronisés, modération admin.
- Testé à trois niveaux : tests unitaires, règles de sécurité Firestore sur émulateurs, parcours de bout en bout Playwright.
- Déployé sur Firebase Hosting et Cloud Functions, mesure d'audience sans cookie.

`React 18` `TypeScript` `Vite` `Tailwind` `Firebase` `Leaflet` `Playwright`

### Atelier-IA · IA, multi-agents · code privé

Un atelier logiciel autonome : on lui donne une spécification en langage naturel, et une équipe d'agents IA spécialisés conçoit, code, teste et documente le projet.

- Six agents (chef de projet, analyste, architecte, développeur, reviewer, RAG) qui ne se parlent que par un bus de messages pub/sub.
- API FastAPI avec streaming WebSocket des réponses, mémoire et recherche documentaire vectorielle.
- Indépendant du fournisseur de LLM grâce à LiteLLM.

`Python` `FastAPI` `asyncio` `Redis` `LiteLLM` `RAG`

## Labo : projets d'école

Projets réalisés à La Plateforme_, seul ou en équipe, du plus récent au plus ancien. La plupart des projets d'équipe sont des forks des dépôts communs.

| Projet | Ce qu'il fait | Stack | Cadre |
|---|---|---|---|
| [Apartment Hunter](https://github.com/kylliann-larcher/apartment-hunter) | Estime le prix d'une maison à Seattle sur 21 613 ventes ; gradient boosting à ~13 % d'erreur, application Flask | Python, scikit-learn, Flask | En équipe |
| [Une vie de fourmi](https://github.com/kylliann-larcher/uneviedefourmi) | Algorithmes de graphes pour organiser les déplacements de fourmis | Graphes | En équipe |
| [Le marchand ambulant](https://github.com/kylliann-larcher/travelling-merchant) | Voyageur de commerce sur 20 villes : Christofides contre algorithme génétique | Python, optimisation | En équipe |
| [Eye of Emergency](https://github.com/kylliann-larcher/eye-of-emergency) | NLP : distingue les tweets de vraie catastrophe des emplois figurés, 82 % bien classés | Python, NLP | En équipe |
| [Customer Personality Analysis](https://github.com/kylliann-larcher/customer-personality-analysis) | Segmentation de 2 208 clients en 4 profils, K-Means codé à la main | Python, scikit-learn | En équipe |
| [Risque cardio-vasculaire](https://github.com/kylliann-larcher/cardio-vasc-risks) | Régression logistique sur 70 000 patients, codée à la main puis avec scikit-learn | Python, NumPy | En équipe |
| [New Car](https://github.com/kylliann-larcher/new-car) | Modèle prédictif du prix d'une future voiture fictive | Machine learning | En équipe |
| [Dazzle Dash](https://github.com/kylliann-larcher/dazzle-dash) | Data storytelling dans un tableau de bord interactif | Python, Dash, Plotly | En équipe |
| [Le miel et les abeilles](https://github.com/kylliann-larcher/miel-abeilles) | Algorithme génétique : une colonie d'abeilles optimise son trajet entre des fleurs | Python | Seul |
| [Amazing Mazes](https://github.com/kylliann-larcher/amazing-mazes) | Génère (DFS, Kruskal) et résout (DFS, A*) des labyrinthes, benchmark des algorithmes | Python, pytest | Seul |
| [Zeno Paradoxes](https://github.com/kylliann-larcher/zeno-paradoxes) | Simulation des paradoxes de Zénon : séries convergentes et limites | Python | En équipe |
| [Bank Marketing](https://github.com/kylliann-larcher/bank-marketing) | Prédit la souscription d'un dépôt à terme, comparaison de modèles avec PyCaret | Python, PyCaret | En équipe |
| [Auto Sokoban](https://github.com/kylliann-larcher/auto-sokoban) | Résolution automatique de Sokoban (BFS, DFS, A*) | Python | En équipe |
| [Bac France Dashboard](https://github.com/kylliann-larcher/bac-france-dashboard) | Résultats du bac 2021–2024 par filière et académie | R, Shiny, ggplot2 | En équipe |
| [Iris en R](https://github.com/kylliann-larcher/iris-r) | Analyse statistique du jeu de données Iris | R | En équipe |
| [Pals Analysis](https://github.com/kylliann-larcher/pals-analysis) | Analyse et visualisation des données de Palworld | Python | En équipe |
| [Lingua Franca](https://github.com/kylliann-larcher/lingua-franca) | Outil de traduction de texte via le service de Google | Python, API | En équipe |
| [Dr Death](https://github.com/kylliann-larcher/dr-death) | Visualisation de données autour de l'affaire Harold Shipman | Data viz | En équipe |
| [Netflix Insights](https://github.com/kylliann-larcher/netflix-insights) | Analyse exploratoire du catalogue Netflix | Python, Pandas | En équipe |
| [Sorting Visualizer](https://github.com/kylliann-larcher/sorting-algorithms) | Six algorithmes de tri animés pas à pas | Python, Pygame | En équipe |
| [Sudoku Solver](https://github.com/kylliann-larcher/Sudoku-solver) | Force brute et backtracking comparés, en POO | Python, Pygame | Seul |
| [Budget Buddy](https://github.com/kylliann-larcher/Budget_buddy) | Gestion de comptes avec interface graphique, architecture MVC | Python, MySQL, Tkinter | Seul |
| [Typing Game](https://github.com/kylliann-larcher/typing-game) | Jeu de frappe : vitesse, précision, meilleurs scores | Python, Pygame | En équipe |

## Compétences

- **Data & ML** : Python, Pandas, NumPy, SciPy, scikit-learn, PyTorch, Jupyter, R
- **IA appliquée** : évaluation de modèles, RAG, juge LLM, systèmes multi-agents, FastAPI, LiteLLM
- **Visualisation** : Matplotlib, Plotly, Dash, traitement du signal
- **Web** : TypeScript, React, Vite, Tailwind CSS, Firebase, Node.js
- **Qualité & outillage** : pytest, Vitest, Playwright, GitHub Actions, Git, SQL / MySQL, Linux, Docker (bases)

## Parcours

- **2025 → 2027** · Alternant analyste & traitement des données d'essai, TechnicAtome
- **2024 → 2027** · Bachelor IT, spécialité Data & IA, La Plateforme_ (Marseille)
