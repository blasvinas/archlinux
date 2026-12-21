# Install Archlinux

## Boot

- Go to the Bios (F2)
  - Disable Secure Boot
  - Enable UEFI boot

- Boot the laptop and hit F12
- Choose USB drive

## Wireless Configuration

- For wireless connection
  - $ iwctl
  - [iwd]# device list
  - [iwd]# station device scan
  - [iwd]# station device get-networks
  - [iwd]# station device connect SSID
  - [iwd]# exit
  - ping google.com

## Disk Configuration

- Check disk configuration running fdisk -l
- fdisk /path_to_disk. For example: fdisk /dev/nvme0n1
- delete any existing partitions if needed typing d and when ask entering the partition number
- You can check the partition table entering p
- If you need to check the partition types enter l (lower case L)
- To change the type of a partition enter t
- To create a new partition enter n
- Create the boot partion:
  - Partition number: 1
  - First sector: 2048
  - Last sector: +1G
  - Type: EFI System
- Create the swap partition
  - Partition number: 2
  - First sector: Accept the default
  - Last sector: +4G
  - Type: Linux swap
- Create the root partition
  - Partition number: 3
  - First sector: accept the defaults
  - Last sector: accept the default
  - Type: Linux root (x86-64)
- Write changes to disk entering w

## Format the partitions

- Format the boot partition running mkfs.fat -F 32 /partition_path
- Format swap partition running mkswap /partition_path
- Format root partition running: mkfs.btrfs /partition_path

## Mount the file systems

- mount /path-root-partition /mnt
- mount --mkdir /path-boot-partition /mnt/boot
- swapon /path-swap-partition

## Install Packages

- pacstrap -K /mnt base linux-zen linux-zen-headers linux-firmware

## Configure fstab

- genfstab -U /mnt >> /mnt/etc/fstab

## chroot

- arch-chroot /mnt

## Install vim

- pacman -S vim

## Locale Configuration

- vim /etc/locale.gen and uncomment en_US.UTF-8 UTF-8
- locale-gen
- echo LANG=en_US.UTF-8 > /etc/locale.conf
- export LANG=en_US.UTF-8

## Configure boot loader

- bootctl install
- vim /boot/loader/loader.conf

```
default arch
timeout 5
editor  no
```

- Get the UUID of the root partition: blkid -s UUID -o value /dev/your_root_partition
- vim /boot/loader/entries/arch.conf

```
title   Arch Linux
linux   /vmlinuz-linux-zen
initrd  /initramfs-linux-zen.img
options root=UUID=<your-root-partition-uuid> rw
```

## Hostname

- vim /etc/hostname
- Enter the hostname

## Timezone

- tzselect
- ln -s /usr/share/zoneinfo/America/New_York /etc/localtime
- hwclock --systohc

## Additional steps

