# Marsian : Debian sur Marsboard A20

Ce projet vise à préparer une carte SD contenant un système Debian pour la
**HAOYU Electronics Marsboard équipée d'un Allwinner A20**. Ce guide construit
une image Debian minimale en architecture `armhf`, sans interface graphique.

> **État du guide : expérimental, non validé sur la carte.** Le noyau Linux
> possède un arbre matériel pour cette Marsboard, mais nous n'avons pas encore
> identifié d'amorceur U-Boot prêt à l'emploi et vérifié pour ce modèle. Les
> étapes ci-dessous préparent l'image ; un U-Boot compatible est nécessaire
> pour obtenir une carte amorçable. Ne pas supposer que le démarrage fonctionne
> avant de l'avoir testé sur la carte.

## 1. Comprendre les éléments

Au démarrage, la ROM du A20 cherche un premier programme sur la carte SD.
Celui-ci initialise notamment la mémoire, puis lance U-Boot. U-Boot charge le
noyau Linux, son disque initial et un *device tree* (DTB) décrivant la carte.
Le noyau monte ensuite le système de fichiers Debian.

- Debian : version 13 « trixie », architecture `armhf` (ARM 32 bits).
- Noyau : paquet Debian `linux-image-armmp`.
- DTB visé : `sun7i-a20-haoyu-marsboard.dtb`.
- Amorçage : SPL et U-Boot compatibles avec la Marsboard **A20**, capables de
  lire ext4 et une configuration `extlinux.conf`.

