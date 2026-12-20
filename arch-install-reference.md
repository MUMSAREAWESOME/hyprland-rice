# Install Reference

> This is my personal reference.
> This guide only covers UEFI systems btw

### Connect to the internet

```bash
iwctl device list
iwctl station <device name> scan
iwctl station <device name> get networks
iwctl station <device name> connect <network name>
```

### Partition the drives

```bash
lsblk # Or fdisk -l
cfdisk /dev/<storage device name>
```

### Make file systems/swap

Create:

```bash
mkfs.fat --F 32 /dev/<storage device name><partition>
mkfs.ext4 /dev/<storage device name><partition>
mkswap /dev/<storage device name><partition>
```

Mount:

```bash
mount /dev/<storage device name><partition> /mnt # This has to be ur root fs
mount --mkdir /dev/<storage device name><partition> /mnt/boot # EFI part
swapon /dev/<storage device name><partition>
```

> NOTE: If you want a seperate home part you need to mount that and make it as well (mount it to /home)

### Install base system and make the fstab

```bash
pacstrap -K /mnt base linux-firmware <amd or intel>-ucode sudo networkmanager git base-devel nano

genfstab -U /mnt >> /mnt/etc/fstab
```

## Chroot into the new system

```bash
arch-chroot /mnt
```

### Setup system

```bash
# Time
ln -sf /usr/share/zoneinfo/Brisbane/Australia /etc/localtime
hwclock --systohc

# Locale
nano /etc/locale.gen # Choose ur locales
locale-gen
echo "LANG=<locale name (i.e. en_US)>.UTF-8" > /etc/locale.conf

# Keymap
echo "KEYMAP=<keymap (i.e. us)>" > /etc/vconsole.conf

# Hostname
echo "<hostname>" > /etc/hostname

# Account and sudo
passwd # Set the root password
useradd -m -G wheel <username>
passwd <username>
EDITOR=<editor name (i.e. nano, helix, vim, etc.)> visudo # Uncomment the wheel line
```

### Bootloader

```bash
pacman -S grub efibootmgr

grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB # Note for if your bootloader dont work append the --removable flag
grub-mkconfig -o /boot/grub/grub.cfg
```

### Setup the rest of system

```bash
su <username> && cd /home/<username>
```

Setup the AUR:

```bash
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
cd ..
```

Install dependencies for my rice and clone the rice repo:

```bash
sudo pacman -S umbriel luciole noctalia kitty fish starship superfile kew librewolf sddm ufw
yay -S bibata-cursor-theme

git clone https://github.com/MUMSAREAWESOME/hyprland-rice

bash -c "$(curl -fsSL https://raw.githubusercontent.com/keyitdev/sddm-astronaut-theme/master/setup.sh)" # Install astronaut theme. Make sure you  select hypeland kath

gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark' # Dark mode
```

Firewall setup:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit ssh
sudo ufw enable
```

Activate services:

```bash
sudo systemctl enable --now ufw.service
sudo systemctl enable NetworkManager sddm
```

### Exit

```bash
exit && exit
umount -R /mnt
reboot
```
