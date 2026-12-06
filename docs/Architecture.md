# Architecture de Morfmi OS

## Distribution de base : Arch Linux

Morfmi OS s’appuie sur une installation minimale d’Arch Linux pour assembler son propre bureau sans environnement préinstallé. Hyprland, Quickshell et le portail de bureau Hyprland proviennent du dépôt officiel `Extra`, sans dépendre de l’AUR.

Les mises à jour du socle et de ces composants sont installées ensemble via les dépôts officiels d’Arch, sans attendre une publication de Morfmi. Arch étant une distribution à mises à jour continues (*rolling release*), Morfmi doit prévoir une procédure de récupération utilisable sans IA si une mise à jour empêche le bureau de démarrer.

## Session graphique : Wayland

Morfmi OS retient Wayland pour sa session graphique, notamment pour la mise à l’échelle fractionnaire et parce qu’un client ordinaire n’a pas, par défaut, un accès global aux fenêtres, à l’écran et aux entrées de la session.

### Compositeur : Hyprland

Morfmi OS retient Hyprland comme compositeur Wayland. L’utilisateur doit pouvoir changer la logique selon laquelle les fenêtres s’organisent, pas seulement leur apparence, leurs raccourcis ou leurs règles de placement. Hyprland permet de choisir entre plusieurs modes de disposition par configuration, sans remplacer le compositeur.

La version intégrée devra permettre de passer d’une disposition à défilement horizontal à une disposition sans défilement par un réglage documenté, de préférence sans extension.

### Shell de bureau : Quickshell

Morfmi OS retient Quickshell pour livrer un shell minimaliste mais prêt à l’emploi. L’utilisateur peut modifier ou étendre le shell en QML lorsque les réglages existants ne suffisent pas, sans devoir contourner les limites d’un autre shell.

Les réglages documentés restent la voie privilégiée pour les personnalisations courantes. Une modification du QML relève d’une extension du shell et reste soumise aux mêmes exigences de vérification et de retour arrière.

### Personnalisation du bureau par l’agent IA

L’agent passe par des interfaces explicites dont la documentation décrit les réglages, les valeurs acceptées, les commandes et les événements disponibles dans la version utilisée. Il peut ainsi vérifier qu’une capacité existe et comment l’utiliser, au lieu de deviner un nom de réglage, de s’appuyer sur une option obsolète ou d’inventer une commande. Si la capacité manque, l’agent le signale plutôt que de simuler des clics ou des frappes : ces interactions peuvent viser la mauvaise fenêtre ou ne plus fonctionner après une mise à jour.

La documentation réduit le risque d’erreur ; ce sont les permissions qui en limitent les conséquences. L’agent ne doit avoir accès qu’aux opérations nécessaires à la personnalisation, sans pouvoir lire le contenu d’autres fenêtres ni leur envoyer des entrées par défaut. Wayland aide à poser cette limite dans la session graphique, mais ne restreint pas à lui seul les commandes que l’agent peut lancer ni les fichiers qu’il peut modifier.

Même un réglage valide peut produire un résultat non souhaité, par exemple rendre le bureau difficile à utiliser. Les changements doivent donc rester examinables, validables avant application et réversibles.
