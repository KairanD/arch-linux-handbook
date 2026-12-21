# Arch Linux Handbook

- Written by: KairanD.
- Version: 2.0.3.
- Date: 2026/12/21.
- GNOME version: 51.
- License: CC BY-SA 4.0. You may share and adapt the content with attribution, and derivative works must be released under the same license.

I wrote this guide for people to easily replicate my Arch Linux GNOME install. It's also, of course, a place for me to keep instructions for future installs.

### Additional credits

The contents on the "resources" folder were downloaded from:
- 60-openrgb.rules: OpenRGB by Adam Honse (@CalcProgrammer1), available at: https://gitlab.com/CalcProgrammer1/OpenRGB
- 60-steam-input.rules: Steam Devices by Valve Software (@ValveSoftware), available at: https://github.com/ValveSoftware/steam-devices

## Installation

### Download ISO

The Arch ISO can be downloaded on https://archlinux.org/download/. It is updated every month, generally at the first day. You can use applications such as Rufus, Balena Etcher and Impression to create the bootable USB.

### Using Archinstall

First, type `archinstall` and press Enter. It will automatically scan the available networks, you can choose and type your password to connect. Explanations:

1. **Archinstall language:** select your preffered language to be used by the installer.
2. **Locales:** first, choose the keyboard layout. The international English default is "us". For Brazil, for example, it is "br-abnt2". Search online for the specific layout you have. Next, choose your language using one of the options that end in "UTF-8". The first two letters represent the language, the two others the country. For example, American English is en_US.UTF-8. Brazilian Portuguese is pt_BR.UTF-8. For locale encoding, keep UTF-8. Also keep the default console font.
3. **Mirrors and repositories:** to get the best package download speeds, choose your country or the one closest to you (or select United States). You don't need to add custom servers or repositories. The optional repositories can also be ignored: the testing ones are not necessary for common users, and multilib, that was useful for installing x86 (32 bit) packages on a x64 (64 bit) system, will not be used as long as we prioritize Flatpaks.
4. **Disk configuration:** choose best-effort (automatic) partitioning. By default, it is going to create a 1 GiB fat32 partition, mounted at /boot, and a EXT4 system partition using the remaining space, mounted at /. Confirm and go back.
5. **Swap:** if you have at least 8 GB of RAM, keep swap on zram enabled, with zstd as the default setting. If you have less RAM, we will configure a swapfile to use zswap later, since it provides the best of both worlds: compressible pages are stored in a compressed space in RAM, while incompressible pages are stored in a swapfile.
6. **Bootloader:** if your computer is compatible with UEFI, keep "systemd-boot", since it's the simplest and fastest option. If your computer doesn't have access to UEFI (older than 2010, problably), then choose "Grub". For systemd-boot users, unified kernel images provide a more modern and organized booting experience, keeping everything in just one file, and I advise using it. For users with modern computers and AMD or Intel graphics cards, you may also enable Plymouth with bgrt to have a default boot animation.
7. **Kernels:** choose "linux" and "linux-lts" using the arrows and pressing Space. It's a good idea to keep a LTS (long-term support) kernel around if any problem happens with the mainline kernel (for example, an instability with your specific hardware, which is rare, but may occur).
8. **Hostname:** type a name for your machine. You may use uppercase.
9. **Authentication:** do not create a root password. Also ignore the U2F login option. Create a user account with your preferred name (only lowercase letters) and enable sudo for it.
10. **Profile:** select the "Desktop" type. Then use the arrows and Space to select GNOME (you may use other desktop environment, but this tutorial is focused on GNOME). Keep the default ("all open-source") graphics driver and also the GNOME default greeter ("gdm").
11. **Applications:** it's good to enable Bluetooth and print service, even if you don't plan to use printers or Bluetooth devices right now. Doing this, the necessary files are installed and the services are configured for any future use. For audio, choose "pipewire", the more modern and stable option when compared to "pulseaudio". If your computer is a laptop, you may enable "power-profiles-daemon" to have more detailed energy options on GNOME (this option will be visible only if you have a laptop). For a firewall, I recommend ufw, since it's easier to configure. You can select all the additional fonts option.
12. **Network configuration:** choose "use Network Manager (default backend)" to have Wi-Fi graphical controls on GNOME.
13. **Pacman:** keep "color" on ("true"). This just highlights text when using pacman on a console application.
14. **Additional packages:** skip this option. It's better to install the few necessary packages later.
15. **Timezone:** choose accordingly to your timezone. Look for your country name.
16. **Automatic time sync (NTP):** keep this on.

