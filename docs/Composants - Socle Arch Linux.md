# Composants du socle Arch Linux

Ces choix s’appliquent à l’image d’installation de Morfmi. Ils ne sont pas des prérequis pour installer le bureau sur une distribution existante. Les instantanés du socle servent à la récupération système, distincte du retour arrière des personnalisations du bureau.

## Noyaux

Morfmi installe `linux`, le noyau standard d’Arch, comme noyau par défaut et `linux-lts` comme noyau de secours. Les deux sont mis à jour depuis les dépôts officiels d’Arch. L’entrée `linux-lts` doit rester sélectionnable dans GRUB si `linux` ne démarre plus ou présente une régression. Elle démarre le même système et ne remplace pas la restauration d’un instantané.

## Firmwares et microcode

Morfmi vise les ordinateurs de bureau et portables x86-64 courants. Le socle conserve `linux-firmware` et le microcode adapté au processeur (`intel-ucode` ou `amd-ucode`). Aucun paquet du menu « Additional firmware » d’Archinstall n’est sélectionné par défaut.

## Réseau

Morfmi utilise NetworkManager (`networkmanager`) avec le backend Wi-Fi standard d’Archinstall pour gérer les connexions Ethernet et Wi-Fi. Les réglages restent accessibles avec `nmcli` depuis la console, sans bureau ni IA. L’agent peut aider au diagnostic, mais n’a pas accès par défaut aux secrets Wi-Fi ni le droit de modifier une connexion active.

## Démarrage

**Chargeur retenu sous réserve de validation : GRUB avec `grub-btrfs`.** Le profil de partitionnement Btrfs par défaut d’Archinstall intègre `grub-btrfs` lorsque GRUB et les instantanés Snapper sont sélectionnés. Morfmi réutilise cette intégration plutôt que de maintenir son propre générateur d’entrées de secours.

Avant de figer le profil, vérifier en VM, avec et sans LUKS2, qu’un instantané créé avant une mise à jour est accessible depuis le menu GRUB et permet de retrouver un système fonctionnel sans IA. La vérification doit couvrir le déverrouillage de la racine chiffrée et la compatibilité du noyau et de l’initramfs avec l’état restauré, notamment si `/boot` est sur une partition séparée.

## Stockage, chiffrement et restauration

- **Stockage : Btrfs (`btrfs-progs`).** Les instantanés permettent de revenir à un état précédent sans réinstaller le système.
- **Chiffrement : LUKS2 (`cryptsetup`), au choix à l’installation.** Si l’utilisateur choisit de chiffrer ses données, Btrfs est installé sur le volume LUKS2. Sinon, le système utilise Btrfs sans chiffrement.
- **Restauration : `snapper` et `snap-pac`.** Snapper gère les instantanés ; `snap-pac` déclenche leur création autour des transactions de paquets sur les périmètres configurés. La récupération doit rester utilisable sans IA. Un instantané local ne remplace pas une sauvegarde.
