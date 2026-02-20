## Iniciar KDE Plasma desde termina
* startplasma-wayland o alias plasma
## Iniciar servicio login Plasma KDE 6.6
* systemctl enable plasmalogin
## Chroot
* https://wiki.archlinux.org/title/Chroot
* Iniciar desde el live cd de Arch
* fdisk -l // lsblk (revisar particiones)
* mount /dev/nvme0n1p2 /mnt (montar root)
* mount /dev/nvme0n1p1 /mnt/boot (montar boot)
* mount /dev/nvme0n1p3 /mnt/home (montar home)
* arch-chroot /mnt
## Mantenimiento
https://wiki.archlinux.org/title/pacman/Tips_and_tricks
* sudo pacman -Syu
* sudo pacman -Rscn [app] //Remove app, dependencies, config and backup files
* flatpak update
* flatpak uninstall --unused
* yay //Actualiza todo incluido pacman
* yay -Syu --aur //Actualiza solo los AUR
* paccache -d //Revisa si hay paquetes que eliminar
* paccache -rk 1 //Elimina paquetes de cache instalados dejando la ultima version, también se puede hacer desde Octopi
* paccache -r //Elimina paquetes de cache

* List all installed packages
pacman -Q
* Limpiar orphans:
1.  sudo su
2.  pacman -Qdtq | pacman -Rns -
3.  pacman -Qqd | pacman -Rsu --print - //quitar --print para eliminar
* Identify the unused dependencies
pacman -Qdt

* Remove the unused dependencies
sudo pacman -R $(pacman -Qdtq)
## Pacnew y pacsave
* https://wiki.archlinux.org/title/Pacman/Pacnew_and_Pacsave
* DIFFPROG=kompare pacdiff --backup --sudo
## Generador de mirrorlist
https://archlinux.org/mirrorlist/
## Instalación con script
* pacman -S archinstall //Actualiza el script
* archinstall
* Red copiar conf. de ISO
* Particiones: /boot (fat32 512MB), / (ext4 120GB), /home (ext resto)

## Flatpak
* sudo pacman -S flatpak
* https://flathub.org/
* Juegos: steam lutris flatseal heroic protonup-qt mangohud(buscar version 7 o mas por terminal) 
* Para Heroic runtime/org.freedesktop.Platform.VulkanLayer.gamescope/x86_64/23.08
* Multimedia: elisa jdownloader vlc telegram discord bottles filelight krita kompare gwenview > qview okular

Nota: las aplicaciones flatpak necesitan permisos especiales en flatseal para poder escribir en los directorios

* flatpak list
* flatpak search [app]
* flatpak install [app]
* flatpak update [app] //Actualiza todos o un flatpak
* flatpak uninstall [app]
* flatpak uninstall --delete-data [app]//Borra tambien datos del usuario
* flatpak run [app]
## Flatpak: escala aplicación erronea
* Desde Flatseal desactivar para la app > Sistema de ventanas Wayland

## Yay (instalador para AUR)
* sudo pacman -S git base-devel
* git clone https://aur.archlinux.org/yay.git
* makepkg -si

* yay -S octopi //Interfaz gráfica para pacman y AUR
* yay -S steam-devices

* pacman -Syu //Actualiza solo pacman
* yay //Actualiza todo incluido pacman
* yay -Syu --aur //Actualiza solo los AUR

## Archivos de configuración
* Steam: iniciar minimizado > flatpak run com.valvesoftware.Steam -silent
## FPS y temperaturas (mangoHud org.freedesktop.Platform.VulkanLayer.MangoHud)
Dar permiso en flatseal a todas las aplicaciones para leer archivo config (/home/darkdragon/.config/MangoHud y /home/darkdragon/.config/goverlay): Otros archivos > xdg-config/MangoHud:ro
* flatpak override --user --env=MANGOHUD=1 com.valvesoftware.Steam
* flatpak override --user --filesystem=xdg-config/MangoHud com.valvesoftware.Steam
* flatpak override --user --filesystem=xdg-config/MangoHud net.lutris.Lutris

Docs: 
* https://github.com/flathub/org.freedesktop.Platform.VulkanLayer.MangoHud > Instalar la flatpak 0.7 o mayor desde temrinal
* https://github.com/flightlessmango/MangoHud

Si no funciona mangoHud al reiniciar: desisntalar mangohud flatpak, instalar mangohud y goverlay, desde goverlay activar globalmente. Desinstalar goverlay y mangohud. Instalar versión mangohud flatpak(version 7 o mas).

* F1 activa/desactiva capado a 60fps
* F2 para quitar/poner overlay

## Automontar Discos con gnome-disks
* Opciones de montaje para disco secundario, manual, automontar, noatime,nosuid,nodev,nofail,uid=1000
* Si es NTFS: /mnt/DOCUMENTOS auto nosuid,nodev,nofail,x-gvfs-show,uid=1000,gid=1000,dmask=027,fmask=137 0 0

