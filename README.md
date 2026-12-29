# cool-retro-term

|> Default Amber|C:\ IBM DOS|$ Default Green|
|---|---|---|
|![Default Amber Cool Retro Term](https://user-images.githubusercontent.com/121322/32070717-16708784-ba42-11e7-8572-a8fcc10d7f7d.gif)|![IBM DOS](https://user-images.githubusercontent.com/121322/32070716-16567e5c-ba42-11e7-9e64-ba96dfe9b64d.gif)|![Default Green Cool Retro Term](https://user-images.githubusercontent.com/121322/32070715-163a1c94-ba42-11e7-80bb-41fbf10fc634.gif)|

## Description
cool-retro-term is a terminal emulator which mimics the look and feel of the old cathode tube screens.
It has been designed to be eye-candy, customizable, and reasonably lightweight.

It uses the QML port of qtermwidget (Konsole): https://github.com/Swordfish90/qmltermwidget.

This terminal emulator works under Linux and macOS and requires Qt6.

Settings such as colors, fonts, and effects can be accessed via context menu.

## Screenshots
![Image](<https://i.imgur.com/TNumkDn.png>)
![Image](<https://i.imgur.com/hfjWOM4.png>)
![Image](<https://i.imgur.com/GYRDPzJ.jpg>)

## Install

If you want to get a hold of the latest version, just go to the Releases page and grab the latest AppImage (Linux) or dmg (macOS).

Alternatively, most distributions such as Ubuntu, Fedora or Arch already package cool-retro-term in their official repositories.

## Building

### Linux

Clone the repository with its submodules:

```sh
git clone --recurse-submodules https://github.com/Swordfish90/cool-retro-term.git
cd cool-retro-term
```

Install a C++ compiler, make, and the Qt 6 development packages for QML,
Quick, Widgets, SQL, Quick Controls 2, and Shader Tools. Shader Tools must
include the `qsb` executable. Package names vary by distribution.

Use the Qt 6 qmake executable (often named `qmake6` on Debian-based systems).
Check its version before building:

```sh
qmake6 -query QT_VERSION
# The version must start with 6.
qmake6 cool-retro-term.pro
make -j"$(nproc)"
```

If your distribution names the Qt 6 executable `qmake`, use that command
instead after checking `qmake -query QT_VERSION`. Run
`git submodule update --init --recursive` if you cloned without submodules.

### macOS

See the [macOS build instructions](https://github.com/Swordfish90/cool-retro-term/wiki/Build-Instructions-(macOS)).
