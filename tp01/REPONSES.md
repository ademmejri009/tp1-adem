# Réponses TP1

1. **Différence entre `git add` et `git commit`**
   `git add` place les modifications choisies dans l'index (zone de préparation). `git commit` enregistre ce qui est dans l'index dans l'historique local, avec un message, un auteur et une date.

2. **Dépôt local et dépôt distant**
   Le dépôt local est sur mon ordinateur (dossier `.git`) et fonctionne sans internet. Le dépôt distant est hébergé en ligne (GitHub) : il sert de sauvegarde et de partage. On les synchronise avec `git push` et `git pull`.

3. **Pourquoi trois petits commits plutôt qu'un gros ?**
   Chaque commit a un seul but, donc l'historique est lisible. On retrouve plus vite l'origine d'un bug, on peut annuler une seule modification sans perdre le reste, et le travail à plusieurs est plus simple.

4. **À quoi sert `.gitignore` ?**
   Il indique à Git les fichiers et dossiers à ignorer (fichiers temporaires, configuration locale, secrets). Exemple à ne jamais versionner : un fichier `.env` contenant des mots de passe ou des tokens.

5. **Classement des messages, du moins clair au plus clair**
   1. « modif » : ne dit ni quoi ni pourquoi.
   2. « correction page » : indique une correction, mais pas laquelle ni sur quelle page.
   3. « tp01: ajoute la liste des loisirs » : respecte le format demandé, utilise l'impératif et décrit précisément le changement.