## Arreglar tienda Discover: 
* sudo pacman -S packagekit-qt5

## Flatpak
https://flathub.org/
* Juegos: steam lutris flatseal heroic protonup-qt mangohud(buscar version 7 o mas por terminal) 
* Multimedia: elisa jdownloader vlc telegram discord bottles fielight krita kompare gwenview okular

Nota: las aplicaciones flatpak necesitan permisos especiales en flatseal para poder escribir en los directorios

flatpak list
flatpak search <app>
flatpak install <app>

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

F2 para quitar/poner overlay

## Automontar Discos con gnome-disks
* Opciones de montaje para disco secundario, manual, automontar, noatime,nosuid,nodev,nofail,uid=1000

## Alt-Tab
Configurar desde Ventanas

## Steam Link: problema mando no funciona
 * Instalar steam-devices (esta en AUR) y reiniciar (no usar Steam Input).