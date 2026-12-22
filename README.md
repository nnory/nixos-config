# Моята конфигурация за NixOS - за стари компютри

Това хранилище съдържа личния ми, тестван файл `configuration.nix` за **NixOS 26.11** с лека графична среда **IceWM**, пълна българска локализация и кирилски шрифтове.
Този процес на инсталация се извършва от командния ред като се използва `Minimal ISO image` от ето тази страница: [NixOS download section](https://nixos.org/download/)

## Основни характеристики
* **Буутлоудър:** `systemd-boot` (UEFI / GPT)
* **Графична среда:** `IceWM` с автоматично влизане (`autoLogin`) за потребител `nasko`
* **Клавиатура:** `us,bg` (БДС) с превключване `Left Alt + Left Shift`
* **Звук:** `PipeWire` (с поддръжка на PulseAudio)
* **Локализация и шрифтове:** `Europe/Sofia`, `bg_BG.UTF-8`, `Noto`, `Liberation`, `DejaVu`, `Roboto`, `Inter`, `JetBrains Mono`
* **Основни програми:** Firefox, LibreOffice (`libreoffice-stable`), Double Commander, PeaZip, Kate, Okular, Konsole, SpeedCrunch, Calibre, KeePassXC, qBittorrent, VLC, RetroArch

## Бързо изтегляне по време на инсталация

След като дяловете са форматирани, монтирани в `/mnt` и е изпълнена командата `nixos-generate-config --root /mnt`:

```bash
wget -O /mnt/etc/nixos/configuration.nix https://raw.githubusercontent.com/nnory/nixos-config/main/configuration.nix
