# Composants du socle Arch Linux

Ces choix s’appliquent à l’image d’installation de Morfmi. Ils ne sont pas des prérequis pour installer le bureau sur une distribution existante. Les instantanés du socle servent à la récupération système, distincte du retour arrière des personnalisations du bureau.

## Profil d’installation

L’ISO utilise le profil `Minimal` d’Archinstall pour le socle, puis installe le bureau Morfmi par-dessus. Les composants du bureau sont choisis par Morfmi, sans reprendre la sélection d’applications du profil `Desktop → Hyprland` d’Archinstall.

## Dépôts, miroirs et Pacman

Le socle active les dépôts officiels `core`, `extra` et `multilib`. Les dépôts de test restent désactivés. `multilib` permet d’installer les applications qui ont besoin de bibliothèques 32 bits sans reconfigurer Pacman ; l’activation du dépôt n’installe pas ces bibliothèques à elle seule.

L’installation conserve par défaut la liste de miroirs fournie avec l’ISO, sans imposer de région. Le choix d’une région reste une option avancée.

Pacman conserve les réglages par défaut d’Archinstall : cinq téléchargements simultanés et l’affichage en couleur dans le terminal.

## Noyaux

Morfmi installe `linux`, le noyau standard d’Arch, comme noyau par défaut et `linux-lts` comme noyau de secours. Les deux sont mis à jour depuis les dépôts officiels d’Arch. L’entrée `linux-lts` doit rester sélectionnable dans GRUB si `linux` ne démarre plus ou présente une régression. Elle démarre le même système et ne remplace pas la restauration d’un instantané.

## Firmwares et microcode

Morfmi vise les ordinateurs de bureau et portables x86-64 courants. Le socle conserve `linux-firmware` et le microcode adapté au processeur (`intel-ucode` ou `amd-ucode`). Aucun paquet du menu « Additional firmware » d’Archinstall n’est sélectionné par défaut.

## Pilotes graphiques

L’installation utilise Mesa pour les GPU Intel et AMD et installe automatiquement le pilote Vulkan correspondant au matériel détecté : `vulkan-intel` ou `vulkan-radeon`.

La première ISO vise les cartes NVIDIA Turing et plus récentes. L’installation détecte les cartes compatibles et installe `nvidia-open-dkms` avec les en-têtes de `linux` et de `linux-lts`. La prise en charge doit être vérifiée sur les deux noyaux avant d’être annoncée. Les cartes NVIDIA plus anciennes ne sont pas garanties.

## Réseau

Morfmi utilise NetworkManager (`networkmanager`) avec le backend Wi-Fi standard d’Archinstall pour gérer les connexions Ethernet et Wi-Fi. Les réglages restent accessibles avec `nmcli` depuis la console, sans bureau ni IA. L’agent peut aider au diagnostic, mais n’a pas accès par défaut aux secrets Wi-Fi ni le droit de modifier une connexion active.

## Pare-feu

Morfmi installe et active `firewalld` par défaut. Son intégration avec NetworkManager permet d’appliquer des règles différentes selon la connexion. La politique réseau doit limiter l’exposition sur les réseaux publics sans empêcher la découverte des imprimantes sur les réseaux où elle est autorisée.

## Bluetooth

Morfmi installe `bluez` et `bluez-utils` et active `bluetooth.service` par défaut, pour permettre le jumelage des périphériques sans installation supplémentaire. Le jumelage est aussi accessible depuis la console avec `bluetoothctl`.

## Audio

Morfmi utilise l’option `PipeWire` d’Archinstall, avec `wireplumber` pour gérer les périphériques audio, dont les casques Bluetooth, et `pipewire-pulse` pour les applications compatibles PulseAudio. PipeWire sert aussi au partage d’écran sous Wayland via le portail du bureau.

## Polices

Le socle installe `noto-fonts`, `noto-fonts-emoji` et `noto-fonts-cjk` pour afficher les écritures courantes, les emojis et les textes chinois, japonais et coréens. Liberation et DejaVu ne font pas partie de cette sélection. Si Morfmi fournit sa propre police, elle relève de l’installation du bureau, pas du socle.

## Impression

L’ISO fournit CUPS et un outil graphique de configuration des imprimantes (`system-config-printer`). L’utilisateur n’a pas à installer le service d’impression séparément pour imprimer depuis son bureau. Certaines imprimantes peuvent nécessiter un pilote supplémentaire.

## Profils d’énergie

Sur les machines avec batterie, Morfmi installe et active `power-profiles-daemon` pour proposer des profils d’économie d’énergie, équilibré et, si le matériel le permet, performance, sans profils personnalisés à maintenir.

## Nom de l’ordinateur

L’installation propose `morfmi` comme nom d’hôte par défaut. L’utilisateur peut le modifier pour distinguer sa machine sur le réseau.

## Compte administrateur

