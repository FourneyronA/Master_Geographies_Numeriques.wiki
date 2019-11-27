# How to git

Git est un système de gestion de versions, à l'instar de Subversion ou Mercurial, créé par Linus Torvalds pour gérer le développement du noyau Linux. Il est utilisé pour gérer le versionning de fichiers et présente l'avantage de pouvoir être décentralisé.

Grâce a Git il est possible en quelques clics de : 
* Visualiser des scripts (qui reprennent nos exercices) 
* Partager ses scripts (pour aider le reste de la classe)
* Corriger des scripts (en apportant une correction sur un bug ou une amélioration)

Les bases d'utilisation de GitHub serons expliqués à travers trois types d'utilisations : 
* [GitHub en ligne](https://github.com/FourneyronA/Master_Geographies_Numeriques/wiki/How-to-git/_edit#github-en-ligne): seulement via la page internet
* [GitHub desktop](https://github.com/FourneyronA/Master_Geographies_Numeriques/wiki/How-to-git/_edit#GitHub-desktop-(simplifie-les-manipulations)) : interaction entre internet et votre PC
* [Commande Git](https://github.com/FourneyronA/Master_Geographies_Numeriques/wiki/How-to-git/_edit#git-en-ligne-de-commande-la-puissance-%C3%A0-l%C3%A9tat-pure-) : ligne de commande pour automatiser ses manipulations 

## GitHub en ligne 
### fonctionnement générale
Comme expliqué avant GitHub permet de partager et visualiser différents scripts informatiques. Pour celà il met en avant plusieurs grandes fonctionnalités : Créer un répertoire, L'alimenter de fichier, Mettre a jours ses fichiers, voir une version précédentes d'un fichier. (il permet bien d'autres choses mais à vous d'être curieux)
 
#### Créer un fichier
Pour la version web, la création d'un fichier est très simples voici une courte vidéo qui vous montre les étapes à réaliser (Répertoire, Dossier de travail, Create new file, Nom fichier, Code, Commit) 

![vidéo créer un fichier](https://hebergeur-images.com/up/27bc6ab968aa2f2a55ad80fd77e3cf5e.gif)

#### Récupérer un fichier
Il suffit d'un simple copier coller du bout de code qui vous intéresses !
![Copier-Coller](https://hebergeur-images.com/up/4bb6755dee471605d7d83e6b25a59afd.png)

#### Modifier un fichier 
Pour améliorer votre code publié ou encore corriger un bug il suffit d'aller dans le bon répertoire, cliquer sur le scripts appuyer sur le logo 
![logo](https://hebergeur-images.com/up/67046cf9f5318f843f04d22f6243f958.png)
Vous pouvais alors désormais modifier comme bon vous sembles le code. 
Enfin pour confirmer la modification il suffit d'appuyer sur commit push
Vous pouvez remplir les différents champs pour indiquer en quoi consister votre modification
![commit](https://hebergeur-images.com/up/b1fc569ba30c3790aa3afb047f4876d0.png)

Pas de peur a avoir GitHub sauvegarde les versions précédentes en cas de pépins ! 

### Autres fonctionnalités à savoir
Grâce a GitHub vous pouvez aussi : 
* Créer autant de répertoire de projet que souhaité 
* Créer des clones du répertoire
* Alimenter un wiki
* Créer des site web
* Gérer un projet géonumérique à plusieurs 
* Et bien plus encore !_ (je suis encore débutant)_



## GitHub desktop (simplifie les manipulations)






## Git en ligne de commande (la puissance à l'état pure !)
### Créer un dépôt

Se placer dans le dossier où l'on souhaite initialiser le dépôt.

```bash
git init nom_du_depot
```

Le dépôt git est initialisé en local. On peut maintenant ajouter les fichiers que l'on souhaite versionner à l'aide de la commande :

```bash
git add nom_du_fichier
```

Souvent, on veut ajouter l'intégralité des fichiers. Pour cela, on remplace ```nom_du_fichier``` par ```*```, le joker en ligne de commande.

### Commiter

Effectuer un commit signifie que l'on va "valider" nos modifications dans le dépôt. En général, on commit pour chaque groupe de modification. Ça peut être l'ajout d'une nouvelle fonctionnalité, la corrections d'un bug, ou la correction d'une typo par exemple. Hormis le premier commit du projet, les commits qui vont suivre doivent être plutôt petits pour permettre un suivi atomique des modifications apportées au projet.

```bash
git commit
```

Cette commande va ouvrir l'éditeur de texte déclaré par défaut dans git et permet d'ajouter un message au commit. Celui-ci doit indiquer quels ont été les modifications apportées par le commit et est court : « Ajout d'un bouton pour requêter les données », « Correction d'un bug affectant les multipolygones », « Correction de fautes d'orthographes », etc.

Sous Windows, l'éditeur de texte ouvert par défaut est le bloc-note (ou Visual Studio Code si l'on utilise cet éditeur). Sous Linux, l'éditeur par défaut est souvent vi ou nano. Si l'on ne veut pas passer par un éditeur de texte, on peut directement passer le message en remplaçant la commande précédente par :

```bash
git commit -m "message du commit"
```

### Pusher son dépôt

L'intérêt de git est qu'il permet d'exporter son code sur un dépôt distant pour travailler à plusieurs. Pour cela, il est tout d'abord nécessaire de déclarer le dépôt distant associé à notre git. Cela se fait avec avec la commande :

```bash
git remote add origin adresse_du_depot
```

Une fois l'adresse ajoutée, on peut "pousser" notre dépôt local vers le dépôt distant par la commande :

```bash
git push origin master
```
Petite explication des paramètres : origin indique que l'on pousse vers le dépôt à l'adresse origin, précisée précédemment. master signifie que l'on pousse vers la branche distante master. Si vous n'avez pas plusieurs branches, ne vous en souciez pas. Dans le cas contraire, direction How to git avancé.

Have fun :smile: !


