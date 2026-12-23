# Моята конфигурация на NixOS - за стари компютри

Това хранилище съдържа личния ми, тестван файл `configuration.nix` за **NixOS 26.11** с лека графична среда **IceWM**, пълна Българска локализация и шрифтове с Кирилица..
Този процес на инсталация се извършва от командния ред като се използва `Minimal ISO image` от ето тази страница: [NixOS download section](https://nixos.org/download/){:target="_blank" rel="noopener noreferrer"}

## 1. Разделяне и форматиране на диска (/dev/sda)

Първо се увери, че `/dev/sda` е правилният диск (с команда `lsblk` в терминала), след което изпълни ето това:

### GPT таблица
```
parted /dev/sda -- mklabel gpt
```

### Основен дял (root) от 512MB до края
```
parted /dev/sda -- mkpart root ext4 512MB 100%
```

### EFI/boot дял (512MB)
```
parted /dev/sda -- mkpart ESP fat32 1MB 512MB
parted /dev/sda -- set 2 esp on
```

### Форматиране на дисков системен дял
```
mkfs.ext4 -L nixos /dev/sda1
mkfs.fat -F 32 -n boot /dev/sda2
```

## 2. Монтиране и генериране на дисковата конфигурация

```
mount /dev/disk/by-label/nixos /mnt
mkdir -p /mnt/boot
mount -o umask=077 /dev/disk/by-label/boot /mnt/boot
```

### Генерира новия hardware-configuration.nix за машината на която се инсталира NixOS
```
nixos-generate-config --root /mnt
```

## 3. Изтегляне на готовия configuration.nix от GitHub и инсталация

### Заменя шаблонния файл с качения тук готов configuration.nix
```
wget -O /mnt/etc/nixos/configuration.nix https://raw.githubusercontent.com/nnory/nixos-config/main/configuration.nix
```

### Стартиране на инсталацията
```
nixos-install
```

(По време на nixos-install ще те пита да зададеш парола за root.)
## 4. Парола за nasko и рестартиране

Веднага след като nixos-install приключи, задай парола на твоя потребител и рестартирай:

```
nixos-enter --root /mnt -c 'passwd nasko'
reboot
```

## Основни характеристики
* **Буутлоудър:** `systemd-boot` (UEFI / GPT)
* **Графична среда:** `IceWM` с автоматично влизане (`autoLogin`) за потребител `nasko`
* **Клавиатура:** `us,bg` (БДС) с превключване `Left Alt + Left Shift`
* **Звук:** `PipeWire` (с поддръжка на PulseAudio)
* **Локализация и шрифтове:** `Europe/Sofia`, `bg_BG.UTF-8`, `Noto`, `Liberation`, `DejaVu`, `Roboto`, `Inter`, `JetBrains Mono`
* **Основни програми:** Firefox, LibreOffice (`libreoffice-stable`), Double Commander, PeaZip, Kate, Okular, Konsole, SpeedCrunch, Calibre, KeePassXC, qBittorrent, VLC, RetroArch

## Бързо изтегляне по време на инсталация

След като дяловете са форматирани, монтирани в `/mnt` и е изпълнена командата `nixos-generate-config --root /mnt`:

```
wget -O /mnt/etc/nixos/configuration.nix https://raw.githubusercontent.com/nnory/nixos-config/main/configuration.nix
sudo nixos-rebuild switch --upgrade
```

## Обновяване само след промяна в `configuration.nix`

```
sudo nixos-rebuild switch
```
## Изтегляне на подготвен `configuration.nix` от GitHub и прилагане
```
sudo wget -O /etc/nixos/configuration.nix [https://raw.githubusercontent.com/nnory/nixos-config/main/configuration.nix](https://raw.githubusercontent.com/nnory/nixos-config/main/configuration.nix)
sudo nixos-rebuild switch
```

## Преминаване към следваща стабилна версия (например към `27.05`)


### 1. Проверка на текущия канал
```
sudo nix-channel --list
```
### 2. Смяна на канала към новата версия (замени 27.05 със следващата актуална)
```
sudo nix-channel --add [https://channels.nixos.org/nixos-27.05](https://channels.nixos.org/nixos-27.05) nixos
```

### 3. Обновяване на системата към новия канал
```
sudo nixos-rebuild switch --upgrade
```

*(Важно: Не променяй реда `system.stateVersion = "26.11";` в `configuration.nix` — той отговаря за съвместимостта на системните данни от първата инсталация и не пречи на обновяването.)*

### 5. Почистване на стари генерации и освобождаване на място на диска
Изтрива генерациите, по-стари от 14 дни, и почиства неизползваните пакети
```
sudo nix-collect-garbage --delete-older-than 14d
```