L’installation crée un compte personnel autorisé à utiliser `sudo` avec son mot de passe, sans définir de mot de passe pour `root`. Ce compte permet d’administrer et de dépanner le système depuis une console, sans session graphique ni IA. La première ISO ne configure pas de clé U2F pour la connexion dans le parcours guidé ; l’utilisateur peut en configurer une après l’installation.

## Éditeur de secours

L’ISO installe `nano` pour modifier les fichiers de configuration depuis une console, même si la session graphique ne démarre plus.

## Écran de connexion

La première ISO utilise SDDM comme gestionnaire de connexion graphique et sélectionne la session Morfmi par défaut. L’installation du bureau sur une distribution existante ne remplace pas son gestionnaire de connexion.

## Langue et clavier

L’installation propose une langue système d’après la langue choisie dans l’installateur. L’utilisateur peut changer la langue ou sa variante régionale sans devoir choisir l’encodage, qui reste UTF‑8.

La disposition du clavier se choisit indépendamment de la langue et se teste avant toute saisie de mot de passe. La disposition choisie est utilisée par défaut dans la console, le bureau et à l’invite de déverrouillage d’un disque chiffré.

La console texte conserve la police `default8x16` d’Archinstall. Le choix d’une police plus grande reste une option avancée.

## Date et heure

Morfmi conserve la synchronisation automatique de l’horloge par NTP avec `systemd-timesyncd`, activée par défaut par Archinstall. L’installation propose de rechercher et de choisir un fuseau horaire par ville ; si l’étape est ignorée, le système utilise UTC.

## Démarrage

La première ISO requiert un démarrage en mode UEFI 64 bits. Le BIOS hérité et Secure Boot ne sont pas pris en charge. Si Secure Boot est activé, il faut le désactiver dans l’UEFI pour démarrer sur l’ISO puis sur le système installé. Ces limites ne s’appliquent pas au bureau installé sur une distribution existante.

**Chargeur retenu sous réserve de validation : GRUB avec `grub-btrfs`.** Le profil de partitionnement Btrfs par défaut d’Archinstall intègre `grub-btrfs` lorsque GRUB et les instantanés Snapper sont sélectionnés. Morfmi réutilise cette intégration plutôt que de maintenir son propre générateur d’entrées de secours. Le démarrage utilise des fichiers noyau et initramfs séparés, sans image de démarrage unifiée (UKI). L’installation sur disque interne enregistre une entrée GRUB dans le firmware UEFI, sans utiliser le mode « emplacement amovible » d’Archinstall. Plymouth reste désactivé sur la première ISO ; l’invite de déverrouillage LUKS2 reste en mode texte.

Avant de figer le profil, vérifier en VM, avec et sans LUKS2, qu’un instantané créé avant une mise à jour est accessible depuis le menu GRUB et permet de retrouver un système fonctionnel sans IA. La vérification doit couvrir le déverrouillage de la racine chiffrée et la compatibilité du noyau et de l’initramfs avec l’état restauré, notamment si `/boot` est sur une partition séparée.

## Mémoire et swap

Morfmi conserve le réglage par défaut d’Archinstall : swap sur zram (`zram-generator`) avec la compression `zstd`, sans swap sur disque. Cela limite la pression mémoire sans réserver d’espace disque. Zram seul ne permet pas l’hibernation.

## Stockage, chiffrement et restauration

L’installation guidée de la première ISO utilise un disque entier. L’utilisateur sélectionne explicitement le disque cible et confirme son effacement avant le partitionnement. Le parcours guidé ne propose pas de cohabitation avec un autre système sur ce même disque.

- **Stockage : Btrfs (`btrfs-progs`), sans LVM.** Btrfs repose directement sur la partition ou sur le volume LUKS2 si le chiffrement est choisi. Le profil reprend les sous-volumes standard d’Archinstall : `@` pour `/`, `@home` pour `/home`, `@log` pour `/var/log` et `@pkg` pour `/var/cache/pacman/pkg`. Ils partagent l’espace disponible. La compression `compress=zstd` est activée par défaut, sans désactiver la copie sur écriture. Restaurer un instantané de la racine ne restaure ni les dossiers personnels, ni les journaux, ni le cache des paquets.
- **Chiffrement : LUKS2 (`cryptsetup`), désactivé par défaut et activable à l’installation.** Si l’utilisateur choisit de chiffrer ses données, Btrfs est installé sur le volume LUKS2. Le disque se déverrouille au démarrage avec une phrase de passe dédiée, distincte du mot de passe de session. Sinon, le système utilise Btrfs sans chiffrement.
- **Restauration : `snapper` et `snap-pac`.** Les instantanés automatiques couvrent uniquement la racine `/`, pas `/home`. Morfmi ajoute `snap-pac` pour créer des instantanés avant et après les transactions de paquets. Les instantanés périodiques de Snapper sont désactivés ; la création manuelle reste possible et le nettoyage automatique reste actif. La récupération doit rester utilisable sans IA. Un instantané local ne remplace pas une sauvegarde.
