# Choisir les composants du socle de l’image d’installation

Cet arbre sert à décider quels composants inclure dans le **socle Arch Linux de l’image ISO**, pas à définir les prérequis du bureau. On part du rôle à remplir, pas du nom d’un paquet. Pour chaque rôle, on retient une solution ou on n’ajoute rien. Une solution peut déjà être fournie par Arch ou nécessiter un ou plusieurs paquets.

Les décisions sont détaillées dans [les composants du socle Arch Linux](Composants%20-%20Socle%20Arch%20Linux.md).

## Arbre de décision

1. **Quel est le rôle du composant ?** Décrire en une phrase ce qu’il doit assurer dans le système et préciser les exigences qui en découlent : matériel pris en charge, interactions avec le reste du socle et fonctionnement attendu en cas de panne.
2. **Ce rôle est-il essentiel au socle de l’image ?**
   - **Non** → ne rien installer pour ce rôle. Passer au composant suivant.
   - **Oui** → vérifier si un composant déjà présent remplit ce rôle. Le compter parmi les options, puis passer à la question 3.
3. **L’utilisateur doit-il pouvoir modifier le comportement de ce composant avec l’aide de l’IA ?** Le choix du paquet reste du ressort de Morfmi ; la question porte sur les réglages que l’utilisateur doit pouvoir changer.
   - **Non** → retenir l’option la plus compatible, simple et robuste, selon les critères communs ci-dessous. Ne pas exiger d’interface destinée à l’agent.
   - **Oui** → préciser les réglages que l’utilisateur doit pouvoir changer. Appliquer les critères communs **et** les critères de personnalisation ci-dessous.

## Critères communs

- **Compatibilité** — L’option couvre-t-elle le matériel et les logiciels visés ? S’intègre-t-elle aux autres composants retenus ?
- **Simplicité** — Peut-on s’appuyer sur les fonctions natives et les paquets officiels d’Arch, sans script, patch ou dépôt Morfmi à maintenir ?
- **Robustesse** — Les mises à jour passent-elles par les dépôts Arch ? En cas de panne, peut-on retrouver un système utilisable sans recours à l'IA ?

## Critères supplémentaires pour la personnalisation assistée

- **Configuration** — Les comportements voulus sont-ils réglables, de préférence de façon déclarative, sans réécrire le composant ni contourner son fonctionnement ?
- **Documentation et permissions** — Les réglages, valeurs et interfaces sont-ils documentés pour la version utilisée ? L’agent peut-il agir sans recevoir plus de droits que nécessaire ?
- **Validation et retour arrière** — Peut-on distinguer les valeurs par défaut des préférences, examiner et valider un changement avant de l’appliquer, puis l’annuler si besoin ? Le comportement configuré fonctionne-t-il sans IA ?

Pour chaque rôle, noter la décision : **aucun paquet à ajouter** ou **solution retenue**, avec la raison déterminante.