#### For computers with mixed-mode UEFI:

Attention! If you have a computer with a mixed-mode UEFI (x86 UEFI with x64 processor), UKIs won't work (there are workarounds, but they are difficult, hard to do and may increase instability in future updates). So, go back and choose to not use UKIs. Also, after the install finishes, choose the option to do a chroot inside the installaled system. Then do:
```
exit
arch-chroot -S /mnt
bootctl install
exit
```
This will install the necesary x86 boot files for systemd-boot. Some common computers with this hardware configuration are old Apple Macbooks and Intel Bay-Trail based Atom tablets and netbooks, such as the ASUS T100TA.

#### For computers with less than 8 GB of RAM and ZRAM disabled:

The Arch kernels already enable zswap by default, we just need to create a swapfile. I recommend using 1/4 of your available RAM, or at least 4 GiB. First, let's create the file ("4G", in this example, means 4 GiB. Change the size accordingly):
```
sudo mkswap -U clear --size 4G --file /swapfile
```
Activate the swapfile:
```
sudo swapon /swapfile
```
Now, add the swapfile to the fstab, so it will be turned on when the system boots:
```
echo '/swapfile none swap defaults 0 0' | sudo tee -a /etc/fstab
```

#### Manual Internet connection

If you are using a wired network, your computer should already be connected to the Internet. For Wi-Fi users, if archisntall fails, type `iwctl` and press Enter. To list network interfaces:
```
device list
```
To scan available Wi-Fi networks:
```
station <card_name> scan
```
To list found networks:
```
station <card_name> get-networks
```
To connect:
```
station <card_name> connect <network_name>
```
Type exit and press Enter.

### Install essential packages

Open the Console application. First, check that the system is updated:
```
sudo pacman -Syu
```
Then install the firewall graphics user interface (GUFW), and an extension to show app indicators on GNOME's panel (necessary for applications such as Steam or Discord, or they may not close properly):
```
sudo pacman -S gufw gnome-shell-extension-appindicator
```
To format disks in NTFS or FAT32 on GNOME Disks, install these packages:
```
sudo pacman -S dosfstools ntfsprogs
```
If you have a printer, also install common printer drivers:
```
sudo pacman -S gutenprint
```

### Extensions

First, download Extension Manager (Matthew Jakeman) from the Software application. Activate the "AppIndicator and KStatusNotifierItem Support" if it's not already active.

Search and install "Dash to Dock" (michele_g). It's a highly configurable dock extension that completes the GNOME experience. Since it's being installed outside of Arch repositories, you'll need to check the Extension Manager and update it from time to time.

Search and install Tiling Shell (domferr). It adds a snap window assistant (similar to Windows 11).

If you're using a laptop, then you probably already have the brightness control active at the top right corner of your screen. However, for desktop users, it is currently necessary to use an extension. Browse and install "DDC Brightness Controller" (Lucas Oskorep). Now open the Console application and do:
```
sudo pacman -S ddcutil
```
Refresh the extension and now you'll have a working brightness control widget at your panel.

### Microsoft fonts

To ensure good compatibility with documents created by Microsoft applications, we need to add Microsoft fonts. I recommend extracting the fonts from a Windows ISO and creating a .fonts folder in the home directory to put the fonts inside.

### Hardware specific adjustments

#### Computers with modern Nvidia GPUs

