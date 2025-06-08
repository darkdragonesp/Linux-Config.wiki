https://wiki.archlinux.org/title/pacman/Tips_and_tricks
* yay -Qem (AUR) 
* -Qe 

comm -12 <(pacman -Qm | cut -d' ' -f1 | sort) <(pacman -Qe | cut -d' ' -f1 | sort)
arc-gtk-theme
arc-kde-git
hid-tmff2-dkms-git
konsave
ludusavi
octopi
oversteer
plasma6-wallpapers-wallpaper-engine-git
qview
yay


comm -23 <(pacman -Qe | cut -d' ' -f1 | sort) <(pacman -Qm | cut -d' ' -f1 | sort)
7zip
amd-ucode
archlinux-wallpaper
ark
base
base-devel
bluez-utils
btop
corectrl
dolphin
dosfstools
efibootmgr
egl-wayland
elisa
exfatprogs
fastfetch
ffmpegthumbs
filelight
firefox
firewalld
flatpak
gamemode
gamescope
gimp
git
gnome-disk-utility
goverlay
gparted
gpodder
grub
gst-plugin-pipewire
iwd
kate
kcalc
kdeconnect
konsole
ktorrent
kvantum
lib32-gamemode
libpulse
linux
linux-firmware
meld
micro
mpv
mpv-mpris
ntfs-3g
okular
openbsd-netcat
openssh
packagekit-qt5
papirus-icon-theme
pipewire
pipewire-alsa
pipewire-jack
pipewire-pulse
plasma-meta
qt6-quick3d
rclone
reflector
rocm-smi-lib
smartmontools
spectacle
starship
steam
sunshine-git
telegram-desktop
timeshift
ttf-fira-code
ttf-liberation
ttf-ubuntu-font-family
unrar
wget
wireless_tools
wireplumber
wl-clipboard
wpa_supplicant
xdg-utils
yazi
yt-dlp
zram-generator
zsh
zsh-autosuggestions
zsh-syntax-highlighting