## Steam
 * Rutas importantes:
 ** /home/user/.var/app/com.valvesoftware.Steam/data/Steam/steamapps/compatdata/ //Configuraciones de juegos
 ** /home/user/.var/app/com.valvesoftware.Steam/data/Steam/steamapps/common/ //Juegos
 * Aumenta tamaño de la interfaz:
 ** Flatseal: STEAM_FORCE_DESKTOPUI_SCALING=1.35 (en variables de entorno)
 ** flatpak override --env=STEAM_FORCE_DESKTOPUI_SCALING=1.35 com.valvesoftware.Steam
 ** Steam Nativo: steam -forcedesktopscaling 1.35 
## Steam Link
 * Iniciar con:  flatpak run --own-name="com.steampowered.PressureVessel.LaunchAlongsideSteam.*" com.valvesoftware.Steam
 * Pantalla en negro: desactivar codificación por hardware para remote play (causa parpadeos), iniciar sesion en X11
 * Problema mando no funciona: Instalar steam-devices (AUR) y reiniciar (no usar Steam Input).
## The Surge 2
 * Sincronización vertical dejar adaptativa o Sí, sino dejará de funcionar
## Modificar tema GRUB
* cd /boot/grub/themes/
* Mover theme a(el punto indica donde estoy ahora mismo) : sudo mv /home/darkdragon/Descargas/arch-linux .
* Agregar GRUB_THEME=/boot/grub/themes/arch-linux/theme.txt a /etc/default/grub
* Recompilar grub config: sudo grub-mkconfig -o /boot/grub/grub.cfg

## Bluetooth
* sudo pacman -S bluez bluez-utils
* lsmod | grep btusb
* sudo systemctl enable bluetooth.service

## Updating/maintaining Arch

* yay: This AUR helper right here is probably my favorite piece of open source software ever written. It works as a wrapper for pacman, meaning once installed you can simply run yay by itself like that and it will your run main pacman update alongside checking your AUR packages. I run yay once a week myself. I can install any Arch package, AUR base core community etc, with yay -S package. It's so simply it seems too good to be true for "Arch."

* pacnews: Possibly the only truly grueling/annoying task when it comes to Arch. When configuration files change on Arch- in an effort to not undo user changes- it will create pacnew files. For example if I edited pacman.conf, and it gets an update, it may be installed as pacman.conf.pacnew. Pacman will print a message telling you this, "pacman.conf was installed as pacman.conf.pacnew. This is where you'll have to intervene the most on your system probably, and it's nothing. You can look in your desktop's file manager for these files and read them to compare. It's sometimes one or two lines different, or sometimes something irrelevant to you that requires no changing. Look up the package, what you've done to it, and determine what you should do. There are command line programs such as pimdiff and pac merge to handle this for you, but personally I prefer to just edit them as sudo with nano in the terminal. 90% of the time I either just delete it or append the old one if it's just one new line.

* cache: Old pacman packages store cache overtime. It won't become an issue until it snowballs but you can clear it by using paccache -r or have it done weekly by enabling paccache.timer (which is a systemD service. to enable it, run sudo systemctl enable paccache.timer)

