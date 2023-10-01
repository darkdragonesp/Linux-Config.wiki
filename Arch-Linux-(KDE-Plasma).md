## Instalación con script
* archinstall
* Red copiar conf. de ISO
* Particiones: /boot (fat32 512MB), / (ext4 250GB), /home (ext resto)

## Arreglar tienda Discover: 
* sudo pacman -S packagekit-qt5

## Flatpak
* sudo pacman -S flatpak
* https://flathub.org/
* Juegos: steam lutris flatseal heroic protonup-qt mangohud(buscar version 7 o mas por terminal) 
* Multimedia: elisa jdownloader vlc telegram discord bottles fielight krita kompare gwenview okular

Nota: las aplicaciones flatpak necesitan permisos especiales en flatseal para poder escribir en los directorios

* flatpak list
* flatpak search <app>
* flatpak install <app>
* flatpak update [app] //Actualzia todos o un flatpak
* flatpak uninstall <app>
* flatpak uninstall <app> --delete--data //Borra tambien datos del usuario
* flatpak run <app>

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

## Steam Link: problema mando no funciona
 * Desactivar codificación por hardware para remote play
 * Instalar steam-devices (AUR) y reiniciar (no usar Steam Input).

## Modificar tema GRUB
* cd /boot/grub/themes/
* Mover theme a(el punto indica donde estoy ahora mismo) : sudo mv /home/darkdragon/Descargas/arch-linux .
* Agregar GRUB_THEME=/boot/grub/themes/arch-linux/theme.txt a /etc/default/grub
* Recompilar grub config: sudo grub-mkconfig -o /boot/grub/grub.cfg

## Bluetooth
* sudo pacman -S bluez bluez-utils
* lsmod | grep btusb
* sudo systemctl enable bluetooth.service