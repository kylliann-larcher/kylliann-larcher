# Kylliann Larcher

**Data & IA · Marseille.** L'IA est en train de tout changer. Je compte bien en faire partie.

Étudiant en Bachelor Data & IA à La Plateforme_, alternant analyste des données d'essai chez TechnicAtome (2025 → 2027). J'aime les projets où l'on mesure : évaluer un modèle, comparer des algorithmes, tester une application jusqu'en production.

[Portfolio](https://portefolio-weld-six.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/kylliann-larcher/) · [CV (PDF)](https://portefolio-weld-six.vercel.app/cv/CV_Kylliann_Larcher_Data_IA.pdf) · kylliann.larcher@laplateforme.io

## Projets à la une

Quatre projets qui couvrent ce que je sais faire : évaluer de l'IA, l'orchestrer, la mettre dans un produit, et livrer une application complète.

### [ai-eval-lab](https://github.com/kylliann-larcher/ai-eval-lab) · IA, évaluation · open source

Évaluer un modèle d'IA, c'est souvent là que tout coince. Deux pièges démontrés avec du code qui tourne en quelques secondes, sans GPU ni clé API.

- Le piège de l'accuracy sur des anomalies rares (1 %) : trois modèles à 98–99,6 % d'accuracy, mais un rappel qui va de 0 % à 83 %.
- L'évaluation d'un RAG : recall@k, MRR, régressions question par question entre deux versions.
- Un juge automatique calibré sur des annotations manuelles (kappa de Cohen 0,83), avec juge LLM optionnel.

`Python` `scikit-learn` `pytest` `GitHub Actions` `RAG`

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

## En ce moment

Je publie sur LinkedIn une série sur les goulots d'étranglement de l'IA, ce qui bloque un projet entre le prototype et la production. Chaque épisode s'accompagne de code publié ici.

| Épisode | Statut |
|---|---|
| Évaluation · [ai-eval-lab](https://github.com/kylliann-larcher/ai-eval-lab) | Publié |
| Données | À venir |
| Coût et latence | À venir |
| Intégration | À venir |

## Labo

Projets réalisés à La Plateforme_, seul ou en équipe, du plus récent au plus ancien.

| Projet | Ce qu'il fait | Stack |
|---|---|---|
| [Apartment Hunter](https://github.com/axel-achart/apartment-hunter) | Estime le prix d'une maison à Seattle sur 21 613 ventes ; gradient boosting à ~13 % d'erreur, application Flask | Python, scikit-learn, Flask |
| [Une vie de fourmi](https://github.com/axel-achart/uneviedefourmi) | Algorithmes de graphes pour organiser les déplacements de fourmis | Graphes |
| [Le marchand ambulant](https://github.com/axel-achart/travelling-merchant) | Voyageur de commerce sur 20 villes : Christofides contre algorithme génétique | Python, optimisation |
| [Eye of Emergency](https://github.com/axel-achart/eye-of-emergency) | NLP : distingue les tweets de vraie catastrophe des emplois figurés, 82 % bien classés | Python, NLP |
| [Customer Personality Analysis](https://github.com/axel-achart/customer-personality-analysis) | Segmentation de 2 208 clients en 4 profils, K-Means codé à la main | Python, scikit-learn |
| [Risque cardio-vasculaire](https://github.com/axel-achart/cardio-vasc-risks) | Régression logistique sur 70 000 patients, codée à la main puis avec scikit-learn | Python, NumPy |
| [New Car](https://github.com/axel-achart/new-car) | Modèle prédictif du prix d'une future voiture fictive | Machine learning |
| [Dazzle Dash](https://github.com/axel-achart/dazzle-dash) | Data storytelling dans un tableau de bord interactif | Python, Dash, Plotly |
| [Le miel et les abeilles](https://github.com/kylliann-larcher/miel-abeilles) | Algorithme génétique : une colonie d'abeilles optimise son trajet entre des fleurs | Python |
| [Amazing Mazes](https://github.com/kylliann-larcher/amazing-mazes) | Génère (DFS, Kruskal) et résout (DFS, A*) des labyrinthes, benchmark des algorithmes | Python, pytest |
| [Zeno Paradoxes](https://github.com/axel-achart/zeno-paradoxes) | Simulation des paradoxes de Zénon : séries convergentes et limites | Python |
| [Bank Marketing](https://github.com/axel-achart/bank-marketing) | Prédit la souscription d'un dépôt à terme, comparaison de modèles avec PyCaret | Python, PyCaret |
| [Auto Sokoban](https://github.com/axel-achart/auto-sokoban) | Résolution automatique de Sokoban (BFS, DFS, A*) | Python |
| [Bac France Dashboard](https://github.com/axel-achart/Projet_R_2_NAME) | Résultats du bac 2021–2024 par filière et académie | R, Shiny, ggplot2 |
| [Iris en R](https://github.com/axel-achart/Project_R1_Name) | Analyse statistique du jeu de données Iris | R |
| [Pals Analysis](https://github.com/axel-achart/pals-analysis) | Analyse et visualisation des données de Palworld | Python |
| [Lingua Franca](https://github.com/axel-achart/lingua-franca) | Outil de traduction de texte via le service de Google | Python, API |
| [Dr Death](https://github.com/axel-achart/dr-death) | Visualisation de données autour de l'affaire Harold Shipman | Data viz |
| [Netflix Insights](https://github.com/axel-achart/netflix-insights) | Analyse exploratoire du catalogue Netflix | Python, Pandas |
| [Sorting Visualizer](https://github.com/kylliann-larcher/sorting-algorithms) | Six algorithmes de tri animés pas à pas | Python, Pygame |
| [Sudoku Solver](https://github.com/kylliann-larcher/Sudoku-solver) | Force brute et backtracking comparés, en POO | Python, Pygame |
| [Budget Buddy](https://github.com/kylliann-larcher/Budget_buddy) | Gestion de comptes avec interface graphique, architecture MVC | Python, MySQL, Tkinter |
| [Typing Game](https://github.com/axel-achart/typing-game) | Jeu de frappe : vitesse, précision, meilleurs scores | Python, Pygame |

## Compétences

- **Data & ML** : Python, Pandas, NumPy, SciPy, scikit-learn, PyTorch, Jupyter, R
- **IA appliquée** : évaluation de modèles, RAG, juge LLM, systèmes multi-agents, FastAPI, LiteLLM
- **Visualisation** : Matplotlib, Plotly, Dash, traitement du signal
- **Web** : TypeScript, React, Vite, Tailwind CSS, Firebase, Node.js
- **Qualité & outillage** : pytest, Vitest, Playwright, GitHub Actions, Git, SQL / MySQL, Linux, Docker (bases)

## Parcours

- **2025 → 2027** · Alternant analyste & traitement des données d'essai, TechnicAtome
- **2024 → 2027** · Bachelor IT, spécialité Data & IA, La Plateforme_ (Marseille)
