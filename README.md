# Configuring Sway and XDG-Portals for OBS


I thought it was worth putting more information online about how to enable 
xdg-portal services on sway because it was difficult for me and I hope that
this may help anyone else with simular issues.

This tutorial may only work on my system. Here is the context of my setup.

![My Fastfetch Setup](2026-05-16_14-05-1778939620.png)

### Sway and Login Manager

Install sway...

I am using LightDM because it came with the cinnamon spin... 

I assume sddm or gdm would work too, I was finding sddm buggy for some reason idk.

### Custom Execution Script

_Create the script_
```
sudo nano /usr/local/bin/sway-nvidia
```
_Copy paste this_

```
#!/bin/bash

# NVIDIA Wayland Environment Variables
export LIBVA_DRIVER_NAME=nvidia
export XDG_SESSION_TYPE=wayland
export __GLX_VENDOR_LIBRARY_NAME=nvidia
export WLR_NO_HARDWARE_CURSORS=1
export MOZ_ENABLE_WAYLAND=1

export GBM_BACKEND=nvidia-drm

export XDG_CURRENT_DESKTOP=sway
export XDG_SESSION_DESKTOP=sway

exec /usr/bin/sway --unsupported-gpu
```

_Make executable_
```
sudo chmod +x /usr/local/bin/sway-nvidia
```
### LightDM Desktop Entry

_Create the desktop file_
```
sudo nano /usr/share/wayland-sessions/sway-nvidia.desktop
```
_Copy paste this_
```
[Desktop Entry]
Name=Sway (NVIDIA)
Comment=An i3-compatible Wayland compositor running on NVIDIA
Exec=/usr/local/bin/sway-nvidia
Type=Application
DesktopName=Sway
```
### Hacking Systemd graphical-session.target

Without this hack there will be xdg portal dependecy issues

_Create folders_
```
mkdir ~/.config/systemd/user/
```
_Create service file_
```
nano ~/.config/systemd/user/sway-session-trigger.service
```
_Copy paste this_
```                                           
[Unit]
Description=Sway Graphical Session Target Trigger
Requires=graphical-session.target
Before=graphical-session.target

[Service]
Type=oneshot
ExecStart=/usr/bin/true
RemainAfterExit=yes
```
_Enable the service_
```
systemctl --user enable sway-session-trigger.service
```
### XDG Congfiguration

_Create folder_
```
mkdir ~/.config/xdg-desktop-portal
```
_Create config_
```
nano ~/.config/xdg-desktop-portal/sway-portals.conf
```
_Copy paste this_
```
[preferred]
default=wlr;gtk
org.freedesktop.impl.portal.Screenshot=wlr
org.freedesktop.impl.portal.ScreenCast=wlr
```
### Sway Configuration

I assume you've made a sway config already...

add these lines

(Its possible you could use a different polkit but this has worked for me)

_Copy paste this_
```
# --- AUTOSTART ---
# Authetication and Polkit
exec --no-startup-id /usr/libexec/polkit-gnome-authentication-agent-1
exec --no-startup-id gnome-keyring-daemon --start --components=secrets

# Import systemd session environment variables
exec dbus-update-activation-environment --systemd WAYLAND_DISPLAY DISPLAY SWAYSOCK XDG_CURRENT_DESKTOP=sway XDG_SESSION_DESKTOP=sway XDG_SESSION_TYPE=wayland
exec systemctl --user import-environment WAYLAND_DISPLAY DISPLAY SWAYSOCK XDG_CURRENT_DESKTOP XDG_SESSION_DESKTOP XDG_SESSION_TYPE

# Hack solution for graphical-session.target
exec systemctl --user start sway-session-trigger.service

# Restart xdg
exec systemctl --user restart xdg-desktop-portal xdg-desktop-portal-wlr xdg-desktop-portal-gtk
```


##### OBS

Make sure to use dnf obs, 

The flatpak version couldn't get the permissions or something
```
sudo dnf install obs-studio
```
