[Главная](Home) · [English](Installation-EN)

# Установка, обновление и деинсталляция

## Требования

Linux с работающим systemd или OpenRC, доступ к GitHub и репозиториям пакетов, свободное место, root или sudo. Проверены Debian и Ubuntu на AMD64/ARM64, включая непривилегированные контейнеры Proxmox VE 9.3.1 ARM64. Сборки Linux: amd64, arm64, 386, armv5, armv6, armv7, s390x. Windows AMD64 распространяется отдельным ZIP; для Docker используется отдельный сценарий README. Наличие архива не означает полную runtime-приёмку каждой архитектуры.

## Быстрая установка

Выполните на целевом сервере по SSH или в консоли контейнера:

```bash
bash -c 'set -eu; export PATH="$PATH:/usr/sbin:/sbin"; admin=(); if ((EUID != 0)); then command -v sudo >/dev/null || { echo "Run as root or use an authorized sudo account" >&2; exit 1; }; admin=(sudo); fi; if ! command -v curl >/dev/null || { [ ! -s /etc/ssl/certs/ca-certificates.crt ] && [ ! -s /etc/pki/tls/certs/ca-bundle.crt ] && [ ! -s /etc/ssl/cert.pem ]; }; then command -v apt-get >/dev/null || { echo "Install curl and CA certificates with your package manager" >&2; exit 1; }; "${admin[@]}" apt-get update; "${admin[@]}" apt-get install -y --no-install-recommends curl ca-certificates; fi; f=$(mktemp); trap "rm -f -- $(printf %q "$f")" EXIT; curl -fsSL --proto "=https" --proto-redir "=https" --retry 3 https://github.com/Xenofan-git/M-UI-Fusion/releases/download/v1.0.0/install.sh -o "$f"; bash -n "$f"; "${admin[@]}" bash "$f" --version v1.0.0'
```

На минимальном Debian/Ubuntu команда сама установит curl и ca-certificates при отсутствии. Установщик проверяет архитектуру, зависимости, систему инициализации и свободное место, скачивает архив, сверяет SHA256SUMS, проверяет запускаемость бинарников. Mihomo устанавливается при необходимости.

При новой установке генерируются свободный пятизначный порт, 16-символьный путь, 14-символьный логин и 16-символьный пароль. TLS-меню: 1 — Let's Encrypt для домена, 2 — короткоживущий IP-сертификат, 3 — существующая пара, 4 — пропустить (по умолчанию). Публичный доступ требует HTTPS и собственной настройки сети.

После запуска службы и включения автозапуска проверяются страница входа и доступный назначенный IPv4 (при LAN-привязке). Итоговая сводка показывает версию панели и Mihomo, ОС, архитектуру, виртуализацию, IP, порт, путь, URL, логин, пароль новой установки, TLS, состояние службы, резервную копию и команду управления. Сохраните URL целиком и пароль в защищённом месте.

## Ручные параметры

Если curl уже установлен, скачайте проверяемый официальный скрипт:

```bash
workdir=$(mktemp -d)
curl -fsSL --proto '=https' --proto-redir '=https' --retry 3 \
  https://github.com/Xenofan-git/M-UI-Fusion/releases/download/v1.0.0/install.sh -o "$workdir/install.sh" &&
bash -n "$workdir/install.sh" &&
sudo bash "$workdir/install.sh" --version v1.0.0 --port 34567 --access lan --no-ssl
```

От root уберите sudo. Порт 34567 — пример, не обязательный порт. `--access lan` — 0.0.0.0; `--access local` — 127.0.0.1; `--listen-ip` — конкретный адрес; `--no-ssl` пропускает TLS. Все параметры: `bash "$workdir/install.sh" --help`. Не открывайте HTTP в интернет.

## Меню существующей установки

| Пункт | Результат |
|---|---|
| 1 — Обновить | Сохраняет конфигурацию, авторизацию, адрес и ядро Mihomo по умолчанию |
| 2 — Переустановить | Новая конфигурация; старый каталог данных сохраняется отдельно |
| 3 — Удалить | Останавливает и отключает службу, удаляет её файл, комплектные бинарники и менеджер; данные остаются |
| 0 / Enter | Отмена |

Для автоматизации после скачивания скрипта выберите **одно** действие:
```bash
sudo bash "$workdir/install.sh" --version v1.0.0 --update
sudo bash "$workdir/install.sh" --version v1.0.0 --reinstall
sudo bash "$workdir/install.sh" --version v1.0.0 --remove
```

При удалении `--remove` сохраняет /usr/local/m-ui/data. Для восстановления с прежними настройками заново скачайте скрипт и примените --update. Полная деинсталляция с данными возможна через `sudo m-ui uninstall` (пункт 13); второй запрос отдельно подтверждает уничтожение данных. N сохраняет их. Прежде чем подтвердить полное удаление, экспортируйте копию вне каталога установки. Не удаляйте чужие службы и внешние TLS-ключи.

## Проверка

```bash
sudo m-ui status
sudo systemctl is-active m-ui
sudo systemctl is-enabled m-ui
sudo /usr/local/m-ui/m-ui version
```

В OpenRC используйте rc-service. Откройте выданный URL с другого разрешённого устройства. Проверка готовности не заменяет проверку фактического клиентского прокси. [LXC](LXC-RU) · [Удалённый доступ](Remote-Access-RU) · [Обновление и откат](Backup-Update-RU) · [Полная SSH-инструкция](https://github.com/Xenofan-git/M-UI-Fusion/blob/main/docs/INSTALL.ru.md).