Attention : `Marsboard_A10_defconfig` vise une carte A10 et
`marsboard_defconfig` vise une carte i.MX6. Aucun des deux ne doit être utilisé
pour cette carte A20. Les fichiers d'une autre carte A20 ne sont pas
automatiquement compatibles : la mémoire et les périphériques peuvent différer.
Le [paquet Debian u-boot-sunxi](https://packages.debian.org/trixie/armhf/u-boot-sunxi/filelist)
ne liste pas de binaire explicitement destiné à la Marsboard A20.

## 2. Matériel et prérequis

- Une Marsboard A20, son alimentation adaptée et une carte SD de **8 Go ou
  plus**.
- Un PC Linux x86-64 sous Debian 13, avec accès Internet, lecteur SD, droits
  `sudo` et au moins 8 Go libres. Les commandes suivantes s'exécutent sur ce PC,
  sauf indication contraire.
- Pour diagnostiquer le démarrage : un adaptateur série USB-TTL compatible avec
  les niveaux électriques de la carte. Vérifier le brochage et la tension dans
  la documentation de votre révision avant de raccorder GND, TX et RX ; ne pas
  raccorder l'alimentation de l'adaptateur sans vérification. La console
  attendue est à **115200 bauds, 8N1**, sans contrôle de flux.
- Un fichier `u-boot-sunxi-with-spl.bin` **validé pour cette carte**, ainsi que
  la confirmation qu'il prend en charge ext4 et `extlinux.conf`. Son obtention
  reste à documenter ; demander la référence exacte de la carte et les éventuels
  fichiers ou supports d'origine avant de choisir ou de construire U-Boot.

Ne pas utiliser une image fournisseur ancienne comme si elle était maintenue ou
de provenance vérifiée. Conserver intacte toute carte d'origine et en faire une
copie avant expérimentation.

## 3. Installer les outils sur le PC

```sh
sudo apt update
sudo apt install debootstrap debian-archive-keyring qemu-user-static \
  binfmt-support parted e2fsprogs util-linux udev
```

Le système ARM sera configuré dans un `chroot` grâce à QEMU et `binfmt_misc`.
Vérifier que l'entrée ARM est active :

```sh
cat /proc/sys/fs/binfmt_misc/qemu-arm
```

L'entrée doit indiquer `enabled` et inclure `F` dans `flags` pour que
l'interpréteur enregistré reste accessible dans le `chroot`. Si elle est
absente ou désactivée, vérifier la configuration de `qemu-user-binfmt` et de
`systemd-binfmt`, puis contrôler à nouveau. Ne pas continuer sans cette
prise en charge.

## 4. Créer le disque virtuel

Ces commandes créent un **nouveau fichier** `marsian-trixie-armhf.img` de
4 Gio dans le répertoire courant. Vérifier qu'aucun fichier précieux ne porte
ce nom : `truncate` modifierait un fichier existant. L'image tient sur une
carte d'au moins 8 Go, mais le système utilisera d'abord seulement les 4 Gio
de l'image.

Exécuter les commandes de cette section et des suivantes dans le **même
terminal**, afin de conserver les variables :

```sh
IMAGE="$PWD/marsian-trixie-armhf.img"
MNT="$PWD/marsian-mount"
test ! -e "$IMAGE" || { echo "Le fichier existe déjà : $IMAGE"; exit 1; }
mkdir -p "$MNT"
truncate -s 4G "$IMAGE"
LOOP=$(sudo losetup --find --show --partscan "$IMAGE")
echo "Disque virtuel : $LOOP"
```

Créer une table MBR et une partition ext4. Les 8 premiers Mio restent libres
pour l'amorceur Allwinner ; la table GPT n'est pas utilisée car elle chevauche
son emplacement habituel.

```sh
sudo parted --script "$LOOP" mklabel msdos
sudo parted --script "$LOOP" mkpart primary ext4 8MiB 100%
sudo partprobe "$LOOP"
sudo udevadm settle
PART="${LOOP}p1"
lsblk "$LOOP"
sudo mkfs.ext4 -L marsian-root "$PART"
sudo mount "$PART" "$MNT"
```

En cas d'interruption, ne pas supprimer le fichier image ou le répertoire de
montage avant d'avoir démonté les systèmes de fichiers et détaché le
périphérique loop. La section « Nettoyage » décrit la procédure.

## 5. Installer Debian dans l'image

Installer la base Debian et préparer l'exécution des programmes ARM :

```sh
sudo debootstrap --arch=armhf --foreign trixie "$MNT" \
  http://deb.debian.org/debian
sudo cp /usr/bin/qemu-arm-static "$MNT/usr/bin/"
sudo mount --bind /dev "$MNT/dev"
sudo mount -t devpts devpts "$MNT/dev/pts"
sudo mount -t proc proc "$MNT/proc"
sudo mount -t sysfs sysfs "$MNT/sys"
sudo chroot "$MNT" /debootstrap/debootstrap --second-stage
sudo rm -f "$MNT/etc/resolv.conf"
sudo cp -L /etc/resolv.conf "$MNT/etc/resolv.conf"
```

Configurer les dépôts, installer le noyau et quelques outils, puis définir un
mot de passe root **propre à votre installation**. La copie de `resolv.conf`
sert uniquement à accéder aux dépôts depuis le `chroot` ; elle sera remplacée
par la configuration DNS du système cible ci-dessous.

```sh
sudo tee "$MNT/etc/apt/sources.list" >/dev/null <<'EOF'
deb http://deb.debian.org/debian trixie main
deb http://deb.debian.org/debian trixie-updates main
deb http://security.debian.org/debian-security trixie-security main
EOF

echo marsian | sudo tee "$MNT/etc/hostname" >/dev/null
sudo tee "$MNT/etc/hosts" >/dev/null <<'EOF'
127.0.0.1 localhost
127.0.1.1 marsian
::1 localhost ip6-localhost ip6-loopback
EOF

sudo chroot "$MNT" apt update
sudo chroot "$MNT" apt install -y linux-image-armmp systemd-sysv \
  systemd-resolved openssh-server sudo ca-certificates
sudo chroot "$MNT" passwd root
```

Le serveur SSH ne permet normalement pas la connexion root par mot de passe.
Créer un utilisateur et lui attribuer un mot de passe :

```sh
sudo chroot "$MNT" adduser marsian
sudo chroot "$MNT" usermod -aG sudo marsian
```

Activer DHCP sur les interfaces Ethernet et la résolution DNS via systemd :

```sh
sudo mkdir -p "$MNT/etc/systemd/network"
sudo tee "$MNT/etc/systemd/network/20-wired.network" >/dev/null <<'EOF'
[Match]
Name=en* eth*

[Network]
DHCP=yes
EOF
sudo ln -sf /run/systemd/resolve/stub-resolv.conf "$MNT/etc/resolv.conf"
sudo chroot "$MNT" systemctl enable systemd-networkd systemd-resolved ssh
```

Configurer le montage de la racine par UUID, indépendant du nom du lecteur :

```sh
ROOT_UUID=$(sudo blkid -s UUID -o value "$PART")
test -n "$ROOT_UUID" || { echo "UUID introuvable"; exit 1; }
echo "UUID=$ROOT_UUID / ext4 defaults,noatime 0 1" | \
  sudo tee "$MNT/etc/fstab" >/dev/null
```

## 6. Préparer le démarrage Linux

Identifier la version du noyau installé et localiser son DTB. Vérifier les
résultats avant de continuer : si le DTB est absent, **s'arrêter**, plutôt que
d'utiliser celui d'une autre carte.

```sh
ls "$MNT"/boot/vmlinuz-*
find "$MNT/usr/lib" "$MNT/boot" -name sun7i-a20-haoyu-marsboard.dtb -print
```

Renseigner ci-dessous la version exacte affichée après `vmlinuz-`, puis
construire la configuration extlinux pour cette version. Si plusieurs DTB
existent, choisir celui du même paquet et de la même version que le noyau.
Remplacer également le chemin d'exemple par le chemin affiché par `find` :

```sh
KVER='VERSION_EXACTE_DU_NOYAU'
DTB="$MNT/usr/lib/linux-image-$KVER/allwinner/sun7i-a20-haoyu-marsboard.dtb"
test -f "$MNT/boot/vmlinuz-$KVER" && \
test -f "$MNT/boot/initrd.img-$KVER" && \
test -f "$DTB" || { echo "Noyau, initrd ou DTB introuvable"; exit 1; }
sudo mkdir -p "$MNT/boot/extlinux" "$MNT/boot/dtb-$KVER"
sudo cp "$DTB" "$MNT/boot/dtb-$KVER/"
sudo tee "$MNT/boot/extlinux/extlinux.conf" >/dev/null <<EOF
DEFAULT debian
TIMEOUT 30
LABEL debian
  MENU LABEL Debian Marsboard A20
  LINUX /boot/vmlinuz-$KVER
  INITRD /boot/initrd.img-$KVER
  FDT /boot/dtb-$KVER/sun7i-a20-haoyu-marsboard.dtb
  APPEND root=UUID=$ROOT_UUID rootwait rw console=tty0 console=ttyS0,115200
EOF
```

Cette configuration référence une version précise : après une mise à jour du
noyau, copier le DTB correspondant et mettre à jour les trois chemins dans
`/boot/extlinux/extlinux.conf` **avant de redémarrer**. Conserver l'ancien
noyau et une entrée de secours tant que le nouveau n'a pas démarré.

## 7. Nettoyer et installer l'amorceur

Sortir proprement du système de fichiers et libérer le disque virtuel :

```sh
sudo rm "$MNT/usr/bin/qemu-arm-static"
sync
sudo umount "$MNT/sys"
sudo umount "$MNT/proc"
sudo umount "$MNT/dev/pts"
sudo umount "$MNT/dev"
sudo umount "$MNT"
sudo losetup -d "$LOOP"
```

Si un montage n'a pas été effectué ou a déjà été démonté, contrôler l'état
avec `findmnt -R "$MNT"` et ne démonter que les points encore présents, du plus
profond au plus haut. Ne pas détacher le loop tant qu'il est utilisé.

**Point bloquant :** ne poursuivre que lorsque le fichier SPL + U-Boot a été
identifié et validé pour la Marsboard A20. Sa taille ne doit pas dépasser
l'espace disponible entre l'offset de 8 Kio et le début de partition à 8 Mio.
Avec un fichier adapté, son installation dans l'**image**, pas directement sur
le disque du PC, est :

```sh
UBOOT='/chemin/vers/u-boot-sunxi-with-spl.bin'
test -f "$UBOOT" && test "$(stat -c %s "$UBOOT")" -le 8380416 || \
  { echo "Amorceur absent ou trop volumineux"; exit 1; }
dd if="$UBOOT" of="$IMAGE" bs=1024 seek=8 conv=notrunc status=progress
sync
```

L'offset de 8 Kio est celui documenté par
[U-Boot pour les cartes Allwinner](https://docs.u-boot.org/en/latest/board/allwinner/sunxi.html).
La présence d'un fichier à cet emplacement ne prouve pas sa compatibilité.

## 8. Écrire l'image sur la carte SD

**Danger : l'écriture efface entièrement le contenu du périphérique choisi.**
Insérer la carte et identifier son disque entier grâce à sa taille et son
modèle :

```sh
lsblk -o NAME,PATH,SIZE,MODEL,TRAN,MOUNTPOINTS
```

Démonter toutes les partitions de cette carte via le gestionnaire de disques
ou `umount`. Vérifier une seconde fois son nom. Remplacer l'exemple ci-dessous
par le **disque entier**, par exemple `/dev/sdX` ou `/dev/mmcblkX`, jamais par
une partition comme `/dev/sdX1` ni par le disque système :

```sh
SD=/dev/REMPLACER_PAR_LE_DISQUE_SD
lsblk -o NAME,PATH,SIZE,MODEL,TRAN,MOUNTPOINTS "$SD"
# Après vérification explicite du disque et de l'absence de partitions montées :
sudo dd if="$IMAGE" of="$SD" bs=4M conv=fsync status=progress
sync
```

Éjecter la carte avec l'outil du bureau, ou avec `sudo eject "$SD"` si le
lecteur le permet, puis l'insérer dans la Marsboard hors tension.

## 9. Premier démarrage et diagnostic

1. Raccorder la console série et, si possible, Ethernet ; ouvrir un terminal
   série à 115200 8N1. Mettre ensuite la carte sous tension.
2. Observer les messages du SPL puis de U-Boot, la détection de la SD et la
   lecture d'`extlinux.conf`. Enfin, le noyau doit afficher ses messages et
   présenter une invite de connexion.
3. Se connecter localement avec l'utilisateur `marsian`, puis vérifier :

   ```sh
   uname -a
   cat /etc/os-release
   tr -d '\0' </proc/device-tree/model; echo
   lsblk -f
   ip address
   ```

4. Si Ethernet a obtenu une adresse, se connecter depuis le PC avec
   `ssh marsian@ADRESSE_IP`, puis installer les mises à jour avec
   `sudo apt update && sudo apt upgrade`. Respecter la consigne de mise à jour
   d'extlinux de la section 6 avant de redémarrer.

Si rien n'apparaît, vérifier alimentation, brochage série et amorceur. Si
U-Boot démarre mais pas Debian, relever ses messages : absence de fichier,
DTB incorrect, erreur de chargement ou impossibilité de monter la racine
orientent vers des problèmes différents. Le fonctionnement de HDMI, Ethernet,
USB et SATA reste à vérifier sur la carte réelle.

## Références

- [Device tree Marsboard A20 dans Linux 6.12](https://github.com/torvalds/linux/blob/v6.12/arch/arm/boot/dts/allwinner/sun7i-a20-haoyu-marsboard.dts)
- [Paquet Debian linux-image-armmp](https://packages.debian.org/trixie/linux-image-armmp)
- [Documentation U-Boot Allwinner](https://docs.u-boot.org/en/latest/board/allwinner/sunxi.html)
- [Format de démarrage extlinux dans U-Boot](https://docs.u-boot.org/en/v2025.01/develop/distro.html)
- [Installation Debian depuis un autre système Unix/Linux](https://www.debian.org/releases/trixie/armhf/apds03.en.html)
- [Ancienne page linux-sunxi MarsBoard A20](https://linux-sunxi.org/MarsBoard_A20) (disponibilité variable).
