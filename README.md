# Моята конфигурация на NixOS - за стари компютри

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

Ето готовата, допълнена секция за твоя **`README.md`**, в която вече е включено и преминаването към следваща стабилна версия на NixOS:

```markdown
## Обновяване на NixOS

### 1. Обновяване на каналите и системата (пакети и сигурност)
```bash
# Изтегля последните версии на пакетите и прилага промените
sudo nixos-rebuild switch --upgrade

```

### 2. Обновяване само след промяна в `configuration.nix`

```bash
sudo nixos-rebuild switch

```

### 3. Изтегляне на обновен `configuration.nix` от GitHub и прилагане

```bash
sudo wget -O /etc/nixos/configuration.nix [https://raw.githubusercontent.com/nnory/nixos-config/main/configuration.nix](https://raw.githubusercontent.com/nnory/nixos-config/main/configuration.nix)
sudo nixos-rebuild switch

```

### 4. Преминаване към следваща стабилна версия (например към `27.05`)

```bash
# 1. Проверка на текущия канал
sudo nix-channel --list

# 2. Смяна на канала към новата версия (замени 27.05 със следващата актуална)
sudo nix-channel --add [https://channels.nixos.org/nixos-27.05](https://channels.nixos.org/nixos-27.05) nixos

# 3. Обновяване на системата към новия канал
sudo nixos-rebuild switch --upgrade

```

*(Важно: Не променяй реда `system.stateVersion = "26.11";` в `configuration.nix` — той отговаря за съвместимостта на системните данни от първата инсталация и не пречи на обновяването.)*

### 5. Почистване на стари генерации и освобождаване на място на диска

```bash
# Изтрива генерациите, по-стари от 14 дни, и почиства неизползваните пакети
sudo nix-collect-garbage --delete-older-than 14d

```

