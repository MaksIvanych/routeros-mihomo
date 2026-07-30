# RouterOS + Mihomo (VLESS)

Конфигурация и пошаговая инструкция по настройке VLESS-туннеля через **mihomo** в контейнере MikroTik RouterOS, с маршрутизацией трафика по правилам.

---

## 📋 Содержание

- [Что использовано за основу](#-что-использовано-за-основу)
- [Структура файлов](#-структура-файлов)
- [Шаг 1 — Пакет container и device-mode](#шаг-1--пакет-container-и-device-mode)
- [Шаг 2 — Сетевая инфраструктура для контейнера](#шаг-2--сетевая-инфраструктура-для-контейнера)
- [Шаг 3 — Таблица маршрутизации](#шаг-3--таблица-маршрутизации)
- [Шаг 4 — Файрвол](#шаг-4--файрвол)
- [Шаг 5 — Mount для конфига](#шаг-5--mount-для-конфига)
- [Шаг 6 — config.yaml](#шаг-6--configyaml)
- [Шаг 7 — Контейнер](#шаг-7--контейнер)
- [Шаг 8 — ENV переменные](#шаг-8--env-переменные)
- [Шаг 9 — Запуск и проверка](#шаг-9--запуск-и-проверка)
- [Шаг 10 — DoH (опционально)](#шаг-10--doh-опционально-рекомендуется)
- [Управление](#-управление)

---

## 🧩 Что использовано за основу

- [mihomo-rule-sets](https://github.com/legiz-ru/mihomo-rule-sets)
- [mihomo](https://github.com/MetaCubeX/mihomo)

## 📁 Структура файлов

| Файл | Назначение |
|---|---|
| `config.yaml` | конфигурация mihomo |

---

> **Примечание:** флешка уже отформатирована (ext4) под контейнер — шаг форматирования пропускаем.

## Шаг 1 — Пакет container и device-mode

```routeros
/system package print
```

Если `container` отсутствует — скачать Extra Packages с [mikrotik.com/download](https://mikrotik.com/download), залить `.npk` через Winbox (`Files → Upload`), затем:

```routeros
/system reboot
```

Проверить и включить container в device-mode:

```routeros
/system/device-mode/print
/system/device-mode/update container=yes
```

> ⚠️ После этой команды — **полный power cycle** (выключить питание и включить заново). Обычный `/system reboot` device-mode **не подтверждает**.

---

## Шаг 2 — Сетевая инфраструктура для контейнера

Существующий LAN-бридж не трогаем — под контейнер выделяется отдельный изолированный сегмент.

```routeros
/interface/bridge add name=container
/ip/address add address=192.168.89.1/24 interface=container network=192.168.89.0
/interface/veth add address=192.168.89.2/24 gateway=192.168.89.1 name=vless
/interface/bridge/port add bridge=container interface=vless
/interface list member add list=VPN interface=vless
```

---

## Шаг 3 — Таблица маршрутизации

```routeros
/routing table add disabled=no fib name=to_vpn_table
/ip route add dst-address=0.0.0.0/0 gateway=192.168.89.2 distance=1 routing-table=to_vpn_table
```

---

## Шаг 4 — Файрвол

### Исключения

Устройства/хосты, которые всегда идут напрямую:

```routeros
/ip firewall address-list add list=vpn-exclude address=ВАШ_IP_VLESS_СЕРВЕРА comment="VLESS server"
# /ip firewall address-list add list=vpn-exclude address=172.16.16.X comment="device-direct"
```

### NAT

```routeros
/ip firewall nat add chain=srcnat src-address=192.168.89.0/24 action=masquerade comment="VPN-container-nat"
```

### Mangle

> ⚠️ **Порядок правил критичен — не менять местами.**

```routeros
/ip firewall mangle add action=change-mss chain=forward new-mss=1360 out-interface=container passthrough=yes protocol=tcp tcp-flag=syn tcp-mss=1453-65535 comment="VPN-MSS"

/ip firewall mangle add action=accept chain=output dst-address-list=vpn-exclude comment="VPN-exclude-output"

/ip firewall mangle add action=mark-connection chain=prerouting src-address=172.16.16.0/24 dst-address=!172.16.16.0/24 connection-mark=no-mark connection-nat-state=!dstnat in-interface-list=!WAN src-address-list=!vpn-exclude new-connection-mark=to_vpn_mark passthrough=yes comment="VPN-mark-conn"

/ip firewall mangle add action=mark-routing chain=prerouting connection-mark=to_vpn_mark new-routing-mark=to_vpn_table passthrough=no in-interface=!container comment="VPN-mark-route"
```

**Fasttrack** (если есть правило в Filter Rules — иначе помеченный трафик будет его обходить):

```routeros
/ip firewall filter set [find action~"fasttrack-connection"] connection-mark=!to_vpn_mark
```

---

## Шаг 5 — Mount для конфига

```routeros
/file/add name=usb1/mihomo type=directory
/container mounts add list=mihomo src=usb1/mihomo dst=/etc/mihomo
/container mounts print
```

Ожидаемый результат:

```
NAME=mihomo SRC=usb1/mihomo DST=/etc/mihomo READ-ONLY=no
```

---

## Шаг 6 — config.yaml

Загрузить через Winbox (`Files → Upload` → перетащить в `usb1/mihomo`).

> ⚠️ Файл строго в **LF**, не CRLF (Notepad++ / VS Code → `EOL: LF`).

Используемые rule-sets:

1. **ru-bundle** (с ASN-блоком) — itdoginfo-inside-russia + no-russia-hosts + antifilter-community + rknasnblock
2. **oisd + m0zgen/bld-agregator** — блокировка рекламы/трекеров/NSFW
3. **re-filter** — заблокированные в РФ домены и IP (базовый вариант, без ECH/noECH-разделения)
4. **other rule-sets** — торренты, ru-app-list, games-direct, discord-voice-ips

---

## Шаг 7 — Контейнер

```routeros
/container add interface=vless logging=yes remote-image=registry-1.docker.io/wiktorbgu/mihomo-mikrotik:latest root-dir=usb1/container mountlist=mihomo dns=8.8.8.8,8.8.4.4 start-on-boot=yes
```

---

## Шаг 8 — ENV переменные

```routeros
/container envs add list=mihomo key=CONFIG value="config.yaml"
/container envs add list=mihomo key=SRV1 value="vless://СТРОКА ПОДКЛЮЧЕНИЯ VLESS"
/container set 0 envlists=mihomo
/container set 0 workdir=/
```

> ℹ️ `SRV1` обязателен даже при кастомном `config.yaml` — без него контейнер не стартует корректно.

---

## Шаг 9 — Запуск и проверка

```routeros
/container start 0
/log print follow where topics~"container"
```

В логах должно быть:

- `CONFIG=config.yaml`
- загрузка каждого `rule-provider` без ошибок (`ru-bundle`, `rknasnblock`, `oisd_*`, `bld-agregator`, `refilter_domains`, `refilter_ipsum`, `torrent-*`, `ru-app-list`, `games-direct`, `discord-voice-ips`)
- `Initial configuration complete`

Проверить, что провайдеры реально подтянулись, через API дашборда:

```
http://192.168.89.2:9090/ui/
```

Раздел **Rules / Providers** — у каждого должно быть ненулевое количество записей (`Count`) и дата последнего обновления.

---

## Шаг 10 — DoH (опционально, рекомендуется)

```routeros
/ip dns static add type=A name=dns.google address=8.8.8.8
/ip dns static add type=A name=dns.google address=8.8.4.4
/ip dns set use-doh-server=https://dns.google/dns-query verify-doh-cert=yes doh-max-server-connections=100 doh-max-concurrent-queries=300 doh-timeout=10s
/ip dhcp-client set numbers=0 use-peer-dns=no
/ip dns set servers="" allow-remote-requests=yes
```

---

## 🛠 Управление

**Панель mihomo:** `http://192.168.89.2:9090/ui/`

**Добавить устройство в обход VPN:**

```routeros
/ip firewall address-list add list=vpn-exclude address=172.16.16.X comment="имя"
```

**Убрать из исключений:**

```routeros
/ip firewall address-list remove [find list=vpn-exclude address=172.16.16.X]
```

**Обновить rule-providers вручную:** кнопка **Update** у каждого провайдера в разделе Rules панели, либо перезапуск контейнера (провайдеры и так обновляются раз в сутки, `interval: 86400`).
