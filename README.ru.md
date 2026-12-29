<div align="center">

<img src="assets/logo.svg" width="76" height="76" alt="Логотип Kernlume" />

# Kernlume

**Независимый, локальный и бесплатный центр управления Linux-серверами для macOS.**

Живая SSH-телеметрия, HUD в строке меню, плавающий виджет рабочего стола, встроенный PTY-терминал, двухпанельный SFTP, Docker-контейнеры, службы `systemd` и HTTP health-checks — **без аккаунтов**, **без облачного бэкенда** и **без телеметрии**.

[English](README.md) &nbsp;·&nbsp; **Русский**

[![Релиз](https://img.shields.io/github/v/release/mqpanda/kernlume-releases?label=release&color=22C55E&style=flat-square)](https://github.com/mqpanda/kernlume-releases/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-18181B?style=flat-square)](https://github.com/mqpanda/kernlume-releases/releases/latest)
[![Цена](https://img.shields.io/badge/цена-Бесплатно-22C55E?style=flat-square)](https://github.com/mqpanda/kernlume-releases/releases/latest)
[![Зависимости](https://img.shields.io/badge/сторонних%20зависимостей-0-27272A?style=flat-square)](#безопасность-и-приватность)
[![Телеметрия](https://img.shields.io/badge/телеметрия-0-27272A?style=flat-square)](#безопасность-и-приватность)

**[⬇ Скачать Kernlume v1.0.1 (.dmg)](https://github.com/mqpanda/kernlume-releases/releases/latest)** &nbsp;·&nbsp; [Все релизы и SHA256SUMS](https://github.com/mqpanda/kernlume-releases/releases) &nbsp;·&nbsp; [Установка](#установка) &nbsp;·&nbsp; [Безопасность](SECURITY.md)

</div>

<br />

<p align="center">
  <img src="assets/screenshots/ru/overview.png" width="100%" alt="Kernlume — Центр управления (Обзор)" />
</p>

<br />

## Почему Kernlume

| Принцип | Что это значит на практике |
| :--- | :--- |
| **Без аккаунтов** | Запустил и сразу работаешь. Без регистраций, подписок и триалов. |
| **Без облака** | Между вашим Mac и вашими серверами нет никаких сторонних серверов и прокси. |
| **Local-First** | Все настройки и хосты хранятся только локально (`~/Library/Application Support/Kernlume`, права `0700`/`0600`). |
| **Прямой SSH** | Весь транспорт и криптография работают через системные `/usr/bin/ssh` и `/usr/bin/sftp` вашей macOS. |
| **Бесплатно** | Бесплатно для личного и коммерческого использования. Без рекламы и трекеров. |

---

## Интерфейс и возможности

### Menu Bar HUD и плавающий виджет рабочего стола
Живые метрики CPU, RAM, диска и сети прямо в строке меню macOS, компактный поповер с быстрым переключением серверов и плавающий виджет на рабочем столе.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/ru/menubar.png" width="340" alt="Поповер Kernlume в строке меню" /><br />
      <sub><strong>Поповер в строке меню</strong> — вкладки серверов, 28-сегментные шкалы CPU/RAM/Диск, тренд и сеть</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <br /><br />
      <img src="assets/screenshots/ru/widget.png" width="328" alt="Плавающий виджет рабочего стола Kernlume" /><br /><br />
      <sub><strong>Плавающий виджет</strong> — поверх иконок рабочего стола или поверх всех окон</sub>
    </td>
  </tr>
</table>

### Встроенный PTY-терминал и двухпанельный SFTP
Полноценный интерактивный псевдотерминал (`openpty`, VT100/ANSI/TrueColor) с живыми вкладками и сниппетами команд, а рядом — двухпанельный файловый менеджер `Local | Remote` с Drag &amp; Drop и встроенным редактором конфигов (`⌘S`).

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/ru/terminal.png" width="100%" alt="Встроенный PTY SSH-терминал Kernlume" /><br />
      <sub><strong>PTY SSH-терминал</strong> — поддержка <code>htop</code>, <code>vim</code>, <code>nano</code>, сниппеты и ControlMaster</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/ru/sftp.png" width="100%" alt="Двухпанельный SFTP Kernlume" /><br />
      <sub><strong>Двухпанельный SFTP</strong> — панели Local | Remote, Drag &amp; Drop и редактор по <code>⌘S</code></sub>
    </td>
  </tr>
</table>

### Docker-контейнеры и службы systemd
Статистика CPU/RAM/сети по каждому контейнеру, управление `Стоп / Рестарт / Старт`, просмотр логов `--tail 200`, управление юнитами `systemd` с `journalctl`, защита от случайного перезапуска сети/SSH и автоматическое подавление фантомных сбоев `ifupdown/netplan` в Ubuntu.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/ru/docker.png" width="100%" alt="Управление Docker-контейнерами в Kernlume" /><br />
      <sub><strong>Docker и логи</strong> — живая нагрузка контейнеров, Стоп/Рестарт, логи и алерты падения</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/ru/services.png" width="100%" alt="Управление systemd-сервисами в Kernlume" /><br />
      <sub><strong>Сервисы systemd</strong> — статусы юнитов, Перезапустить, Журнал и защита Сеть/SSH</sub>
    </td>
  </tr>
</table>

### Настройки, алерты, автопоиск `~/.ssh` и переключение языка
Гибкий интервал опроса (`1–300 сек`), пороги алертов CPU/RAM/Диск, нативные macOS-уведомления, автопоиск хостов из `~/.ssh/config`, импорт из Termius (CSV/JSON), переключение языка **English / Русский** и сброс всех локальных данных в 1 клик.

<p align="center">
  <img src="assets/screenshots/ru/settings.png" width="100%" alt="Настройки Kernlume" />
</p>

---

## Безопасность и приватность

- **Ноль сторонних зависимостей:** приложение использует только системные фреймворки Apple (SwiftUI, AppKit, Charts, CryptoKit, UserNotifications).
- **Приватные ключи никогда не читаются:** Kernlume сканирует только имена файлов в `~/.ssh/` и передаёт путь ключа (`-i`) системному `/usr/bin/ssh`, никогда не открывая содержимое ключа.
- **Hardened Runtime и права `0600`:** сборка подписана с macOS Hardened Runtime; локальное состояние сохраняется атомарно с правами `0600` в каталоге `0700`; сокеты `ControlMaster` изолированы в `0700` с `ForwardAgent=no`.
- **Проверка обновлений по SHA-256:** встроенный механизм обновлений сверяет скачанный `.dmg` с `SHA256SUMS` через `CryptoKit` до открытия.
- **Честное раскрытие сетевых запросов:** приложение выходит в сеть строго для:
  1. Прямых SSH/SFTP/PTY-подключений к серверам, которые вы добавили.
  2. Эфемерных HTTP/HTTPS Health Checks (без cookies), которые вы настроили.
  3. **Опциональной** проверки обновлений через GitHub Releases (`api.github.com`) при запуске и раз в 6 часов (отключается в Настройках).

---

## Системные требования

- **macOS 14.0 (Sonoma)** и новее
- **Apple Silicon** (`arm64` — M1 / M2 / M3 / M4)
- Встроенные в macOS `/usr/bin/ssh` и `/usr/bin/sftp`

---

## Установка

1. Скачайте **`Kernlume-1.0.1-macOS-arm64.dmg`** (или `.zip`) из **[последнего релиза](https://github.com/mqpanda/kernlume-releases/releases/latest)**.
2. *(Опционально)* Проверьте контрольную сумму:
   ```bash
   shasum -a 256 -c SHA256SUMS
   ```
3. Откройте `.dmg` и перетащите **Kernlume.app** в папку **Applications (Программы)**.
4. Запустите **Kernlume** из Applications или Spotlight.

> **Важно при первом запуске (ad-hoc сборка):**
> Сейчас Kernlume распространяется как независимая ad-hoc сборка с **Hardened Runtime** (без платной нотарификации Apple Developer ID). Если macOS покажет предупреждение о неподписанном разработчике:
> - **Вариант 1:** Кликните правой кнопкой мыши по `Kernlume.app` → **«Открыть»** → **«Открыть»** (или **Системные настройки → Конфиденциальность и безопасность → «Всё равно открыть»**).
> - **Вариант 2:** Выполните один раз в Терминале:
>   ```bash
>   xattr -dr com.apple.quarantine /Applications/Kernlume.app && open /Applications/Kernlume.app
>   ```

---

## Юридические документы и контакты

- **Документы:** [EULA](docs/EULA.md) · [Политика конфиденциальности](docs/PRIVACY.md) · [Политика безопасности](SECURITY.md) · [Сторонние компоненты](docs/THIRD-PARTY-NOTICES.md)
- **GitHub:** [github.com/mqpanda](https://github.com/mqpanda)
- **Релизы и багрепорты:** [github.com/mqpanda/kernlume-releases](https://github.com/mqpanda/kernlume-releases)
- **Telegram:** [@daniilpraktika](https://t.me/daniilpraktika)

---

<div align="center">
  <sub>© 2026 Kernlume — by <a href="https://github.com/mqpanda">mqpanda</a> (daniilpraktika) · Локальный центр управления серверами для macOS</sub>
</div>
