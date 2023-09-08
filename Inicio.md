# Welcome to the Linux-Mint-Config wiki!

## Flatpak
https://flathub.org/
* Juegos: steam lutris flatseal heroic protonup-qt protontricks mangohud (org.freedesktop.Platform.VulkanLayer.MangoHud) 
* Multimedia: clementine flameshot jdownloader vlc telegram discord

Nota: las aplicacion flatpak necesitan permisos especiales en flatseal para poder escribir en los directorios

## Archivos de configuración
* Calendario_config: configuración fecha. 
![imagen](https://github.com/franmolina/Linux-Mint-Config/assets/11819998/ece38a92-c0cb-494e-97c1-c51fd6187169)
* Steam: iniciar minimizado > flatpak run com.valvesoftware.Steam -silent
## FPS y temperaturas (mangoHud)
Dar permiso en flatseal a todas las aplicaciones para leer archivo config (/home/darkdragon/.config/MangoHud y /home/darkdragon/.config/goverlay): Otros archivos > xdg-config/MangoHud:ro
* flatpak override --user --env=MANGOHUD=1 com.valvesoftware.Steam
* flatpak override --user --filesystem=xdg-config/MangoHud com.valvesoftware.Steam
* flatpak override --user --filesystem=xdg-config/MangoHud net.lutris.Lutris

F2 para quitar/poner overlay
## Temperaturas
* watch sensors (lm-sensors)
* psensors > activar alarma y logs (script > celluloid /home/darkdragon/Música/alarma.m4a)