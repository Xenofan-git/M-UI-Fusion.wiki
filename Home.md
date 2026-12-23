# M-UI Fusion — официальная документация

**Русский** · [English documentation](Home-EN)

M-UI Fusion — открытая панель управления Mihomo на основе m-ui v0.3.3, с собственными механизмами подписок, балансировщиков, маршрутизации, мониторинга и восстановления ядра. Это руководство описывает именно форк **Xenofan-git/M-UI-Fusion**, стабильную ветку v1.0.2, а не оригинальный m-ui и не HydraRoute Core.

[Репозиторий](https://github.com/Xenofan-git/M-UI-Fusion) · [Скачать v1.0.2](https://github.com/Xenofan-git/M-UI-Fusion/releases/tag/v1.0.2) · [Быстрая установка](Installation-RU) · [Обновление и резервные копии](Backup-Update-RU)

## Руководство пользователя

- [Первая настройка с нуля](Quick-Start-RU)
- [Обзор и архитектура](Overview-RU)
- [Установка и деинсталляция](Installation-RU)
- [Docker: установка и обслуживание](Docker-RU)
- [LXC и Proxmox](LXC-RU)
- [Настройки панели и безопасность](Panel-Settings-RU)
- [Входящие и исходящие подключения](Connections-RU)
- [Подписки на VPN-узлы](Subscriptions-RU)
- [Балансировщики и фильтры](Balancers-RU)
- [Маршрутизация и Geo](Routing-RU)
- [DNS и Sniffer](DNS-Sniffer-RU)
- [Настройки TProxy](TProxy-RU)
- [Smart Health Monitor](Smart-Health-RU)
- [Watchdog Mihomo](Watchdog-RU)
- [Диагностика и журналы](Diagnostics-RU)
- [TLS, Tailscale и удалённый доступ](Remote-Access-RU)
- [Резервное копирование и обновление](Backup-Update-RU)
- [Управление через SSH](SSH-Management-RU)
- [Клиентские подписки и Multi-control](Client-Subscriptions-RU)
- [Решение проблем](Troubleshooting-RU)

## Что важно знать

- M-UI Fusion не меняет системную маршрутизацию, LTE и Tailscale по умолчанию. При явном включении TProxy создаёт только собственные правила для выбранного LAN-интерфейса.
- Smart Health Monitor и Watchdog — отдельные, настраиваемые механизмы. Мониторинг внешних ресурсов не доказывает доступность каждого клиентского соединения.
- Скачивайте установщик из Releases; веб-обновлятор сравнивает контрольные суммы сборок. [Изменения v1.0.2](https://github.com/Xenofan-git/M-UI-Fusion/releases/tag/v1.0.2).

Документация составлена по коду и испытаниям нашего форка. Исходный проект: [RomanovCaesar/m-ui](https://github.com/RomanovCaesar/m-ui), ядро: [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo). Лицензия GPL-3.0. Используйте систему только в разрешённых сетях.
