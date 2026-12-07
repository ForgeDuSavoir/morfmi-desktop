# Philosophie — Personnalisation avec l’IA

Morfmi vise à rendre le bureau hautement personnalisable sans faire porter à l’utilisateur la complexité de sa configuration.

L’IA aide l’utilisateur à préciser ce qu’il veut, à trouver une réponse technique et à configurer le bureau en conséquence. Comme ses réponses peuvent varier et que ses actions peuvent affecter la sécurité ou la stabilité du système, Morfmi fournit les outils nécessaires pour limiter ces risques.

## Choisir le comportement, pas son implémentation

Morfmi distingue la **liberté d’usage** — choisir l’apparence et le comportement de son bureau — de la **liberté de choisir ses outils**. Le projet privilégie la première : Morfmi choisit des composants cohérents, et l’utilisateur décide comment il veut travailler.

Par exemple, pour choisir entre des fenêtres flottantes, une disposition en mosaïque ou une disposition à défilement, l’utilisateur ne devrait pas avoir à comparer KDE Plasma, GNOME, Hyprland et Niri. Morfmi retient Hyprland et cherche à offrir ces comportements par la configuration, dans la limite de ce que le compositeur permet.

## Configurer avant de développer

Pour éviter de produire du code inutile ou fragile, l’agent cherche d’abord un réglage existant, puis une combinaison de composants qui savent déjà communiquer. On privilégie les outils simples et ouverts dont les réglages, commandes et événements sont documentés et utilisables sans adaptateur maison. Une configuration déclarative est préférable quand elle permet de lire le résultat souhaité sans avoir à suivre une suite de commandes. Si les outils ne permettent pas d’obtenir proprement le comportement demandé, l’agent doit expliquer la limite plutôt que produire une solution fragile.

## Fournir le cadre, pas le modèle

Morfmi fournit le cadre d’intégration de l’agent (le *harness*), pas le modèle d’IA. L’interface sert à exprimer un besoin et à examiner les changements. Les prompts et les *skills* guident l’agent vers les capacités réelles du bureau. Les garde-fous limitent ce qu’il peut faire ; les évaluations (*evals*) vérifient son comportement sur des cas représentatifs sans se substituer à ces limites.

Les changements doivent être examinables, validables avant application et réversibles, même si la session graphique ne démarre plus. Les permissions ne doivent pas dépendre du seul respect des consignes par le modèle. Voir [l’architecture du cadre IA](Architecture.md#personnalisation-du-bureau-par-lagent-ia).

