flatpak list --columns=name,app,runtime,version,branch

com.discordapp.Discord
com.fightcade.Fightcade
com.github.Matoking.protontricks
com.github.tchx84.Flatseal
com.heroicgameslauncher.hgl
com.usebottles.bottles
io.freetubeapp.FreeTube
io.github.flattool.Warehouse
io.gitlab.theevilskeleton.Upscaler
net.davidotek.pupgui2
net.lutris.Lutris
net.retrodeck.retrodeck
net.shadps4.shadPS4
org.DolphinEmu.dolphin-emu
org.citra_emu.citra
org.gnome.Boxes
org.jdownloader.JDownloader
org.ryujinx.Ryujinx
org.yuzu_emu.yuzu

* flatpak override --user --socket=wayland com.github.tchx84.Flatseal
* flatpak override --user --socket=wayland io.github.flattool.Warehouse

*  flatpak install --user org.duckstation.DuckStation.LATEST_STABLE.flatpak 
error: La aplicación org.duckstation.DuckStation/x86_64/stable requiere el tiempo de ejecución org.kde.Platform/x86_64/6.9 que no se encontró

 flatpak install flathub org.kde.Platform//6.9

 flatpak install flathub org.freedesktop.Platform//23.08
 
 flatpak install flathub org.kde.Platform//5.15-23.08
