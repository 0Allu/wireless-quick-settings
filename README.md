# Wireless Quick Settings

![Users](.github/badges/users.svg)

[Official Windhawk mod repository](https://github.com/ramensoftware/windhawk-mods/tree/main/mods/wireless-quick-settings.wh.cpp)

[Official Windhawk mod website](https://windhawk.net/mods/wireless-quick-settings)

Made in the same style as [Better Volume Mixer](https://windhawk.net/mods/better-volume-mixer).

Wi-Fi and Bluetooth quick settings for Windows 11, in a system tray flyout. Turn
either radio on or off, join a network, and connect or disconnect Bluetooth
headphones and speakers without opening Settings.

![Wireless Quick Settings demo](https://raw.githubusercontent.com/0Allu/wireless-quick-settings/main/assets/wireless-quick-settings-demo-1.2.0-2.png)

Click the tray icon to open or close the flyout. If the icon is hidden, open the
tray overflow menu and drag it onto the taskbar. Middle-click it to open Windows
Quick Settings.

## Features

* Tiles that turn Wi-Fi and Bluetooth on or off
* Wi-Fi networks with signal strength and security
* Join open, saved and password-protected (WPA2 and WPA3 Personal) networks, and disconnect from them
* Right-click a network to forget it, open its properties or turn automatic connecting on or off
* Paired Bluetooth devices with connection state and battery level
* Pair with nearby Bluetooth devices from the list, including PIN entry
* Connect and disconnect Bluetooth headphones, earbuds and speakers
* Automatic connecting for the audio devices you choose, at sign-in, after sleep and when Bluetooth turns on
* Right-click a Bluetooth device to turn automatic connecting on or off, remove it or open its properties
* One-click Connect and Disconnect buttons on each row
* Cancel a connection or pairing before it finishes
* Airplane mode, Wi-Fi, Bluetooth and mobile hotspot switches in the tray icon's menu, along with Cast and Project
* Tray icon that shows Wi-Fi signal strength, or your own icons
* Compact mode
* Moves notifications out of the way while the flyout is open
* Light, dark and system themes, and an optional accent-colored background
* Background transparency, blur and animations

Networks that need a sign-in, such as work or school networks, open the Windows
network list instead. Non-audio Bluetooth devices connect by themselves or from
Bluetooth settings.

## Custom tray icons

Set **Custom tray icon** to an icon file, or to a folder with an icon for each
state. Name the files like this:

![Tray icons and their file names](https://raw.githubusercontent.com/0Allu/wireless-quick-settings/main/assets/custom-tray-icon-names-1.2.0.png)

`.ico`, `.svg`, `.png`, `.jpg`, `.bmp` and `.gif` files work. If a signal strength
is missing, the closest one is used.

## Hide the Windows network icon

To avoid two network icons, install
[Taskbar tray system icon tweaks](https://windhawk.net/mods/taskbar-tray-system-icon-tweaks)
and enable **Hide network icon** in its settings.
