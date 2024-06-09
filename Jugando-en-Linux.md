## Sunshine && Moonlight
* Para poder activar cod. HW VA-API instalar [libva-mesa-driver](https://archlinux.org/packages/?name=libva-mesa-driver)
* https://wiki.archlinux.org/title/AMDGPU#Selecting_the_right_driver
* kscreen-doctor -o
* kscreen-doctor --help
* // Apaga la TV y pone monitor en modo Deck
* kscreen-doctor output.DP-1.enable output.DP-1.mode.17 output.HDMI-A-1.disable

* // Apaga la TV y pone monitor en modo HD
* kscreen-doctor output.DP-1.enable output.DP-1.mode.2 output.HDMI-A-1.disable

* // Vuelve a poner el monitor con su resolucion habitual
* kscreen-doctor output.DP-1.mode.0

## Limitar FPS a 60 (si no funciona con MangoHud)
* Opciones en Steam: vblank_mode=3 %command%
*  MANGOHUD_CONFIG="fps_limit=60,no_display" mangohud %command% 
## The Surge 2 Proton 8.0-4
* Al poner sincronización deshabilitado no inicia el juego, si se llega a guardar, eliminar ficheros de configuración.
* Mejorar rendimiento: gamemoderun %command%
## Brotato GE-Proton 8-11 > Proton Experimental
* Modificar carpeta de savegames (enlace):
`ln -s "${HOME}/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/compatdata/1942280/pfx/drive_c/users/steamuser/Application Data/Brotato/" "${HOME}/.var/app/com.valvesoftware.Steam/.local/share/Brotato"`

