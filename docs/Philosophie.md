# Philosophie de Morfmi

## L’ambition : un système qui s’adapte à l’utilisateur

Morfmi veut rendre la personnalisation du bureau accessible sans demander à l’utilisateur de devenir administrateur système. L’objectif est de partir d’un bureau prêt à l’emploi, puis de l’adapter à sa façon de travailler sans avoir à apprendre comment il est construit.

Le projet privilégie la **liberté d’usage** : choisir ce que le système fait et comment il se comporte. Elle se distingue de la **liberté d’implémentation** : choisir les outils qui produisent ce comportement. Par exemple, l’utilisateur doit pouvoir décider quand ses notifications l’interrompent sans devoir comparer plusieurs gestionnaires de notifications. Morfmi fournit un ensemble cohérent de composants de bureau : il ne bloque pas leur remplacement, mais n’en fait pas une étape de la personnalisation. Ce choix ne s’étend pas à la distribution hôte.

## Les principes fondamentaux 

- **Opinionated foundations** — Des fondations techniques soigneusement sélectionnées et imposées.
- **Personalized behavior** — Des comportements adaptés aux besoins de chaque utilisateur.
- **Configuration over code** — La configuration plutôt que le développement.
- **Composition over reinvention** — L'assemblage plutôt que la réinvention.
- **Native interoperability** — Exploiter les interfaces existantes plutôt qu'en créer de nouvelles.
- **Declarative by design** — Privilégier les technologies déclaratives.
- **AI for construction, not execution** — L'IA façonne le système, mais son fonctionnement quotidien ne dépend pas d'elle.

## Les moyens : des choix au service de cette ambition

### Séparer les choix du bureau de ceux du socle

Morfmi s’appuie sur les composants existants de Linux sans imposer une distribution à qui en utilise déjà une. Pour qui ne souhaite pas faire ce choix, l’image ISO fournit le même bureau avec un socle sélectionné pour sa compatibilité, la simplicité de ses mises à jour et ses possibilités de récupération.

### Privilégier des outils simples, ouverts et combinables

Dans l’esprit des outils Unix et de l’approche *suckless*, le projet privilégie des composants aux responsabilités claires, avec peu de couches techniques. Le but n’est pas d’avoir le moins de fonctionnalités possible, mais de réduire ce qu’il faut comprendre et maintenir pour les faire fonctionner ensemble. Pour qu’un agent puisse utiliser un outil de façon fiable, le code ouvert ne suffit pas : ses réglages, commandes et événements doivent être documentés, et ses interfaces doivent permettre de le piloter ou de le combiner avec d’autres outils sans adaptateur maison.

### Décrire le résultat plutôt que programmer son obtention

Pour répondre à un besoin, on cherche d’abord un réglage existant, puis une combinaison de composants qui savent déjà communiquer. On privilégie les configurations déclaratives qui décrivent l’état ou le comportement voulu plutôt qu’une suite de commandes à rejouer. Un outil est moins adapté si chaque demande courante se traduit par un script à maintenir. Si les possibilités de configuration ne suffisent pas, mieux vaut expliquer la limite que promettre une solution fragile.

### Utiliser l’IA pour personnaliser, pas pour faire tourner le système

L’agent IA sert à traduire un besoin formulé par l’utilisateur en changements de configuration. Il prend en charge la complexité technique sans décider à la place de l’utilisateur du comportement souhaité. Une fois les changements appliqués, le système doit continuer à fonctionner sans agent ni accès à un modèle.

Pour que cette délégation soit fiable, les outils doivent permettre d’examiner les changements, de les valider avant leur application et de revenir à une configuration fonctionnelle sans dépendre de l’IA, de la session graphique ni d’instantanés du système. La documentation aide l’agent à distinguer ce que le système sait faire de ce qu’il suppose possible. Les permissions limitent les effets d’une erreur : connaître une interface ne doit pas donner à l’agent le droit d’utiliser toutes ses capacités. Voir [l’application de ce principe au bureau](Architecture.md#personnalisation-du-bureau-par-lagent-ia).

## Trancher entre deux options

Partir de la responsabilité du composant dans le système final. Les cas concrets servent à vérifier les choix, pas à définir seuls l’architecture. Pour les choix propres au socle de l’image ISO, voir le [guide de choix des composants du socle](Critères%20de%20décisions%20des%20composants.md).