## ZSH (OhMyZsh + Starship or OhMyPosh)
* echo $SHELL //Revisa que shell estas usando
* cat /etc/shells //Revisa shells disponibles
* chsh -s $(which zsh) //Cambia al shell zsh, cerrar sesión
* https://youtu.be/jigCDmCBX9k
## Fixing Ark's ability to extract RAR and 7z files (Arch Linux y SteamDeck)
### SteamDeck
    If you have not done so already, set a system password with the passwd command, in order to run sudo commands. This is not your Steam account password. Write it down or something too.

    Disable read only mode with sudo steamos-readonly disable [From Valve's FAQ](https://help.steampowered.com/en/faqs/view/671A-4453-E8D2-323C). Does exactly what it says.

    Initialize the keyring for pacman with sudo pacman-key --init and then populate the archlinux keys with sudo pacman-key --populate archlinux (this step just tells steamos we trust pacman installs from archlinux, more details [on the Archlinux wiki](https://wiki.archlinux.org/title/Pacman/Package_signing))
### Arch Linux y SteamDeck
    Run sudo pacman -S p7zip and agree (y) to the install. This supports the 7zip archive type.

    Run sudo pacman -S unrar and agree (y) to the install. This supports the RAR archive type.

## Tema Arc Dark
https://www.youtube.com/watch?v=-GbN_sP9QnU

## Pantalla y fuentes
* Principal: escala 115% . Fuente Ubuntu 12, Fira Code 12, Fira Code Nerd para zsh.
* TV: escala 175%.
## Freetube
* Abres https://takeout.google.com/takeout/custom/youtube
* En "Seleccionar los datos que incluir", haces clic en "Todos los datos de YouTube y YouTube Music incluidos" y seleccionas solo "suscripciones".
* Creas la exportación y se te baja el archivo zip.
* Extraes suscripciones.csv del archivo zip.
* Seleccionas e importas el archivo de arriba.

## Minimizar Elisa al iniciar
* Clic derecho en el titulo de la ventana de la aplicación
* Más acciones > Configurar las preferencias especiales de la aplicación
* Minimizada - Aplicar inicialmente - Sí

## Sistema no inicia tras reinicio después de actualizar: new_root can't find UUID
[Can not boot system after upgrade. ERROR: device not * found.](https://bbs.archlinux.org/viewtopic.php?id=289822)
* Entrar a Arch desde Avanzados > Iniciar con initramfs
* mkinitcpio -P (regenerar initramfs)
* https://github.com/anatol/booster

## MPV (flatpak > repo)
Configuración personalizada en /home/darkdragon/.var/app/io.mpv.Mpv/config/mpv/
* input.conf
* mpv.conf
* Instalar anime4k desde AUR
* https://github.com/spxak1/weywot/blob/main/guides/easy_mpv_video.md
* yt-dlp para poder ver youtube u otros en terminal mpv url
## Flatpak freetube + native mpv
* Flatseal > Freetube > Session Buss > Talk > + org.freedesktop.Flatpak
* Freetube external reproductor> mpv; Ruta alternativa: flatpak-spawn; Comandos: --hosts  y  /usr/bin/mpv (por separado, usar which para localizar mpv > which mpv)
## Antivirus clamav clamtk
* freshclam
* clamscan -r -i /home/
* clamscan --recursive --infected /home/
* Corregir permisos: chown 1000:1000 /var/lib/clamav && chmod 755 /var/lib/clamav

## Actualizar mirrorlist con Reflector
* reflector --latest 5 --protocol https --sort rate --save /etc/pacman.d/mirrorlist
## Actualizar keyrings (si no se actualiza en mucho tiempo y da error)
* pacman -Sy archlinux-keyring
* pacman -Syu
## Abrir terminal TTY
* Control + Alt + F3
* Volver a GUI: Control + Alt + F1
## Firefox aceleracion 3d
* about:config and make sure gfx.webrender.all and media.ffmpeg.vaapi.enabled are set to true
## DAC
* pw-metadata -n settings 0 clock.force-rate 96000
* 44100 48000 96000 192000
* https://wiki.archlinux.org/title/PipeWire
## Evitar flatpak se actualice
* Prevent updates to a runtime or application
* To prevent automatic and manual updates to a runtime or application, use the flatpak mask command:
* $ flatpak mask name
* flatpak mask net.retrodeck.retrodeck
* This also prevents selective upgrades and downgrades.
* To reverse the mask and re-enable updates, use flatpak mask --remove:
* $ flatpak mask --remove name
## Backup flatpak
* flatpak build-bundle /var/lib/flatpak/repo net.retrodeck.retrodeck.flatpak net.retrodeck.retrodeck stable
* https://docs.flatpak.org/en/latest/single-file-bundles.html
## Cubo 3D/ Cube
* Instalar qt6-quick3d
## Ludusavi Gamesaves Cloud
* https://github.com/mtkennerly/ludusavi
* https://github.com/rclone/rclone
* Instalar ludusavi y rclone
* rclone config > mega, user, pass, folder
* Montar manualmente: rclone mount -v --allow-non-empty mega: /mnt/DATOS/MEGA
* Configurar ludusavi con subcarpeta: /mnt/DATOS/MEGA/SaveGames
* /usr/bin/rclone
* En SteamDeck:
* sudo steamos-readonly disable
* sudo -v ; curl https://rclone.org/install.sh | sudo bash
* sudo steamos-readonly enable
## Bluetooth no enciende al encender el PC
* Revisar ~/.config/bluedevilglobalrc que este el adaptador en true
## Sunshine
* kscreen-doctor --outputs
* Audio/Video > Adapter Name > /dev/dri/renderD128
* TV > do > kscreen-doctor output.DP-1.enable output.DP-1.mode.3 output.HDMI-A-1.disable
* TV > undo > kscreen-doctor output.DP-1.mode.0
* Command > steam steam://open/gamepadui
* Image > desktop.png
* Audio/Video > Adapter Name > /dev/dri/renderD128
* SteamDeck > do > kscreen-doctor output.DP-1.enable output.DP-1.mode.18 output.HDMI-A-1.disable
* SteamDeck > undo > kscreen-doctor output.DP-1.mode.0
* Command > steam steam://open/gamepadui
* Image > steam.png
## Reiniciar Plasma si no responde
* killall plasmashell
* kstart plasmashell 
## Opus y m4a a mp3
* for archivo in *.opus; do ffmpeg -i "$archivo" -vn -ar 44100 -ac 2 -b:a 192k "${archivo%.opus}.mp3"; done; for archivo in *.m4a; do ffmpeg -i "$archivo" -vn -ar 44100 -ac 2 -b:a 192k "${archivo%.m4a}.mp3"; done
## Hblock
* Seguridad
## Copiar recursiva
* cp -avr /mnt/DOCUMENTOS/ /run/media/darkdragon/