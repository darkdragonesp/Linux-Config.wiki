# Welcome to the Linux-Mint-Config wiki!

## Flatpak
https://flathub.org/
* Juegos: steam lutris flatseal heroic protonup-qt protontricks mangohud 
* Multimedia: clementine flameshot jdownloader vlc telegram discord

Nota: las aplicaciones flatpak necesitan permisos especiales en flatseal para poder escribir en los directorios

## Archivos de configuración
* Calendario_config: configuración fecha. 
![imagen](https://github.com/franmolina/Linux-Mint-Config/assets/11819998/ece38a92-c0cb-494e-97c1-c51fd6187169)
* Steam: iniciar minimizado > flatpak run com.valvesoftware.Steam -silent
## FPS y temperaturas (mangoHud org.freedesktop.Platform.VulkanLayer.MangoHud)
Dar permiso en flatseal a todas las aplicaciones para leer archivo config (/home/darkdragon/.config/MangoHud y /home/darkdragon/.config/goverlay): Otros archivos > xdg-config/MangoHud:ro
* sudo flatpak override --filesystem=xdg-config/MangoHud:ro
* flatpak override --user --env=MANGOHUD=1 com.valvesoftware.Steam
* flatpak override --user --filesystem=xdg-config/MangoHud com.valvesoftware.Steam
* flatpak override --user --filesystem=xdg-config/MangoHud net.lutris.Lutris

Docs: 
* https://github.com/flathub/org.freedesktop.Platform.VulkanLayer.MangoHud > Instalar la flatpak 0.7 o mayor desde temrinal
* https://github.com/flightlessmango/MangoHud

Si no funciona mangoHud al reiniciar: desisntalar mangohud flatpak, instalar mangohud y goverlay, desde goverlay activar globalmente. Desinstalar goverlay y mangohud. Instalar versión mangohud flatpak.

Puede que sea necesario isntalar actualizar desde synaptic: libxcvt0 a 0.1.2-1

F2 para quitar/poner overlay
## Temperaturas
* watch sensors (lm-sensors)
* psensors > activar alarma y logs (script > celluloid /home/darkdragon/Música/alarma.m4a)

## Cambiar carpetas especiales (música, imágenes, etc)
* Opciones de montaje para disco secundario, manual, automontar, noatime,nosuid,nodev,nofail,uid=1000
* Para cambiar las carpetas personales hay que eliminar las que ya hay del menu lateral, arrastrarlas a al menu lateral y agregarlas en: xed /home/darkdragon/.config/user-dirs.dirs

## Problema mando Bluetooth reconexiones
La solucion para las desconexiones del mando fue usar el bluetooth 4.0 antiguo en vez del 5.0

## Alt-Tab
Configurar desde Ventanas

## Teclado > Atajos
* Flameshot > Imprimir Pantalla 
* Diodon > Super + V
* Mostrar la pantalla de seleccion de ventanas > Super + Tab
* Recorrer las ventanas abiertas > Alt + Tab

## Steam Link: problema mando no funciona
 * Si la distribución esta basada en Ubuntu, instalar steam-devices y reiniciar (no usar Steam Input).