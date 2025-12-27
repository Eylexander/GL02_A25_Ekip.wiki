# Guide du Développeur - GIFT CLI

Ce document est destiné aux développeurs souhaitant maintenir ou faire évoluer l'application GIFT CLI. Il décrit l'architecture technique et les perspectives d'évolution.

## 1. Organisation du Code

Le projet est structuré de manière modulaire. Chaque fichier JavaScript à la racine (sauf `index.js`) correspond à un module fonctionnel spécifique.

### Structure des Fichiers
```
projet/
├── index.js              # Point d'entrée & Configuration CLI (Caporal.js)
├── giftParser.js         # Moteur d'analyse syntaxique des fichiers GIFT
├── examManager.js        # Logique de gestion d'état de l'examen en cours
├── giftGenerator.js      # Création des fichiers .gift de sortie
├── examSimulator.js      # Moteur de simulation d'examen interactif
├── vcardGenerator.js     # Module indépendant pour les VCards
├── qualityChecker.js     # Validateur de règles métier (15-20 questions, etc.)
├── examProfile.js        # Analyse statistique d'un fichier examen
├── profileComparator.js  # Comparaison statistique entre deux sets de questions
├── importExport.js       # Utilitaires de copie et validation de fichiers
└── data/                 # Dossier par défaut pour la banque de questions
```

### Modules Clés

#### `giftParser.js`
Ce module utilise des expressions régulières (Regex) pour extraire les questions.
- **Point d'attention** : Le format GIFT est complexe. Le parser actuel gère les types principaux (MC, SA, Matching, etc.) mais peut nécessiter des ajustements pour des formats exotiques (ex: format Markdown imbriqué).

#### `examManager.js`
Gère l'état de l'examen en cours de création.
- **Stockage** : Utilise un fichier temporaire `.current_exam.json` pour persister l'état entre les commandes CLI.
- **Validation** : Assure l'unicité des questions et le respect des limites (15-20 questions).

#### `index.js`
Utilise la librairie `@caporal/core` pour définir les commandes, arguments et options. C'est ici que sont orchestrés les appels aux autres modules.

## 2. Tests

Le projet utilise **Jasmine** pour les tests unitaires et d'intégration.

### Lancer les tests
```bash
npm test
```
Les fichiers de spécification se trouvent dans le dossier `spec/`.
- `parser_semantic_spec.js` : Vérifie que le sens des questions est bien compris.
- `parser_syntactic_spec.js` : Vérifie la robustesse du parsing syntaxique.

## 3. Pistes d'Évolution à Moyen Terme

Voici les axes d'amélioration identifiés pour les futures versions du logiciel :

### A. Amélioration du Stockage
Actuellement, l'application lit les fichiers `.gift` à chaque requête et stocke l'examen temporaire dans un JSON plat.
- **Évolution** : Intégrer une base de données légère (SQLite ou NeDB) pour indexer les questions.
- **Bénéfice** : Recherche instantanée, gestion plus robuste des IDs de questions, et persistance fiable.

### B. Interface Graphique (GUI)
L'outil est exclusivement en ligne de commande (CLI).
- **Évolution** : Développer une interface web (React/Vue) ou desktop (Electron) qui utilise ce projet comme backend.
- **Bénéfice** : Rendre l'outil accessible aux utilisateurs non-techniques (enseignants peu à l'aise avec le terminal).

### C. Support Étendu du Format GIFT
Certaines fonctionnalités avancées du format GIFT (comme les feedbacks spécifiques par réponse incorrecte complexe ou le formatage HTML riche) sont partiellement supportées.
- **Évolution** : Affiner les Regex du `giftParser.js` ou passer à un parser grammaire formelle (ex: ANTLR ou PEG.js).

### D. API REST
- **Évolution** : Exposer les fonctions via une API REST (Express.js).
- **Bénéfice** : Permettre l'intégration avec d'autres systèmes du SRYEM (LMS, ENT).

### E. Système de Plugins
- **Évolution** : Permettre l'ajout de nouveaux formats d'export (Moodle XML, PDF via LaTeX, etc.) sans modifier le cœur du code.

## 4. Conventions de Code
- **Style** : Standard JS.
- **Commits** : Utiliser les conventions sémantiques (feat, fix, docs, chore).
- **Documentation** : JSDoc pour les nouvelles fonctions.