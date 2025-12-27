# Guide de Démarrage Utilisateur - GIFT CLI

Bienvenue dans le guide utilisateur de l'outil GIFT CLI. Ce logiciel vous permet de gérer, rechercher et composer des examens à partir d'une banque de questions au format GIFT.

## 1. Installation

### Prérequis
- **Node.js** (version 14 ou supérieure)
- **npm** (inclus avec Node.js)

### Installation Rapide
1. Ouvrez votre terminal.
2. Placez-vous dans le dossier du projet.
3. Lancez la commande :
   ```bash
   npm install
   ```
4. Vérifiez que tout fonctionne :
   ```bash
   node index.js --help
   ```

---

## 2. Fonctionnalités Principales

### Rechercher des Questions (EF01)
Vous pouvez explorer la banque de questions par type ou par mot-clé.

**Exemples :**
- Voir toutes les questions à choix multiples :
  ```bash
  node index.js search MultipleChoice
  ```
- Chercher "grammar" dans les questions à réponse courte :
  ```bash
  node index.js search ShortAnswer "grammar"
  ```
- Voir les détails complets (réponses incluses) :
  ```bash
  node index.js search -v
  ```

### Voir les Statistiques (EF07)
Pour avoir une vue d'ensemble de votre banque de questions :
```bash
node index.js stats
```
Cela affichera le nombre total de questions, la répartition par type, etc.

### Composer un Examen (EF02)
La création d'un examen se fait étape par étape.

1. **Initialiser un nouvel examen :**
   ```bash
   node index.js exam-init "Examen Final 2025"
   ```

2. **Ajouter des questions :**
   Il faut spécifier le fichier source et le titre exact de la question.
   ```bash
   node index.js exam-add "U1-p7-Adverbs.gift" "U1 p7 Adverbs GR 1.1"
   ```
   *Astuce : Utilisez la commande `search` pour trouver les titres exacts.*

3. **Vérifier votre examen :**
   ```bash
   node index.js exam-list
   ```

4. **Générer le fichier final (EF03) :**
   Une fois satisfait (min. 15 questions), exportez-le :
   ```bash
   node index.js exam-generate "mon_examen.gift"
   ```

### Simuler un Examen (EF05)
Vous pouvez tester un examen vous-même via le terminal.
```bash
node index.js simuler output/mon_examen.gift
```
Le logiciel vous posera les questions une par une et vous donnera un score final.

### Générer une VCard (EF04)
Créez une carte de visite électronique pour un enseignant.
```bash
node index.js vcard-generate --firstName "Jean" --lastName "Dupont" --email "j.dupont@ecole.fr"
```

### Import / Export (EF10)
- **Exporter** un examen vers un autre dossier :
  ```bash
  node index.js exporter output/mon_examen.gift exports/
  ```
- **Importer** un fichier externe dans la banque :
  ```bash
  node index.js importer nouveau_fichier.gift --banque
  ```

---

## 3. Dépannage

| Problème | Solution |
|----------|----------|
| **Erreur "Question dupliquée"** | Vous essayez d'ajouter une question déjà présente dans l'examen. Choisissez-en une autre. |
| **Erreur "Limite dépassée"** | Un examen est limité à 20 questions. Retirez-en une avec `exam-remove` avant d'en ajouter. |
| **Fichier introuvable** | Vérifiez que le fichier existe bien dans le dossier `data/` ou le chemin spécifié. |

Pour toute autre question, utilisez l'aide intégrée :
```bash
node index.js --help
```