If you use a current Nvidia Graphics card (GTX 1600 (Turing) series or later), you definately want to install the Nvidia driver and reboot:
```
sudo pacman -S nvidia-open-dkms nvidia-settings libva-nvidia-driver linux-headers linux-lts-headers
```

#### Computers with modern AMD GPUs

If you have a current AMD GPU, such as the RX 7600 XT, the best drivers (open source) are already installed. However, there may be spikes during idle that heat the card a little. If that's the case, do and reboot:
```
echo 'options amdgpu ppfeaturemask=0xFFFF7777' | sudo tee -a /etc/modprobe.d/99-amdgpu-overdrive.conf
sudo mkinitcpio -P
```

#### Laptops with old (and probably not very useful) Nvidia dedicated GPUs

Old Nvidia graphics cards can be a pain on Linux. If you have a laptop with one, such as the GT 740M my ASUS S46CB has, the best approach is to completely disable the card and use only integrated graphics. These cards are slow and their driver support has been terminated for a long time. Check my other repository and follow the instructions to disable yours: https://github.com/kairand/disable-nvidia-linux

#### When dual booting

If you have another disk with Windows installed (I recommend complete separate boot loaders), force Windows to use Coordinated Universal Time to avoid having UEFI time incompatibilities. On Windows, press Win + R. Type regedit and press Enter. Navigate to:
```
HKEY_LOCAL_MACHINE
  \SYSTEM
    \CurrentControlSet
      \Control
        \TimeZoneInformation
```
Right click and create a new DWORD (32-bit) value. Name it 'RealTimeIsUniversal' and set its value to 1 (hexadecimal or decimal).

## Applications

### Essential Flatpaks

These are the essential applications I always install on my computers.

* Extension Manager (Matthew Jakeman): downloads and updates GNOME extensions.
* Flatseal (Martin Abente Lahaye): manages Flatpak application's permitions.
* GIMP (The GIMP team): image manipulation application.
* LibreOffice (The Document Foundation): complete office suite.
* Mission Center (Mission Center Developers): shows usage of system resources and open processes.
* Rhythmbox (The Rhythmbox developers): complete music player for local files.

### Other Flatpaks

These are other applications I use.

* Android Studio (Android Open Source Project): IDE for Android app development.
* Arduino IDE v2 (Arduino SA): default Arduino IDE.
* Bottles (The Bottles Contributors): wine prefixes manager.
* Boxes (The GNOME Project): virtual machines manager.
* Chromium (The Chromium Authors): alternative web browser.
* Dconf Editor (GNOME Project): edit hidden system options.
* Descodificator (Bilal Elmoussaoui): reads and generates QR codes.
* Discord (Discord Inc.): Discord client.
* Earbud manager for Galaxy Buds (Tim Schneeberger): audio manager for Samsung's Galaxy Buds.
* Eloquent (Sonny Piers): proofreading assistant for many languages.
* Fragments (Felix Häcker): torrent downloader and manager.
* Galaxy Buds Manager (Tim Schneeberger): software for configuring Galaxy Buds specific features.
* GitHub Desktop (shiftkey): unofficial GitHub Linux client.
* Godots (Maxim Kovkel): manager for multiple versions of the Godot game engine editor.
* HydraPaper (Gabriele Musco): selection of different wallpapers for multiple monitors.
* Impression (Khaleel Al-Adhami): creates Linux boot drives.
* Keypunch (Brage Fuglseth): check how fast you can type.
* Krita (Krita Foundation): digital painting software with some image manipulations tools.
* LosslessCut (Mikael Finstad): quick and easy editor for video files.
* Minecraft (Mojang AB): official Minecraft launcher.
* Minion (Good Game Mods, LLC): addon manager for The Elder Scrolls Online.
* OBS Studio (OBS Project): software to record and stream videos.
* OnlyOffice (ONLYOFFICE): another office suite, better for Microsoft formats.
* OpenRGB (Adam Honse, OpenRGB Team): manages RGB devices.
* PDF Arranger (The PDF Arranger team): edits and resizes PDF files.
* PDF Tricks (Murilo Venturoso): compresses PDF files.
* Parabolic (Nickvision): downloads videos from the web.
* Popsicle (System76): create bootable drives in parallel.
* Proton VPN (Proton AG): easy VPN application.
* ProtonPlus (Vysp3r): software to manage proton versions.
* Protontricks (Janne Pulkkinen): software to manage Steam's Proton game prefixes.
* Solanum (Christopher Davis): easy to use pomodoro timer.
* SoundConverter (Gautier Portet): multi format audio files converter.
* Steam (Valve Corporation): Steam client.
* Steam Link (Valve Corporation): application to receive straming signal from a Steam client.
* Unity Hub (Unity Technologies): downloads and install versions of the Unity Editor for game making.
* VLC (VideoLAN et al.): the universal media player, with amazing compatibility.
* VSCodium (The VSCodium team): VSCode without Microsoft's telemetry.
* WiVRn server (Guillaume Meunier, Patrick Nicolas et al): streaming tool for virtual and mixed reality headsets.
* Xournal++ (Xournalpp Developers): note taking app for drawing tablets.

