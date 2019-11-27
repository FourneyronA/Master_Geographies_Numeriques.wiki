# How to git

Git est un système de gestion de versions, à l'instar de Subversion ou Mercurial, créé par Linus Torvalds pour gérer le développement du noyau Linux. Il est utilisé pour gérer le versionning de fichiers et présente l'avantage de pouvoir être décentralisé.

## Créer un dépôt

Se placer dans le dossier où l'on souhaite initialiser le dépôt.

```bash
git init nom_du_depot
```

Le dépôt git est initialisé en local. On peut maintenant ajouter les fichiers que l'on souhaite versionner à l'aide de la commande :

```bash
git add nom_du_fichier
```

Souvent, on veut ajouter l'intégralité des fichiers. Pour cela, on remplace ```nom_du_fichier``` par ```*```, le joker en ligne de commande.

## Commiter

Effectuer un commit signifie que l'on va "valider" nos modifications dans le dépôt. En général, on commit pour chaque groupe de modification. Ça peut être l'ajout d'une nouvelle fonctionnalité, la corrections d'un bug, ou la correction d'une typo par exemple. Hormis le premier commit du projet, les commits qui vont suivre doivent être plutôt petits pour permettre un suivi atomique des modifications apportées au projet.

```bash
git commit
```

Cette commande va ouvrir l'éditeur de texte déclaré par défaut dans git et permet d'ajouter un message au commit. Celui-ci doit indiquer quels ont été les modifications apportées par le commit et est court : « Ajout d'un bouton pour requêter les données », « Correction d'un bug affectant les multipolygones », « Correction de fautes d'orthographes », etc.

Sous Windows, l'éditeur de texte ouvert par défaut est le bloc-note (ou Visual Studio Code si l'on utilise cet éditeur). Sous Linux, l'éditeur par défaut est souvent vi ou nano. Si l'on ne veut pas passer par un éditeur de texte, on peut directement passer le message en remplaçant la commande précédente par :

```bash
git commit -m "message du commit"
```