- passwd
- pacman -S networkmanager wpa_supplicant
- pacman -S gcc debugedit fakeroot pkgconfig
- pacman -S sudo git openssh unzip neovim blueman networkmanager wpa_supplicant firefox bluez bluez-utils man-db usbutils
- exit
- umount -R /mnt
- reboot
- systemctl enable --now NetworkManager
- systemctl enable --now bluetooth
- nmtui to configure wireless (you can try nmcli device wifi connect ATTF password <password>
- useradd -c "Blas Vinas" -m blas
- passwd blas
- vim /etc/sudoers.d/00_blas and add: blas ALL=(ALL) NOPASSWD: ALL
- Logout and login again as blas

## Install paru

- git clone https://aur.archlinux.org/paru.git
- cd paru
- makepkg -si
- rm -rf ~/paru

### Paru in reverse order

- sudo vim /etc/paru.conf and remove the comment for BottomUp

## Install 1password

- paru 1password

## OpenSSH

- paru openssh
- ssh-keygen

## Hyprland

- paru kitty
- pary ghostty
- paru hyprland
- start-hyprlanf
- Configure 1password.
- Open terminal ^Q
- 1password &
- firefox & and login
- Go to Github and configure ssh key
- cd ~, git clone git@github.com:blasvinas/archlinux.git
- cd ~/.config/hypr/
- cp hyprland.conf hyprmand.conf.orig
- cp ~/archlinx/config/hypr/hyprland.conf .
- paru quickshell
- paru rofi
- paru network-manager-applet
- paru wl-clipboard
- paru pipewire
- paru pipewire-pulse
- paru pavucontrol
- paru ttf-meslo-nerd
- paru ttf-font-awesome
- paru otf-font-awesome
- paru noto-fonts
- paru hyprpaper
- paru hyprlock
- paru hypridle
- paru brightnessctl
- paru yazi
- paru npm
- paru go
- paru hyprpolkitagent
- paru uutils-coreutils
- paru -S grim slurp swappy cliphist playerctl jq hyprpolkitagent xdg-desktop-portal-hyprland hyprsunset

## Clone the repos

- git clone ssh://git@.github.com:blasvinas/archlinux.git
- git clone ssh://git@github.com:/blasvinas/wallpapers.git

## Replace coreutils commands with uutils-coreutils

- cd archlinx
- sh coreutils.sh

## Configure a theme

- paru dracula-gtk-theme
- (No needed) Create a directory .themes in your home directory. For example Sweet-Dark-v40
- gsettings set org.gnome.desktop.interface gtk-theme Dracula
- gsettings get org.gnome.desktop.interface gtk-theme
- vim .config/hypr/hyprland.conf and add env = GTK_THEME, Dracula

## Configure Dark model

- gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'

## Configure Icons

- paru candy-icons
- ( No needed) Create a directory .icons in your home directory. For example candy-icons
- gsettings set org.gnome.desktop.interface icon-theme candy-icons
- gsettings get org.gnome.desktop.interface icon-theme

## Configure Fonts

- gsettings set org.gnome.desktop.interface font-name "MesloLGS Nerd Font Mono"
- gsettings get org.gnome.desktop.interface font-name

## Plasma Login Manager

- sudo mkdir /usr/share/backgrounds/
- cd /usr/share/backgrounds/
- sudo cp /home/blas/wallpapers/background.jpg .
- sudo nvim /etc/plasmalogin.conf. Add the following:

```
[Greeter]
WallpaperPluginId=org.kde.image

[Greeter][Wallpaper][org.kde.image][General]
Image=file:///usr/share/backgrounds/background.jpg
```

- paru plasma-login-manager
- sudo systemctl enable --now plasmalogin

## fish

- paru fish
- chsh -s /usr/bin/fish
- paru fastfetch
- add the fastfetch command to ~/.config/fish/config.fish
- vim /home/blas/.config/fish/functions/fish_prompt.fish and add the following lines:

```
function fish_prompt
   set_color green; echo (pwd)'> '
end
```

## Starship

- paru starship
- cp /home/blas/Dropbox/Notes/Archlinux/config/starship.toml ~/.config
- Add starship init fish | source to /home/blas/.config/fish/config.fish

## rust-analyzer

- rustup component add rust-analyzer
- rust-analyzer --version

## Timeshift

- paru timeshift
- sudo systemctl enable --now cronie.service
- sudo timeshift-launcher
- sudo timeshift --list

## Screenshots

- paru grim
- paru eog
- paru slurp
- Add the following line to hyprland.conf

## Printer

- sudo pacman -S cups hplip
- sudo systemctl enable --now cups
- In the apps run Manage Printing
- Click on Administration
- Add Printer
- In Dicovered Network Printers select: ENVY 4520 series (HP ENVY 4520 series)
- For the model select: HP Envy 4520 Series, hpcups 3.23.5 (en, en)

## Installer Scaner (no needed in Gnome should be an app called Document Scanner)

- paru –S simple-scan
- paru sane-airscan

## Ledger

paru ledger-live-bin

## Visual Studio Code

- paru visual-studio-code-bin

## Gnome Impression

- paru polkit-gnome (no needed. Make sure you installed hyprpolkitagent)
- paru impression

## Mount Google Drive on Arch Linux with `rclone`

This guide covers installing `rclone`, creating a personal Google Cloud OAuth Client ID, configuring the Google Drive remote, and auto-mounting it on login via a `systemd` user service.

---

### 1. Install `rclone`

```bash
sudo pacman -S rclone
```

---

### 2. Create a Google Cloud OAuth Client ID

> **Note:** `rclone`'s shared default Google Drive `client_id` is being retired in 2026. Using your own Client ID avoids service interruptions and improves API rate limits. No billing account or credit card is required.

1. **Create a Project:**
   - Open the [Google Cloud Create Project page](https://console.cloud.google.com/projectcreate).
   - Name the project (e.g., `rclone-drive`), leave **Location** as **No organization**, and click **Create**.
   - Ensure the new project is selected in the top-left project picker (`Ctrl + O`).

2. **Enable the Google Drive API:**
   - Open the [Google Drive API page](https://console.cloud.google.com/apis/library/drive.googleapis.com) and click **Enable**.

3. **Configure the OAuth Consent Screen:**
   - Go to [Google Auth Platform Overview](https://console.cloud.google.com/auth/overview) and click **Get started**.
   - **App Information:** Enter an app name (e.g., `rclone`) and select your user support email.
   - **Audience:** Select **External** (or **Internal** if using a Google Workspace organization account).
   - **Contact Information:** Enter your email, accept the policy, and click **Create**.

4. **Add API Scopes:**
   - In the left menu, go to **Data Access → Add or remove scopes**.
   - Under **Manually add scopes**, add the following URLs, then click **Add to table → Update → Save**:
     ```text
     [https://www.googleapis.com/auth/docs](https://www.googleapis.com/auth/docs)
     [https://www.googleapis.com/auth/drive](https://www.googleapis.com/auth/drive)
     [https://www.googleapis.com/auth/drive.metadata.readonly](https://www.googleapis.com/auth/drive.metadata.readonly)
     ```

5. **Add Yourself as a Test User:**
   - In the left menu, go to **Audience → Test users → + Add users**.
   - Add the Gmail address of the Google Drive account you are mounting and click **Save**.
   - _(Optional)_ In **Testing** mode, OAuth tokens expire every 7 days. To avoid weekly re-authentication, publish the app to **In production** under **Audience**.

6. **Create OAuth Credentials:**
   - In the left menu, go to **Clients → Create client**.
   - Set **Application type** to **Desktop app** and click **Create**.
   - Copy and save both the **Client ID** and **Client secret** before closing the dialog.

---

### 3. Configure `rclone`

Run the interactive configuration wizard:

```bash
rclone config
```

1. Select `n` to create a **New remote** and name it `gdrive`.
2. Choose **Google Drive** as the storage type.
3. Paste your **Client ID** and **Client secret** when prompted.
4. Accept the defaults for the remaining options and authenticate in the browser window that opens.
   - If Google displays an _"App isn't verified"_ warning, click **Advanced → Go to rclone (unsafe)**.

#### Updating an Existing Remote

If you already created the `gdrive` remote before setting up your own Client ID:

```bash
rclone config          # Press 'e' to edit 'gdrive' and enter client_id & client_secret
rclone config reconnect gdrive:
```

#### Verify the Connection

```bash
rclone lsd gdrive:
```

---

### 4. Auto-Mount on Login (`systemd` User Service)

1. **Create the mount point and systemd user directory:**

   ```bash
   mkdir -p ~/GoogleDrive ~/.config/systemd/user
   ```

2. **Create the service file:**

   ```bash
   nano ~/.config/systemd/user/rclone-gdrive.service
   ```

   Add the following configuration:

   ```ini
   [Unit]
   Description=Rclone Mount for Google Drive
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=notify
   ExecStart=/usr/bin/rclone mount gdrive: %h/GoogleDrive \
     --vfs-cache-mode full \
     --vfs-cache-max-age 24h \
     --dir-cache-time 12h
   ExecStop=/usr/bin/fusermount3 -uz %h/GoogleDrive
   Restart=on-failure
   RestartSec=10

   [Install]
   WantedBy=default.target
   ```

3. **Enable and start the service:**

   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now rclone-gdrive.service
   ```

4. **Verify the mount:**
   ```bash
   systemctl --user status rclone-gdrive.service
   ls ~/GoogleDrive
   ```

## Virtual Manager

- sudo pacman -S virt-manager virt-viewer qemu bridge-utils libguestfs dnsmasq
- sudo vim /etc/libvirt/libvirtd.conf
  - uncomment lines: unix_sock_group and unix_sock_ro_perms
- sudo gpasswd -a $USER libvirt
- sudo systemctl enable --now libvirtd
- In virtual manager application go to Edit -> Connection Detail -> Virtual network and make sure that Autostart On Boot is selected
- Add the following line to .bashrc: export TERM=xterm

## Kitty

Configure kitty to use catppuchin theme

- kitten theme
- Search for catppuchin (using /)
- Select Catppuchin Mocha
- Type M to modify the theme

## Zed Editor

- paru zed
- paru xdg-desktop-portal-gtk

## Install Dropbox

- paru dropbox
- In Gnome: paru nautilus-dropbox
- In KDE:
  - paru dolphin-plugins
  - Open dolphin
  - Go to Configure
  - Configure Dolphinnetwork-manager-applet
  - Context Menu
  - Click on the Dropbox checkbox
