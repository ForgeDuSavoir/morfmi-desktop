
## Organiser le bureau autour du travail

Le point de départ de Morfmi est l’ergonomie du bureau, pas sa personnalisation. Le bureau doit aider à passer d’une tâche à l’autre et à reprendre une activité sans avoir à chercher ses fenêtres, réorganiser son écran ou préparer des bureaux à l’avance. 

La plupart des environnements de bureau sont pensés autour du fonctionnement du système en premier :
- Ouvrir *tel logiciel*
- Ouvrir ou aller sur *tel bureau*
- Déplacer ou redimensionner *tel fenêtre*
- etc

Et ils proposent beaucoup d'options pour que l'utilisateur puisse obtenir le résultat voulu quel que soit son cas d'usage.
Le problème : l'utilisateur doit faire constamment des petites actions pour gérer son environnement.

Le travail s'organise toujours autour de deux notions :
- le contexte : l'activité, le projet ou le domaine concerné ;
- la tâche : l'action concrète en cours.

Le contexte répond à la question : « sur quoi suis-je en train de travailler ? »
La tâche répond à la question : « qu'est-ce que je suis en train de faire maintenant ? »
Cette distinction doit guider l'organisation de l'espace de travail, des informations et des sessions.

Pour cela, Morfmi Desktop est pensé autour de la manière dont fonctionne l'humain :
- Travailler sur *tel projet* ou dans *tel contexte*
- Accomplir *tel type de tâche*
- Visualiser de *tel manière*
- etc

L'objectif est de permettre une séparation logique du contexte et d'automatiser les micro-gestions.

## Éléments de l'environnement de bureau

Chaque élément doit avoir une responsabilité claire et éviter de recréer inutilement l’organisation déjà fournie par une autre couche.

Cette séparation n’interdit pas les fonctions internes comme les onglets, buffers ou splits lorsqu'elles sont adaptées à un outil. Elle évite qu’une application devienne une seconde organisation globale concurrente de celle du système.

### Fenêtres

Une fenêtre est une surface de travail visible correspondant à une fonction identifiable dans la tâche en cours : écrire, lire, consulter, contrôler, surveiller, produire ou communiquer.

Elle doit rester un élément que le système peut manipuler. Son organisation interne est pertinente lorsqu'elle sert le travail réalisé dans cette fenêtre, mais elle ne doit pas porter à elle seule l’organisation générale des activités.

### Bureaux

Un bureau regroupe les fenêtres qui doivent être affichées ensemble.

Son rôle est spatial :

- séparer des groupes de fenêtres ;
- limiter ce qui est visible à un moment donné ;
- organiser l’affichage d’une tâche ou d’une partie de tâche.

Un bureau ne représente pas nécessairement une activité complète. Une activité ou une session peut utiliser plusieurs bureaux.

### Gestionnaire de fenêtres (et de bureaux)

Le gestionnaire de fenêtres organise l’affichage :

- disposition, position et taille des fenêtres ;
- visibilité et focus ;
- rattachement aux bureaux ;
- passer rapidement d’un bureau à un autre ;
- raccourcis de navigation et de manipulation.

Il doit pouvoir répondre à 2 types de besoins :
1. Avoir quelques bureaux statiques et prévisibles
2. Avoir un groupe de bureaux dynamiques et intuitifs

### Gestionnaire de sessions, de contextes ou d'activités

Le gestionnaire de sessions porte l’organisation logique des tâches actives. Il permet de connaître le contexte et de reprendre, mettre en pause ou arrêter des activités sans absorber les responsabilités propres au gestionnaire de fenêtres ou aux applications.

Là où le bureau est un groupe de fenêtres, la session est un groupe de bureaux avec un contexte connu.
Il gère la separation des bureaux et leur rattachement à une activités ou tâche.

### Barre système

La barre système est un tableau de bord minimal qui affiche les informations utiles quel que soit le travail en cours :

- état du système ;
- session active et autres sessions ouvertes ;
- statuts importants ;
- notifications utiles ;
- informations qui influencent le travail en cours.

Elle doit rester lisible et orientée vers l’attention, pas devenir un catalogue de raccourcis.

### Launcher

Le launcher démarre une action ou ouvre une ressource. Il doit proposer ce qui est pertinent dans le contexte actuel plutôt que présenter indistinctement toutes les possibilités de la machine.

Il peut tenir compte de l’activité, de la session, des outils utiles pour la tâche et des variantes spécifiques d’une même application ou ressource.

### Notifications

Les notifications doivent signaler ce qui mérite une attention réelle sans interrompre inutilement le travail.
