[[_TOC_]]

# Como hacer chroot en Manjaro
* [Como hacer chroot en Manjaro](https://linuxmanr4.com/2019/01/04/como-hacer-chroot-en-manjaro/)

# Reparar equipo dañado tras actualización fallida
Si el equipo no arranca tras una actualización fallida:
1. Iniciamos desde un pendrive de Manjaro.
    ```bash
    manjaro-chroot -a
    ```
    Seleccionamos **1**.
1. Actualizamos el equipo.    
    ```bash
    pacman -Syyuu
    ```
1. Salimos de chroot.
    ```bash
    exit
    ```
1. Reiniciamos el equipo.

# Atajos de teclado
* [Accesos rápidos de teclado comunes en KDE](https://docs.kde.org/trunk5/es/applications/fundamentals/kbd.html).
* [Arch Linux Keyboard shortcuts](https://wiki.archlinux.org/index.php/Keyboard_shortcuts).