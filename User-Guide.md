# Guide Utilisateur Complet - GIFT CLI

Bienvenue dans le guide utilisateur complet de l'outil GIFT CLI. Ce logiciel vous permet de gérer, rechercher et composer des examens à partir d'une banque de questions au format GIFT.

## Table des Matières

1. [Installation](#1-installation)
2. [Commandes de Recherche (EF01)](#2-commandes-de-recherche-ef01)
3. [Composition d'Examen (EF02)](#3-composition-dexamen-ef02)
4. [Génération de Fichiers GIFT (EF03)](#4-génération-de-fichiers-gift-ef03)
5. [Création de VCard (EF04)](#5-création-de-vcard-ef04)
6. [Simulation d'Examen (EF05)](#6-simulation-dexamen-ef05)
7. [Vérification de Qualité (EF06)](#7-vérification-de-qualité-ef06)
8. [Profil des Examens (EF07)](#8-profil-des-examens-ef07)
9. [Comparaison de Profils (EF08)](#9-comparaison-de-profils-ef08)
10. [Import / Export (EF10)](#10-import--export-ef10)
11. [Dépannage](#11-dépannage)

---

## 1. Installation

### Prérequis
- **Node.js** (version 14 ou supérieure)
- **npm** (inclus avec Node.js)

### Installation Rapide
1. Ouvrez votre terminal.
2. Placez-vous dans le dossier du projet :
   ```bash
   cd GL02_A25_Ekip
   ```
3. Installez les dépendances :
   ```bash
   npm install
   ```
4. Vérifiez que tout fonctionne :
   ```bash
   node index.js --help
   ```

---

## 2. Commandes de Recherche (EF01)

### Recherche de Base
Recherchez et visualisez des questions de la banque par type ou mot-clé.

```bash
# Rechercher tous les types de questions
node index.js search

# Rechercher par type
node index.js search MultipleChoice
node index.js search ShortAnswer
node index.js search Matching
node index.js search Essay
node index.js search TrueFalse
node index.js search Numerical
```

### Recherche avec Mot-clé
```bash
# Rechercher "adverb" dans tous les types
node index.js search "" "adverb"

# Rechercher "adverb" dans les questions à réponse courte
node index.js search ShortAnswer "adverb"
```

### Options Avancées
- `--verbose` ou `-v` : Affiche les réponses détaillées pour chaque question
- `--limit <nombre>` ou `-l` : Limite le nombre de résultats affichés
- `--dataDir <dir>` ou `-d` : Spécifie le répertoire contenant les fichiers GIFT (défaut: `./data`)

**Exemples :**
```bash
# Mode verbose (affiche les réponses)
node index.js search MultipleChoice -v

# Limiter à 5 résultats
node index.js search ShortAnswer -l 5

# Spécifier un autre répertoire
node index.js search -d ./mes_questions
```

### Commandes Connexes

**Statistiques de la Banque :**
```bash
node index.js stats
```
Affiche le nombre total de fichiers, de questions, la répartition par type, et le top 10 des fichiers.

**Lister les Types Disponibles :**
```bash
node index.js types
```

---

## 3. Composition d'Examen (EF02)

La composition d'examen se fait étape par étape. Un seul examen peut être créé à la fois, stocké temporairement dans `.current_exam.json`.

### 3.1 Initialiser un Nouvel Examen
```bash
node index.js exam-init "Examen de Grammaire Anglaise"
```

### 3.2 Ajouter des Questions
Spécifiez le chemin du fichier source et le titre exact de la question :
```bash
node index.js exam-add ./data/U1-p7-Adverbs.gift "U1 p7 Adverbs GR 1.1"
node index.js exam-add ./data/U2-p22-Gra-Ing_or_inf.gift "U2 p22 6.1a – Verb patterns -ing or inf"
```

💡 **Astuce :** Utilisez `node index.js search` pour trouver les titres exacts des questions.

### 3.3 Afficher l'Examen en Cours
```bash
# Vue simple
node index.js exam-list

# Vue détaillée avec contenu des questions
node index.js exam-list -v
```

### 3.4 Gérer les Questions

**Retirer une Question (par position) :**
```bash
node index.js exam-remove 3
```

**Déplacer une Question :**
```bash
# Déplace la question de la position 5 vers la position 2
node index.js exam-move 5 2
```

**Pondérer une Question (attribuer des points) :**
```bash
# Attribue 5 points à la question en position 1
node index.js exam-weight 1 5

# Attribue 10 points à la question en position 2
node index.js exam-weight 2 10
```

**Mélanger l'Ordre des Questions (aléatoire) :**
```bash
node index.js exam-shuffle
```

### 3.5 Valider l'Examen
```bash
node index.js exam-validate
```

Vérifie que l'examen respecte les contraintes :
- **Minimum** : 15 questions
- **Maximum** : 20 questions
- **Unicité** : Aucune question dupliquée

### 3.6 Effacer l'Examen en Cours
```bash
node index.js exam-clear
```

### Commande Rapide (Test)
Pour tester rapidement, ajoutez 15 questions en une commande :
```bash
node index.js exam-init "My Exam" && node index.js exam-add ./data/EM-U4-p32_33-Review.gift "EM U4 p32 Review 1 MultiChoice" && node index.js exam-add ./data/EM-U4-p32_33-Review.gift "EM U4 p32 Review 2 OpenCloze" && node index.js exam-add ./data/EM-U4-p32_33-Review.gift "EM U4 p33 Review 3 Word formation" && node index.js exam-add ./data/EM-U4-p32_33-Review.gift "EM U4 p33 Review 4.1 more irritating than" && node index.js exam-add ./data/EM-U4-p32_33-Review.gift "EM U4 p33 Review 4.2 interesting for/to" && node index.js exam-add ./data/EM-U4-p32_33-Review.gift "EM U4 p33 Review 4.3 so excited by/about" && node index.js exam-add ./data/EM-U42-Ultimate.gift "EM U42 Ultimate q1" && node index.js exam-add ./data/EM-U42-Ultimate.gift "EM U42 Ultimate q2" && node index.js exam-add ./data/EM-U5-p34-Gra-Expressions_of_quantity.gift "EM U5 p34 Gra1.1" && node index.js exam-add ./data/EM-U5-p34-Gra-Expressions_of_quantity.gift "EM U5 p34 Gra1.2" && node index.js exam-add ./data/EM-U5-p34-Gra-Expressions_of_quantity.gift "EM U5 p34 Gra1.3" && node index.js exam-add ./data/EM-U5-p34-Gra-Expressions_of_quantity.gift "EM U5 p34 Gra1.4" && node index.js exam-add ./data/EM-U5-p34-Gra-Expressions_of_quantity.gift "EM U5 p34 Gra1.5" && node index.js exam-add ./data/EM-U5-p34-Gra-Expressions_of_quantity.gift "EM U5 p34 Gra1.6" && node index.js exam-add ./data/EM-U5-p34-Gra-Expressions_of_quantity.gift "EM U5 p34 Gra1.7"
```

### Gestion des Erreurs
Le système détecte et signale :

- ✗ **Question dupliquée** : "Cette question est déjà dans l'examen. Veuillez en choisir une autre."
- ✗ **Limite dépassée** : "Un examen ne peut contenir plus de 20 questions."
- ✗ **Question inexistante** : "La question '[titre]' n'a pas été trouvée dans [fichier]"
- ✗ **Fichier introuvable** : "Le fichier '[chemin vers le ficher]' n'existe pas"

---

## 4. Génération de Fichiers GIFT (EF03)

Exportez l'examen composé au format GIFT pour une utilisation dans Moodle.

### Génération de Base
```bash
# Générer avec nom automatique (horodaté)
node index.js exam-generate

# Générer avec nom personnalisé
node index.js exam-generate "examen_final.gift"
```

### Options
- `--output <dir>` ou `-o` : Spécifie le répertoire de sortie (défaut: `./output`)
- `--force` ou `-f` : Force l'écrasement d'un fichier existant

**Exemples :**
```bash
# Spécifier le répertoire de sortie
node index.js exam-generate -o ./mes_examens

# Forcer l'écrasement
node index.js exam-generate "examen.gift" -f
```

### Aperçu Avant Génération
```bash
# Aperçu simple
node index.js exam-preview

# Afficher 100 lignes
node index.js exam-preview -l 100
```

### Format du Fichier Généré
Le fichier GIFT contient :
- **En-tête** : Métadonnées (titre, date, nombre de questions)
- **Questions** : Format GIFT standard avec commentaires
- **Pied de page** : Résumé de l'examen

**Exemple de sortie :**
```
// ========================================
// Examen Test GL02
// ========================================
// Généré le: 24 novembre 2025 à 13:32
// Nombre de questions: 20
// Format: GIFT (Moodle)
//
// Créé le: 24 novembre 2025 à 13:26
// ========================================

// Question 1
// Type: MultipleChoice
// Source: EM-U42-Ultimate.gift

::EM U42 Ultimate q1::What's the answer? {
  ~wrong answer
  =right answer
}
```

### Gestion des Erreurs
- ✗ **Examen vide** : "L'examen est vide. Impossible de générer un fichier GIFT."
- ✗ **Examen invalide** : "L'examen n'est pas valide. Impossible de générer le fichier GIFT."
- ✗ **Fichier existe** : "Le fichier existe déjà. Utilisez --force pour écraser."
- ✗ **Permission refusée** : "Impossible d'écrire le fichier. Vérifiez les permissions."

---

## 5. Création de VCard (EF04)

Générez des fichiers VCard pour les enseignants, conformes aux normes RFC 6350 et RFC 6868.

### Informations Minimales (Requises)
```bash
node index.js vcard-generate --firstName Jean --lastName Dupont
```

### Avec Email et Téléphone
```bash
node index.js vcard-generate \
  --firstName Jean \
  --lastName Dupont \
  --email jean.dupont@sryem.se \
  --phone "+46 123 456 789"
```

### Avec Toutes les Informations
```bash
node index.js vcard-generate \
  --firstName "Dr. Marie" \
  --lastName Martin \
  --email marie.martin@sryem.se \
  --phone "+46 12 345 6789" \
  --mobile "+46 70 123 4567" \
  --organization "SRYEM" \
  --department "Département d'anglais" \
  --title "Professeur d'anglais" \
  --role "Responsable pédagogique" \
  --city "Sealand City" \
  --country "Sealand" \
  --note "Spécialiste en évaluation" \
  -o ./vcards
```

### Options
- `--output <dir>` ou `-o` : Répertoire de sortie (défaut: `./output`)
- `--force` ou `-f` : Forcer l'écrasement

### Aperçu Avant Génération
```bash
node index.js vcard-preview \
  --firstName Jean \
  --lastName Dupont \
  --email jean.dupont@sryem.se
```

### Conformité RFC
- **RFC 6350** : VCard 4.0 (champs FN, N, VERSION)
- **RFC 6868** : Encodage UTF-8, line folding à 75 caractères

---

## 6. Simulation d'Examen (EF05)

Passez un examen interactivement et obtenez un bilan détaillé avec note sur 20.

### Commande de Base
```bash
node index.js simuler <chemin-vers-fichier.gift>
```

**Exemple :**
```bash
node index.js simuler output/my_exam_2025-12-05.gift
```

### Sauvegarder les Résultats
```bash
node index.js simuler output/my_exam_2025-12-05.gift --save resultats.txt
```

### Types de Questions Supportées

**1. Questions à Choix Multiples (MultipleChoice)**
- Format simple avec un seul choix
- Format avec plusieurs trous (cloze tests)
- Saisie du numéro de l'option choisie

**2. Questions à Réponse Courte (ShortAnswer)**
- Réponses multiples acceptées
- Comparaison insensible à la casse

### Exemple d'Affichage des Résultats
```
📊 RÉSULTATS DE L'EXAMEN
======================================================================

Question 1: EM U4 p32 Review 1 MultiChoice
Type: MultipleChoice
Score: 89% (8/9 trous corrects)
  ✅ Trou 1: similar to
  ✅ Trou 2: took
  ❌ Trou 3: concentration
     Réponse(s) correcte(s): attention

======================================================================
📈 BILAN FINAL
======================================================================
Score: 13.45/15
Pourcentage: 89.67%
Note: 17.93/20

🎉 Excellent travail !
```

### Sauvegarde des Résultats
Le fichier de résultats contient :
- Date et heure de passage
- Score et note
- Détail complet de chaque question
- Réponses correctes et incorrectes

### Gestion des Erreurs
- ✗ **Fichier introuvable** : Vérifiez le chemin du fichier
- ⚠️ **Choix invalide** : Entrez un numéro valide correspondant aux options
- ✗ **Aucune question trouvée** : Vérifiez le format GIFT du fichier

### Fonctionnalités Avancées

**Questions Multi-lignes**
Le système gère automatiquement les questions au format multi-ligne.

**Réponses Multiples**
Pour les questions à réponse courte, plusieurs réponses peuvent être correctes :
```
::Question::The answer is {=forty two=42=forty-two}
```

**Formats HTML**
Le système nettoie automatiquement les balises HTML :
- `<b>texte</b>` → texte en gras affiché normalement
- `<br>` → saut de ligne
- `<i>texte</i>` → texte italique affiché normalement

---

## 7. Vérification de Qualité (EF06)

Vérifiez qu'un examen respecte les règles du SRYEM.

### Commande
```bash
node index.js verifier <fichier.gift>
```

**Exemple :**
```bash
node index.js verifier output/my_exam_2025-12-05.gift
```

### Vérifications Effectuées
- Nombre de questions (15-20)
- Unicité des questions
- Présence de réponses
- Réponses correctes présentes
- Détection de types inconnus

### Exemple de Sortie
```
🔍 VÉRIFICATION DE LA QUALITÉ DE L'EXAMEN

Fichier: output/my_exam_2025-12-05.gift

📊 Statistiques:
   Questions: 15
   Types: MultipleChoice, ShortAnswer
     - MultipleChoice: 9
     - ShortAnswer: 6

✅ Examen conforme aux règles du SRYEM
```

---

## 8. Profil des Examens (EF07)

Analysez la répartition des types de questions dans un examen.

### Afficher dans le Terminal
```bash
node index.js profil output/my_exam_2025-12-05.gift
```

### Sauvegarder dans un Fichier
```bash
node index.js profil output/my_exam_2025-12-05.gift --sortie profil.txt
```

### Analyser la Banque de Questions
```bash
node index.js profil data/EM-U4-p32_33-Review.gift
```

### Exemple de Sortie
```
📊 PROFIL DE L'EXAMEN

══════════════════════════════════════════════════════════════════

HISTOGRAMME DES TYPES DE QUESTIONS

══════════════════════════════════════════════════════════════════

MultipleChoice       ( 9) │████████████████████████████  │ 60.0%

ShortAnswer          ( 6) │███████████████████           │ 40.0%

──────────────────────────────────────────────────────────────────

Total: 15 questions
```

### Informations Fournies
- **Statistiques** : Nombre de types différents, type le plus fréquent
- **Histogramme ASCII** : Visualisation proportionnelle
- **Pourcentages** : Répartition détaillée par type

---

## 9. Comparaison de Profils (EF08)

Comparez la répartition des types de questions d'un examen avec la banque de questions.

### Comparer avec la Banque par Défaut
```bash
node index.js comparer output/my_exam_2025-12-05.gift
```

### Spécifier une Autre Banque
```bash
node index.js comparer output/my_exam_2025-12-05.gift --banque data/
```

### Sauvegarder le Rapport
```bash
node index.js comparer output/my_exam_2025-12-05.gift --sortie rapport.txt
```

### Exemple de Résultat
```
📊 COMPARAISON DES PROFILS

Type                 Examen    Banque    Écart
──────────────────────────────────────────────────────────────────
MultipleChoice          60.0%     53.2%     +6.8%
ShortAnswer             40.0%     42.4%     -2.4%

✅ Votre examen présente une répartition similaire à la banque.
   Aucun écart significatif détecté (> 10%).
```

### Analyse Fournie
- **Analyse complète** : Support fichier unique ou dossier entier
- **Comparaison détaillée** : Écarts en points de pourcentage
- **Recommandations intelligentes** :
  - Détection écarts significatifs (> 10%)
  - Sur-représentation (> +15%)
  - Sous-représentation (< -15%)

---

## 10. Import / Export (EF10)

Importez et exportez des fichiers GIFT avec validation complète.

### Valider un Fichier GIFT (Import)
```bash
node index.js importer output/my_exam_2025-12-05.gift
```

### Importer dans la Banque
```bash
node index.js importer mon_examen.gift --banque
```

**Fonctionnalités :**
- Validation format GIFT complète
- Vérification permissions et extension
- Statistiques par type de question
- Détection questions invalides

### Exporter vers un Fichier
```bash
node index.js exporter output/exam.gift exports/exam_final.gift
```

### Exporter vers un Dossier
```bash
node index.js exporter output/exam.gift exports/
```

**Fonctionnalités :**
- Validation du source avant export
- Protection contre écrasement
- Vérification des permissions
- Messages d'erreur clairs

---

## 11. Dépannage

### Problèmes Courants

| Problème | Solution |
|----------|----------|
| **Erreur "Question dupliquée"** | Vous essayez d'ajouter une question déjà présente dans l'examen. Choisissez-en une autre. |
| **Erreur "Limite dépassée"** | Un examen est limité à 20 questions. Retirez-en une avec `exam-remove` avant d'en ajouter. |
| **Fichier introuvable** | Vérifiez que le fichier existe bien dans le dossier `data/` ou le chemin spécifié. |
| **Question inexistante** | Le titre de la question ne correspond pas. Utilisez `search` pour trouver le titre exact. |
| **Permission refusée** | Vérifiez les permissions du dossier de sortie. Utilisez `chmod` (Linux/Mac) ou les propriétés Windows. |
| **Format GIFT invalide** | Le fichier ne respecte pas la syntaxe GIFT. Vérifiez les accolades, colons et symboles. |

### Obtenir de l'Aide
```bash
# Aide générale
node index.js --help

# Aide pour une commande spécifique
node index.js search --help
node index.js exam-add --help
node index.js simuler --help
```

### Format GIFT - Exemples

**Multiple Choice :**
```
::Q1::Quelle est la capitale de la France? {
  ~Londres
  =Paris
  ~Berlin
  ~Madrid
}
```

**Short Answer :**
```
::Q2::Complétez la phrase. {
  =réponse correcte
  =autre réponse correcte
}
```

**Matching :**
```
::Q3::Associez les éléments. {
  =France -> Paris
  =Allemagne -> Berlin
  =Italie -> Rome
}
```

**True/False :**
```
::Q4::La Terre est plate. {
  FALSE#Correct! La Terre est ronde.#Bien joué!
}
```

**Numerical :**
```
::Q5::Quand est né Ulysses S. Grant? {#
  =1822:0
  =%50%1822:2
}
```

**Essay (Fill-in-the-blank) :**
```
::Q6::[html]
<b>A:</b> I hit my head on the windscreen. (<i>wear a seatbelt</i>)<br>
<b>B:</b> You ____. {}
```

---

## 12. Statistiques de la Banque Actuelle

- **47 fichiers** GIFT
- **425 questions** au total
- **~9 questions** par fichier en moyenne

**Répartition par type :**
- MultipleChoice: 53.2% (226 questions)
- ShortAnswer: 42.1% (179 questions)
- Matching: 2.8% (12 questions)
- Essay: 1.4% (6 questions)
- TrueFalse: 0.2% (1 question)
- Numerical: 0.2% (1 question)

---

*Pour plus d'informations techniques, consultez le [Guide du Développeur](https://github.com/Eylexander/GL02_A25_Ekip/wiki/Developer-Guide).*
