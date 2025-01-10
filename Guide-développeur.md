## Présentation et documents
### Le code est organisé de la manière suivante : 
- Le dossier test contient des examens avec différents types de questions.
- Le dossier SujetB_data est la base de données de questions. Chaque fichier contient différentes questions autour d'un même sujet.
- Le fichier caporalCli.js est le fichier qui redirige vers le fichier correspondant à la commande entrée dans le terminal.
> Les correspondances aux exigences sont indiquées dans ce fichier.
- Le fichier secondaryFonctions.js contient des fonctions utilisées pour différentes exigences.
- Le fichier user.json contient les différents profils avec lesquels il est possible de se connecter.
- Les autres fichiers qui ne sont pas dans un dossier sont les fichiers codant une/plusieurs exigence.s.
> Exception au README.txt, au .gitignore, au package-lock.json et au package.json.


### Vous trouverez nos recettes des tests : 
[Le lien (the link)](https://docs.google.com/document/d/1gqFQLZdHmOC9jr9MOVmhRn2WnX-5v46223WYPvimu-4/edit?usp=drive_link)

## Pistes d'améliorations
Nous avons identifié 3 améliorations possibles.

1. Avoir des fichiers correctement formatés pour faciliter les tests.        
2. Lier le texte aux questions portant sur lui
> Ce qui concerne les questions de style Lecture (Reading in english).
> Le style d'une question se trouve dans le titre de cette dernière.
3. Filtrer suivant le style de questions (Reading, Listening...).
> Le style d'une question se trouve dans le titre de cette dernière.

***

## Problèmes non résolus
Il reste les 6 problèmes suivant que nous n'avons pas résolus.

### Le support de certains types de question :
1. Support du type Appariement (Matching in english)
2. Support du type Réponse numérique (Numerical in english)
> Bien différencier les commentaires de la réponse numérique
3. Support du type Composition (Essay in english)

### Le respect des exigences du cahier des charges :
4. Comparer le contenu d'une question à celui d'une autre.
> Lors de la création d'un examen, il n'est pas possible d'ajouter deux fois la même question provennant d'un même fichier.
> Or si une question se trouve dans une base de donnée 1 mais aussi dans une base de donnée 2, elle pourrait alors être ajoutée deux fois dans un examen.
>> Ce problème répond à l'exigence EX-02 : Recherche et sélection de questions.
5. Comparer les histogrammes lors de la comparaison du profil d'examen.
>> Ce problème répond à l'exigence EX-07 : Comparaison du profil d'examen.
6. Possibilité d'exporter le rapport d'examen en PDF.
>> Ce problème répond à l'exigence EX-09 : Export de rapport d'examen