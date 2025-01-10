## Description

GL02_PlanForYou est un outil en ligne de commande permettant de créer des examens au format GIFT à partir d'une base de données. Ce projet a été développé pour répondre aux spécifications fonctionnelles fournies par le groupe "Les Kirbies".

## Prérequis

* Node.js : Assurez-vous que npm (le gestionnaire de paquets de Node.js) est installé et à jour sur votre système.
* Ce projet a été testé uniquement sur Windows.

## Installation

Clonez le repository du projet ou téléchargez-le sur votre machine.
Ouvrez un terminal ou une invite de commandes et naviguez jusqu'au répertoire du projet.
Installez les dépendances nécessaires avec la commande suivante :

    npm install

## Utilisation

Le fichier caporalCli.js sert de point d'entrée principal pour l'exécution des commandes.

La syntaxe pour utiliser une commande développée est la suivante :

    $ node caporalCli.js <commande>

## Commandes disponibles

### generateGIFT :
Cette commande génère un fichier d'examen GIFT en recherchant et sélectionnant des questions à partir de la base de données contenue dans le fichier SujetB_data.

Exemple :

    $ node caporalCli.js generateGIFT

### vCardsGenerate :
Cette commande génère un fichier Vcard à partir des informations que l'utilisateur entre.

Exemple :

    $ node caporalCli.js vCardsGenerate

### simulateExam :
Cette commande importe un fichier GIFT, extrait les questions/réponses, et simule un examen.

Exemple :

    $ node caporalCli.js simulateExam

### analyzeExam :
Cette commande importe un fichier GIFT et vérifie si le fichier répond aux exigences de SRYEM.

Exemple :

    $ node caporalCli.js analyzeExam

### examProfil :
Cette commande importe un fichier GIFT et génère une analyse statique du fichier.

Exemple :

    $ node caporalCli.js examProfil

### compareExamFiles :
Cette commande importe deux fichiers GIFT et les compare, en affichant les similitudes et différences.

Exemple :

    $ node caporalCli.js compareExamFiles

### importGIFT :
Cette commande permet d'importer un fichier GIFT et de modifier une question.

Exemple :

    $ node caporalCli.js importGIFT

### exportProfil :
Cette commande importe un fichier GIFT, génère une analyse statique et exporte l'analyse dans un fichier .txt.

Exemple :

    $ node caporalCli.js exportProfil

## Système de Permissions

Certaines commandes de **GL02_PlanForYou** nécessitent un contrôle d'accès en fonction des rôles des utilisateurs. Avant d'exécuter des commandes telles que `generateGIFT`, `vCardsGenerate`, `examProfil`, `compareExamFiles`, `importGIFT` et `exportProfil`, vous devez d'abord vous identifier en entrant votre nom.

### Fonctionnement du système :

1. Le programme demande le nom de l'utilisateur pour vérifier ses permissions.
2. Les utilisateurs sont classés en trois rôles :
   - **admin** : Accès complet à toutes les commandes.
   - **prof** : Accès à certaines commandes liées à la gestion des examens.
   - **étudiant** : Accès limité.
3. Le fichier `users.json` contient les noms et rôles des utilisateurs autorisés.
4. Si votre nom et votre rôle sont valides, vous pouvez accéder à la commande.

Si vous n'êtes pas enregistré dans ce fichier, vous ne pourrez pas accéder aux commandes protégées. Il est également possible d'ajouter de nouveaux utilisateurs ou de modifier les rôles existants en modifiant directement ce fichier.