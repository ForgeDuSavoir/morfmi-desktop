# Architecture de Morfmi Desktop

## Le bureau sur une distribution existante

Morfmi fournit le même environnement de bureau sur les distributions ciblées : Arch Linux, Fedora, Debian, Ubuntu et leurs dérivées. Arch est la première cible d’intégration. Ces familles ne constituent pas une liste de versions prises en charge : le support devra être établi pour les versions et dérivées effectivement testées.

Le bureau ne choisit pas le partitionnement, le chiffrement, le chargeur de démarrage ni la stratégie de mise à jour de la distribution hôte. Sur Arch, Hyprland, Quickshell et le portail de bureau Hyprland proviennent du dépôt officiel `Extra`, sans dépendre de l’AUR.

## L’image d’installation basée sur Arch Linux

L’image ISO est une autre façon de livrer le même bureau. Elle l’intègre à une installation minimale d’Arch Linux afin que l’utilisateur n’ait pas à choisir et configurer un socle séparément.

Les mises à jour du socle et des composants issus d’Arch passent par les dépôts officiels, sans attendre une publication de Morfmi. Ce profil prévoit une procédure de récupération utilisable sans IA pour les incidents qui touchent le socle, par exemple une mise à jour qui empêche le démarrage.

Les choix de démarrage, de stockage, de chiffrement et de restauration système propres à l’image sont détaillés dans [les composants du socle Arch Linux](Composants%20-%20Socle%20Arch%20Linux.md).

## Session graphique : Wayland

Morfmi retient Wayland pour sa session graphique, notamment pour la mise à l’échelle fractionnaire et parce qu’un client ordinaire n’a pas, par défaut, un accès global aux fenêtres, à l’écran et aux entrées de la session.

### Compositeur : Hyprland

Morfmi retient Hyprland comme compositeur Wayland. L’utilisateur doit pouvoir changer la logique selon laquelle les fenêtres s’organisent, pas seulement leur apparence, leurs raccourcis ou leurs règles de placement. Hyprland permet de choisir entre plusieurs modes de disposition par configuration, sans remplacer le compositeur.

La version intégrée devra permettre de passer d’une disposition à défilement horizontal à une disposition sans défilement par un réglage documenté, de préférence sans extension.

### Shell de bureau : Quickshell

Morfmi retient Quickshell pour livrer un shell minimaliste mais prêt à l’emploi. L’utilisateur peut modifier ou étendre le shell en QML lorsque les réglages existants ne suffisent pas, sans devoir contourner les limites d’un autre shell.

Les réglages documentés restent la voie privilégiée pour les personnalisations courantes. Une modification du QML relève d’une extension du shell et reste soumise aux mêmes exigences de vérification et de retour arrière.

### Organisation du travail

Le `fit-scroller`, le `session-manager`, les bureaux dynamiques et les *scratchpads* font partie du bureau de base et fonctionnent sans IA. Voir la [philosophie de gestion des fenêtres, bureaux et contextes](Philosophie%20-%20Gestion%20des%20fen%C3%AAtres%2C%20bureaux%20et%20contextes.md) pour le rôle de chacun.

## Personnalisation du bureau par l’agent IA

Morfmi prévoit de fournir le cadre d’intégration (*harness*), sans embarquer de modèle d’IA. Ce cadre comprend :

- **Une interface** pour exprimer le comportement souhaité, examiner les changements proposés et décider de leur application.
- **Des skills et des prompts** pour guider l’agent vers les réglages, outils et méthodes de validation propres à Morfmi.
- **Des garde-fous** pour borner les opérations autorisées et vérifier les changements avant leur application.
- **Des évaluations (*evals*)** pour tester le comportement de l’agent sur des scénarios représentatifs, y compris les demandes hors périmètre et les régressions. Elles servent à mesurer la fiabilité du cadre, pas à remplacer les garde-fous.

L’agent passe par des interfaces explicites dont la documentation décrit les réglages, les valeurs acceptées, les commandes et les événements disponibles dans la version utilisée. Il peut ainsi vérifier qu’une capacité existe et comment l’utiliser, au lieu de deviner un nom de réglage, de s’appuyer sur une option obsolète ou d’inventer une commande. Si la capacité manque, l’agent le signale plutôt que de simuler des clics ou des frappes : ces interactions peuvent viser la mauvaise fenêtre ou ne plus fonctionner après une mise à jour.

La documentation réduit le risque d’erreur ; ce sont les permissions qui en limitent les conséquences. L’agent ne doit avoir accès qu’aux opérations nécessaires à la personnalisation, sans pouvoir lire le contenu d’autres fenêtres ni leur envoyer des entrées par défaut. Wayland aide à poser cette limite dans la session graphique, mais ne restreint pas à lui seul les commandes que l’agent peut lancer ni les fichiers qu’il peut modifier.

Même un réglage valide peut produire un résultat non souhaité, par exemple rendre le bureau difficile à utiliser. Les changements doivent donc rester examinables et validables avant application.

## Retour arrière des changements du bureau

Morfmi doit pouvoir rétablir l’état antérieur des réglages et des automatisations qu’il modifie, depuis une console, sans session graphique ni IA. Ce retour arrière ne dépend ni de Btrfs ni des instantanés système. Il ne couvre pas les mises à jour de la distribution hôte ni la restauration des données personnelles.

Pour les automatisations qui nécessitent un service, le périmètre initial se limite aux services du compte utilisateur. Les unités `systemd --user` sont une piste d’implémentation, pas une dépendance arrêtée. L’agent ne doit pas créer ni modifier de services système.
