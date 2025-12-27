# Plan de Tests et Validation

Ce document recense les scénarios de tests (SCN) et les cas de tests (CT) pour valider les fonctionnalités de l'application GIFT CLI.

## SCN01 : Enseignant composant un examen
**Acteur** : Enseignant
**Objectif** : Composer un examen en utilisant uniquement l'outil.

### CT01 : Recherche de questions dans la banque
**Description** : L’utilisateur cherche des questions par type et mot-clé.

| Action | Résultat Attendu |
|--------|------------------|
| Recherche type `MultipleChoice` + mot-clé `grammar` | L’application renvoie au moins 1 résultat. |
| Recherche type `ChoixFaux` (inexistant) + `grammar` | Message d'erreur : "Le type de question n’existe pas. Voici les types disponibles..." |
| Recherche type `TrueFalse` + `grammar` (si aucune correspondance) | Message clair : "Aucune question ne correspond à vos critères". |

### CT02 : Sélection de questions et composition d’un examen
**Description** : L’utilisateur ajoute des questions à l'examen temporaire.

| Action | Résultat Attendu |
|--------|------------------|
| Ajouter une question valide | La question est ajoutée. Elle apparaît lors de la consultation de l'examen. |
| Ajouter une question déjà présente | Message d'erreur : "Cette question est déjà dans l’examen. Choisissez-en une autre." |
| Ajouter une 21ème question (limite atteinte) | Message d'erreur : "Un examen ne peut contenir plus de 20 questions..." |

### CT03 : Export d’un fichier GIFT
**Description** : Génération du fichier final.

| Action | Résultat Attendu |
|--------|------------------|
| Générer le fichier GIFT (après CT02) | Le fichier est créé avec le nom spécifié à la destination spécifiée. |
| Générer dans un dossier en lecture seule | Message d'erreur : "Impossible d’écrire dans le dossier spécifié." |

### CT04 : Import d’un fichier GIFT
**Description** : Importation de fichiers externes.

| Action | Résultat Attendu |
|--------|------------------|
| Importer un fichier non-GIFT | Message d'erreur : "Le fichier n’est pas au format GIFT." |

---

## SCN02 : Un étudiant passe un examen
**Acteur** : Étudiant
**Objectif** : Passer un examen simulé.

### CT05 : Affichage des questions
**Description** : L’étudiant lance une simulation.
- **Résultat Attendu** : Les questions s’affichent correctement à l’écran.

### CT06 : Envoi des réponses
**Description** : L’étudiant répond aux questions.
- **Résultat Attendu** : L’étudiant peut saisir et valider ses réponses pour tous les types de questions (QCM, Vrai/Faux, etc.).

### CT07 : Génération d’un bilan
**Description** : Fin de l'examen.
- **Résultat Attendu** : Un bilan s'affiche avec :
    - Liste des questions traitées.
    - Statut (Correct/Incorrect).
    - Correction si nécessaire.

---

## SCN03 : Le SRYEM visualise la banque de questions
**Acteur** : SRYEM (Ministère)
**Objectif** : Vérifier le contenu et la qualité.

### CT08 : Génération d’un histogramme
**Description** : Dresser le profil d'un fichier GIFT.
- **Résultat Attendu** : Affichage d'un histogramme montrant la répartition des types de questions.

### CT09 : Histogramme sur fichier erroné
**Description** : Tentative de profilage sur un fichier non conforme.
- **Résultat Attendu** : Pas d'histogramme généré, message d'erreur explicite.

### CT10 : Comparaison de 2 banques
**Description** : Comparer deux fichiers GIFT.
- **Résultat Attendu** : Affichage d'un histogramme comparatif mettant en évidence les différences de répartition.

---

## SCN04 : Un enseignant partage son contact
**Acteur** : Enseignant
**Objectif** : Générer une VCard.

### CT11 : Génération d’un fichier VCard
**Description** : Saisie des informations de contact.

| Action | Résultat Attendu |
|--------|------------------|
| Saisie d'un email invalide | Message d'erreur : "L’adresse mail fournie n’est pas valide..." |
| Omission d'une info obligatoire | Message d'erreur : "Le <champ> est obligatoire..." |
| Saisie complète et valide | Génération réussie du fichier `.vcf`. |