### Application specific fixes

Some applications may require additional work. See if it's the case below.

#### Arduino IDE v2

It's necessary to add your user to the uucp group to be able to properly connect to the microcontroller's port:
```
sudo usermod -a -G uucp $USER
```

#### Discord

Go to "appearance" and select the option to change theme accordingly to the system. On system, disable minimize to system tray.

Discord won't allow resizing the window at half screen when the monitor resolution is below 1920x1080. To solve that, open the file `/home/linux/.var/app/com.discordapp.Discord/config/discord/settings.json` and add the lines `"MIN_WIDTH": 0,` and `"MIN_HEIGHT": 0,` before the end of the file.

On old computers, hardware acceleration may introduce problems. Disable it on Discord's "System" options if you notice slowdowns or crashes.

#### Firefox

Old computers may be uncapable of decoding VP8/VP9 videos. The extension h264ify (https://addons.mozilla.org/pt-BR/firefox/addon/h264ify/) allows streaming of h264 videos. It may be useful for computers around 10 or more years old, reducing processor usage.

Computers with less processing power may also struggle to load web pages with too many ads. You can use the uBlock Origin extension (https://addons.mozilla.org/pt-BR/firefox/addon/ublock-origin/) to block ads. Remmeber that blocking ads prevents content creators from getting paid by ad networks. Try to always support your favorite websites and creators!

#### OpenRGB

The udev rules are necessary to have access to RGB devices. Since OpenRGB 1.0, there is a script to generate them. Do:
```
sudo sh -c 'flatpak run org.openrgb.OpenRGB --print-udev-rules > /etc/udev/rules.d/60-openrgb.rules'
sudo udevadm control --reload-rules && sudo udevadm trigger
```
Sometimes a newer kernel is required to get support for some devices.

#### Rhythmbox

Rhythmbox is a GTK3 app. The Flatpak version needs the dark theme package and an adjustment on Flatseal to activate dark mode. This, however, will make it only work on dark mode. First, do:
```
flatpak install flathub org.gtk.Gtk3theme.adw-gtk3-dark
```
Then, open Flatseal and add this variable for Rhythmbox: `GTK_THEME=adw-gtk3-dark`. Also delete the default "best classificated" playlist.

#### Steam

Steam needs udev rules to properly connect to joysticks. They are provided in the "resources" folder within this repository. Open a Console in the same folder you downloaded the file, run this command and reboot:
```
sudo cp 60-steam-input.rules /etc/udev/rules.d/
```
Remote Play may be blocked by our firewall. So, let's enable some ports:
```
sudo ufw allow 27031/udp
sudo ufw allow 27036/udp
sudo ufw allow 27036/tcp
sudo ufw allow 27037/tcp
sudo ufw reload
```
If any game has an issue where the mouse "escapes" to another screen, try adding the `PROTON_FORCE_RAW_INPUT=1 %command%` launch option. If any game starts to lag after some time playing, try `LD_PRELOAD="" %command%`.

MangoHUD can be used as an in-game system resources monitor. On the software store, search for the Freedesktop Platform. There, install MangoHud. To activate it on a Steam game, try these launch options (you can customize what is shown):
```
MANGOHUD=1 MANGOHUD_CONFIG="fps,frametime,cpu_stats,cpu_temp,gpu_stats,gpu_temp,ram,vram" %command%
```
To limit the maximum FPS rate in a game (for this example, 75 FPS), add to MangoHUD:
```
MANGOHUD=1 MANGOHUD_CONFIG="fps_limit=100" %command%
```
Sometimes, the software store may install a MangoHUD version that has a runtime that differs from Steam's. This will prevent MangoHUD from working. To solve, first check the Steam runtime version:
```
flatpak info com.valvesoftware.Steam | grep Runtime
```
The last numbers (for example, 25.08) are the runtime. Then install a correct version of MangoHUD using the console application:
```
flatpak install org.freedesktop.Platform.VulkanLayer.MangoHud
```
Choose the number that matches the runtime used by Steam. In the future, it may be necessary to do this procedure again after Steam updates its runtime.

#### Steam Link

To use joysticks, it is necessary to copy the rules as described above. But also to open Flatseal and add access to the folder /dev/uinput:ro.

#### Unity Hub

Some versions of the Unity Editor crash when loading a project. It is necessary to add a file. Search for the "Data" folder on your Editor install folder (generally located in /home/$USER/Unity). Then rename the original "bee_backend" file as "bee_backend_real" and copy the "bee_backend" file provided in the "resources" folder within this repository. It should be marked as executable.

#### VSCodium

Go to settings, window and "auto detect color scheme" to enable light and dark theme switching.

Useful extensions:
- PlatformIO IDE for VSCodium/Cursor: allows Arduino and ESP32 programming and reading. Update clang when asked. It will take some time to download and install dependencies the first time you start the extension.

#### WiVRn

Don't use SteamVR and WiVRn at the same time. WiVRn is a complete replacement for SteamVR. Install the WiVRn server from the GNOME Software Store and the WiVRn client on the Meta Quest, using the Meta Store. The versions must match.

First, enable Avahi: `sudo systemctl enable --now avahi-daemon`. Then, allow the Steam Flatpak to access these files (the files access permission can also be granted using Flatseal):
```
flatpak override \
  --filesystem=xdg-run/wivrn:ro \
  --filesystem=xdg-data/flatpak/app/io.github.wivrn.wivrn:ro \
  --filesystem=/var/lib/flatpak/app/io.github.wivrn.wivrn:ro \
  --filesystem=xdg-config/openxr:ro \
  --filesystem=xdg-config/openvr:ro \
  com.valvesoftware.Steam
```
For each Steam game you want to run, add these launch options on Steam:
```
PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 PRESSURE_VESSEL_FILESYSTEMS_RW=/var/lib/flatpak/app/io.github.wivrn.wivrn %command%
```
Open the WiVRn server on your computer and it will appear on the headset's client. If necessary (it may not be automatic), change the audio source on the computer for the one created by WiVRn.

To play on wi-fi, open necessary ports on UFW firewall: `sudo ufw allow 5353/udp` and `sudo ufw allow 9757`. If you have a Meta Quest and want to use a USB connection (way less latency), first install the adb package:
```
sudo pacman -S android-tools
```
Then you need to enter the Meta Developers website (https://developers.meta.com/horizon/manage/) and create a organization for your account. Then use the Meta Horizon app on your smartphone, connect to your headset, go to options and activate developer mode. Restart your headset, connect the USB to the computer and WiVRn should detect it automatically.

## Configuration

### System

- **System:** on screen tab, configure screen resolution and frequency (activate variable refresh rate if available), activate night light (reducing the intensity to the first level), and configure scaling (use 100% if your screen is 1080p or below). If you have more than one screen, move the numbered windows until they are in a great position. On energy tab, disable automatic screen turnoff, disable automatic suspension when connected to an outlet, and activate battery percentage show. On multitasking, disable the active corner and choose to show applications only from the current workspace. On appearance, change the wallpaper. On applications, set Firefox as the default browser. On mouse and touchpad, disable mouse acceleration and configure sensibility as wanted. On system, activate the option to show the week day and change the name and picture of your user.
- **General:** on the show applications view, sort your apps by alphabetical order. At the upper menu, click the clock, look for meteorology and choose your city.
- **Adjustments:** on the Adjustments application, choose 0,90 as font scaling. Go to the "Windows" tab and activate maximize and minimize buttons.
- **Dash to Dock:** position and size: disable autohide, choose size 36. Launchers: disable the options to show volumns and the recycling bin. Behavior: change the click action to "minimize or show previews", choose "alternate workspace" as rolling action. Appearance: activate the compact dock option, disable the option to show general view at boot, choose points as the window counting indicators with dominant color, change the dock color to black and fix opacity on 80%.
- **Tiling Shell:** configure both spacing options to 6. Activate the option to maximize windows dragged to the top of the screen.
- **GNOME Disks:** open the Disks application and format any additional drives with ext4, choosing an easy to remember label. Edit mount options: disable user defaults and enable "LABEL" as the identifier, so the disk will be automatically mounted and appear on Nautilus (the file explorer) with its label. You can also choose to "edit filesystem" of any partition and add or change a label.
- **Software:** disable automatic Flatpak updates, disable automatic updates notifications.

### Applications

- **Nautilus:** activate the option to show folders before files.
- **Firefox:** disable favorites bar, activate the option to always ask where to save downloaded files, disable paid shortcuts, choose DuckDuckGo as the search engine and disable the others except Google. On the privacy and security tab, activate "Tell websites not to sell or share my data" and disable all the Mozilla's telemetry options.
- **Rhythmbox:** on Flatseal, add access permissions for where your songs are saved. Also import your playlists.
- **Mission Center:** on the CPU tab, right click and select "show logical processors".

## Virtual machines

### Debian and Ubuntu based systems

You need to install drivers to have faster speed, automatic resolution resizing and folder sharing on Boxes:
```
sudo apt install spice-vdagent
sudo apt install spice-webdavd
```
It's also good to go to the energy options and disable automatic suspension and screen turnoff.

### Windows 10

Windows 10 is easier to install than Windows 11. Just disable your Internet connection after it reboots the first time and it will offer you the option to use a local account. Then, as shown below for Windows 11, install the Spice drivers and disable the telemetry and delivery optimization options. You can also do a debloat and use the Disk Cleaning tool after all updates.

### Windows 11

To install Windows 11 on Boxes, first we need to disable the TPM 2.0 requirement. Press Shift + F10 when the incompatibility screen appears. Then type `regedit` and go to HKEY_LOCAL_MACHINE\SYSTEM\Setup. Create a new key labeled "LabConfig". Create a 32 bit DWORD value containing `BypassTPMCheck = 1`. Click to go back and try again.

To disable the Microsoft account requirement and create a local account, press Shift + F10 when the region selection screen appears. If you're connected to the Internet using a cable, disconnect it. If it's Wi-Fi, disable it temporarily. Then type `OOBE\BYPASSNRO`. Wait for the system to reboot and procced to the creation of a local account.

To have faster speed and automatic resolution resizing, use your virtual machine to go to https://www.spice-space.org/download.html and download and install the Spice Guest Tools for Windows. To have folder sharing, also install the Spice WebDAV Daemon.

On Windows 11, disable delivery optimization. Then go to the privacy options tab and disable every telemetry you can. Also do a little debloat editing your system bar and removing unwanted applications. Finally, start the Disk Cleaning tool, choose to clean system files, select everything and wait.

## Maintenance

### Good practices

Arch can be very reliable. To make it that way, focus on these actions:
- **Flatpaks, Snaps and AppImages are your best friends:** prioritize packages from Flathub (https://flathub.org/), the Snap Store (https://snapcraft.io/store), and the AppImage Hub (https://www.appimagehub.com/). These packages contain the necessary dependencies to function and will not interfere with system operation. The fewer packages that are installed from the repositories, the lower the chance of bugs after updates.
- **Trust the official repositories:** packages from official repositories, installed using the command `sudo pacman -S`, are synchronized with the system. If Flatpaks are not available, install packages this way.
- **Avoid the Arch User Repository (AUR):** the AUR is a community repository, vulnerable to viruses and broken packages. It's dangerous for people without proper knowledge. I would always avoid it.
- **Don't install random scripts:** do not download and install random scripts from the Internet. They can easily break your system.
- **Always check the Arch Linux website:** before updating your system, always check the Arch website for news about problems and manual interventions.
- **Avoid partial updates:** always update using the command `sudo pacman -Syu` and complete the procedure. Running the command and then aborting the process can unintentionally trigger a partial update when installing a package afterward. Partial updates may create dependency conflicts and break your system.
- **Don't be anxious:** you don't need to update every day. One time per month - during the last weekend - is enough.
- **Try the LTS kernel if necesary:** we have installed the LTS kernel as a backup option. If the mainline kernel introduces problems, then choose LTS during boot.
- **Read the wiki:** the Arch Linux Wiki is one of the most comprehensive resources available. If you have questions about the system or before running any command, read it!

### Updating and cleaning

To update your system, first check the Arch Linux homepage (https://archlinux.org/) to see if any manual intervention is going to be necessary. Then open the Console application and run (pay attention to any notification):
```
sudo pacman -Syu
```
To remove unused packages, run:
```
sudo pacman -Rns $(pacman -Qtdq)
```
To clean the Pacman package manager cache:
```
sudo paccache -r
```
To update Flatpaks, you can use the Software application. However, if you want to use the terminal, run:
```
flatpak update
```
To remove unused Flatpak packages:
```
flatpak uninstall --unused
```

### Error checking on EXT4 drives

If you want to do a routine scan or if you suspect your partition has some issue, first list your devices:
```
lsblk -f
```
Then you need to unmount the partition (if you use LUKS to encrypt the drive, first open it using the key and then unmount the EXT4 partition inside LUKS). Change the path accordingly:
```
sudo umount /mountpoint
```
Now, let's verify, using the parameter -f to force a scan even if the drive seems clean (without issues):
```
sudo fsck -f /dev/mapper/identifier
```
Check if any question about modifying the filesystem appears. To accept, type "y". If you want to automatically accept (this is dangerous, be careful), cancel the verification by pressing Ctrl + C and start it again adding the -y parameter:
```
sudo fsck -fy /dev/mapper/identifier
```
Then check the partition again to see if any issue remains (this may imply that the drive has some hardware-level damage, please always remember to do backups):
```
sudo fsck -f /dev/mapper/identifier
```

## Troubleshooting

### Broken cache on GNOME Software

Sometimes, the cache on GNOME Software breaks and icons stop loading at the store. First, stop any running proccess:
```
pkill -f gnome-software
```
Then clean the store cache:
```
rm -rf ~/.cache/gnome-software
```
Also on /var:
```
sudo rm -rf /var/cache/gnome-software
```
Now open GNOME Software again and let it recreate the icon cache.

### Error checking

Use this command on Console to check if any systemd services have failed:
```
systemctl --failed
```
To check for errors in log files:
```
journalctl -b
```
To see the pacman package installation and update history:
```
nano /var/log/pacman.log
```

### Outdated keyring

If you don't update your system for a long time (for example, 6 months), your keyring may get outdated and the update command will not work. To solve this, run `sudo pacman -S archlinux-keyring` and then try to update again.

### Corrupted Pacman cache

If your system ever crashes when updating, Pacman's download cache may break. Then, do:
```
ps -e | grep pacman
```
And check if anything is using Pacman. If not, run:
```
sudo rm /var/lib/pacman/db.lck
```
To remove the lock.

### Corrupted bootloader (systemd-boot):

If, for whatever reason (it's unusual), your bootloader gets corrupted, you can fix it by using an Arch Linux boot drive to chroot. Boot in the live environment and do:
```
lsblk
```
Search for your main disk's name and then mount it. For example:
```
mount /dev/nvme0n1p2 /mnt
```
Then let's create a temporary boot directory:
```
mkdir -p /mnt/boot
```
Then mount it. For example:
```
mount /dev/nvme0n1p1 /mnt/boot
```
Then enter the chroot environment:
```
arch-chroot -S /mnt
```
Then install the bootloader again:
```
bootctl install
```
And update it:
```
bootctl update
```
And then list the entries to check it worked:
```
bootctl list
```
Then run mkinitcpio:
```
mkinitcpio -P
```
Now unmount the chroot enviroment:
```
umount -R /mnt
```
Now you can reboot your machine, enter your original system and see if it's working fine again:
```
sudo reboot
```

### Steam game adjustments

Some Steam games may require additional steps to work or accept mods. See the list below.

#### Battlefield 4

The game has issues if the FPS rate is too high. Since there is no way to limit the FPS in game, use MangoHUD as described above.

#### Counter-Strike 2

The game may fail to capture mouse inputs. On Steam, insert `SDL_VIDEO_DRIVER=x11 %command%` as a launch option.

#### Cyberpunk (mods)

Open the game at least one time. Then, install the "Protontricks" application and access the game's prefix. Select the option to install Windows components. Choose d3dcompiler_47 and vcrun2022, install and close. On Steam, insert `WINEDLLOVERRIDES="winmm,version=n,b" %command%` as a launch option.

#### Rocket League

The Linux version was discontinued after Epic Games unfortunately bought the game. However, you can force Steam to use Proton Experimental and use the Windows version normally.

#### Rocksmith 2014 Remastered (Real Tone Cable)

Open the game at least one time. Then, install the "Protontricks" application and access the game's prefix. Choose the option to change configurations. Choose `sound=alsa` as the sound engine. Now go back on Protontricks and "execute winecfg". Select the Real Tone Cable as the entry audio source. Now change these options on the Rocksmith.ini file (located at the game's install folder):
```
EnableMicrophone=1
ExclusiveMode=0
LatencyBuffer=1
ForceDefaultPlaybackDevice=0
ForceWDM=0
ForceDirectXSink=0
DumpAudioLog=0
MaxOutputBufferSize=1024
RealToneCableOnly=1
MonoToStereoChannel=0
Win32UltraLowLatencyMode=0
```

#### The Elder Scrolls Online (AddOns)

If the game starts with a black screen, open the game's installation folder and navigate to /game/client/shader_compiler. Copy d3dcompiler_47.dll one level up (placing it directly into the /game/client folder).

Minion is available to install at the Software application to manage AddOns. The folder's default location is `/home/arch/.var/app/com.valvesoftware.Steam/.steam/steam/steamapps/compatdata/306130/pfx/drive_c/users/steamuser/Documents/Elder Scrolls Online/live/AddOns/`.

I also have an application to update Tamriel Trade Centre's (TTC) database. Check the tool's repository: https://github.com/kairand/ttc-eso-linux

#### VRChat

VRChat worlds may not play videos or music. To solve this, use ProtonPlus and install the latest Proton-GE RTSP version. It should detect your Steam install automatically, it's one click to install. Then open Steam, select VRChat's launch options and change the Proton version for the RTSP. Then, when preparing to play VRChat, close Steam and launch it with this option:
```
flatpak run com.valvesoftware.Steam steam://unlockh264/
```