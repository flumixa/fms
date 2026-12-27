# Flumixa Media Server

> Бесплатное кросс-платформенное десктопное приложение: приём RTMP, A/V микширование с разных камер, запись на диск, автоматизация по расписанию и одновременная трансляция на несколько платформ.

[🇬🇧 In English](./README.md)

![status](https://img.shields.io/badge/status-public%20beta-orange)
![platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-blue)
![price](https://img.shields.io/badge/price-free%20during%20beta-brightgreen)

---

## ⚠️ Публичная бета

FMS находится в **ранней публичной бете**. Основной функционал работает, но возможны баги, периодические крэши и ломающие изменения между версиями. Для production-использования протестируйте свой стрим-pipeline до мероприятия.

Если что-то сломалось — [создайте issue](https://github.com/flumixa/fms/issues/new/choose) с обезличенными фрагментами логов и шагами воспроизведения. Отвечаем в течение нескольких дней.

---

## Что умеет

- **Несколько входов** — приём RTMP из OBS / аппаратных энкодеров / телефона, либо проигрывание локальных медиафайлов в цикле.
- **A/V микшер** — комбинация видео из одного источника с аудио из другого, с опциональным сдвигом для синхронизации губ.
- **Запись** — сохранение любого источника или микса на диск (MP4) одной кнопкой. Настраиваемая папка.
- **Расписание** — автоматизация записей и трансляций (однократно или еженедельно).
- **Мульти-стриминг** — одновременная отправка одного потока на YouTube, Twitch, Kick, Restream или любой кастомный RTMP-эндпоинт.
- **LAN-превью** — переключатель: low-latency HLS feed раздаётся на телефоны / iPad / второй компьютер по QR-коду. Удобно для мониторов или телесуфлёров.
- **Светлая/тёмная тема**, интерфейс на EN/RU.

## Системные требования

| Платформа | Версия / среда сборки | Примечания |
|---|---|---|
| macOS | Рекомендуется macOS 15 | Только Apple silicon (arm64). Входящие в комплект FFmpeg и библиотеки Homebrew собраны на macOS 15; работу этой беты на более ранних версиях не проверяли. |
| Windows | Windows 10 / 11 | x64. Среда выполнения .NET входит в ZIP-архив. |
| Linux | Debian 13 | x64 (amd64). Требуются GTK 4 и GStreamer. Бета собрана на Debian 13; работа в других дистрибутивах не проверялась. |

Размер архива зависит от платформы. Оставьте свободное место для распакованных файлов и записей.

## Установка

Скачайте нативную сборку [v0.3.0-beta.4](https://github.com/flumixa/fms/releases/tag/v0.3.0-beta.4) для вашей ОС:

| Платформа | Скачать |
|---|---|
| macOS (Apple silicon) | [FlumixaMediaServer-macos-native-arm64.tar.gz](https://github.com/flumixa/fms/releases/download/v0.3.0-beta.4/FlumixaMediaServer-macos-native-arm64.tar.gz) |
| Windows (x64) | [FlumixaMediaServer-windows-native-amd64.zip](https://github.com/flumixa/fms/releases/download/v0.3.0-beta.4/FlumixaMediaServer-windows-native-amd64.zip) |
| Linux (x64) | [FlumixaMediaServer-linux-native-amd64.tar.gz](https://github.com/flumixa/fms/releases/download/v0.3.0-beta.4/FlumixaMediaServer-linux-native-amd64.tar.gz) |

Автоматически созданные GitHub архивы «Source code» (ZIP и tar.gz) содержат этот публичный репозиторий релизов и трекера ошибок, а не десктопное приложение.

### macOS

1. Скачайте и распакуйте архив для macOS.
2. Перенесите `FlumixaMac.app` (отображается как Flumixa Media Server) в `/Applications`.
3. Запустите приложение.

У этой беты пока нет подписи и нотаризации Apple. macOS может заблокировать запуск. Ознакомьтесь с [рекомендациями Apple по безопасному открытию приложений](https://support.apple.com/ru-ru/102445). Если система сообщает, что приложение повреждено или изменено, не обходите предупреждение: проверьте контрольную сумму архива, при необходимости скачайте его заново с официальной страницы релиза и сообщите точный текст ошибки и версию macOS, если проблема сохраняется.

### Windows

1. Распакуйте **всё содержимое** ZIP-архива в одну папку.
2. Запустите из этой папки `FlumixaMediaServer.exe`. Отдельно устанавливать .NET Desktop Runtime не нужно.

У беты пока нет цифровой подписи. Если Windows покажет предупреждение SmartScreen, проверьте источник загрузки и контрольную сумму перед решением о запуске. При неожиданном предупреждении сообщите о нём, не отключая защиту.

### Linux

В Debian 13 установите нативные зависимости, включая GTK 4 sink для GStreamer, необходимый для HLS-превью:

```bash
sudo apt update
sudo apt install libgtk-4-1 libgstreamer1.0-0 libgstreamer-plugins-base1.0-0 \
  gstreamer1.0-gtk4 gstreamer1.0-plugins-base gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad gstreamer1.0-libav
```

В каталоге со скачанным архивом:

```bash
mkdir FlumixaMediaServer
tar -xzf FlumixaMediaServer-linux-native-amd64.tar.gz -C FlumixaMediaServer
cd FlumixaMediaServer
./FlumixaMediaServer
```

Не отделяйте папку `sidecar/` от исполняемого файла. Они находятся в корне архива, поэтому распакуйте его в новую пустую папку. В других дистрибутивах названия пакетов и версии библиотек могут отличаться.

### Проверка загрузки

Контрольные суммы SHA-256 нативных архивов на странице релиза:

| Архив | SHA-256 |
|---|---|
| `FlumixaMediaServer-macos-native-arm64.tar.gz` | `c7f8bbbe26bf9d4af43c3242d4d35cd8bf81c1ae8f28df1183efa9452aec66c8` |
| `FlumixaMediaServer-windows-native-amd64.zip` | `c102cac8384b10908213f0606b3d9e979f76317952ad167d6f59e2ca1b5ae813` |
| `FlumixaMediaServer-linux-native-amd64.tar.gz` | `c414de12bb0cf41da894647a6fdb42e2db6364e12c5f8f00e8628451246828a3` |

Сравните результат `shasum -a 256 FlumixaMediaServer-macos-native-arm64.tar.gz` в macOS, `sha256sum FlumixaMediaServer-linux-native-amd64.tar.gz` в Linux или `Get-FileHash -Algorithm SHA256 FlumixaMediaServer-windows-native-amd64.zip` в PowerShell с соответствующей контрольной суммой. Совпадение подтверждает целостность загруженного файла относительно опубликованного релиза, но не заменяет цифровую подпись и нотаризацию.

## Быстрый старт

1. Добавь источник: **Источники → Добавить источник** → имя, режим (приём RTMP или локальный файл).
2. Для RTMP: скопируй публишер-URL в OBS (`Настройки → Трансляция → Произвольный`) и запусти стрим. Источник появится в превью FMS через ~3 секунды.
3. Добавь назначение: **Назначения → Добавить назначение** → выбери YouTube/Twitch/etc., вставь свой stream key.
4. Жми **В эфир** в верхней панели.

Локальный стриминг-сервер пишет лог в следующие папки (по умолчанию):
- macOS: `~/Library/Application Support/Flumixa/flumixad.log`
- Windows: `%AppData%\Flumixa\flumixad.log`
- Linux: `$XDG_CONFIG_HOME/Flumixa/flumixad.log` (по умолчанию `~/.config/Flumixa/flumixad.log`)

Прикладывайте только соответствующий фрагмент лога. Перед публикацией логов, скриншотов и видео удалите ключи трансляций, пароли, токены авторизации, приватные RTMP-адреса, закрытые эндпоинты и персональные данные.

## Цена и лицензия

**В период публичной беты — полностью бесплатно, без ограничений.**

В будущем FMS перейдёт на freemium-модель. Бесплатный тариф сохранит ключевые возможности микширования / стриминга / записи. Из платного функционала рассматриваем: облачный relay, расширенное расписание, пресеты транскодирования, дашборд мониторинга, синхронизация между несколькими машинами. Цены пока не определены.

Бинарники распространяются по проприетарной лицензии — перераспространение и реверс-инжиниринг запрещены. Исходный код в приватном репозитории; этот GitHub-репо только для релизов и issue-трекера.

Использованные open-source проекты с их лицензиями перечислены в окне "О программе" в самом приложении.

## Сообщить о проблеме

[**Создать issue**](https://github.com/flumixa/fms/issues/new/choose) — есть шаблоны для багрепортов и feature requests.

Для багов укажи:
- ОС + версия (`uname -a` на macOS/Linux, `winver` на Windows)
- Версия FMS (видна в окне "О программе")
- Шаги воспроизведения
- Относящийся к проблеме фрагмент `flumixad.log` без конфиденциальных данных (путь выше)

## Roadmap

Ближайшие релизы:
- Цифровая подпись и нотаризация для macOS
- Universal macOS бинарь (Intel + Apple Silicon)
- NSIS-инсталлятор для Windows с записью в меню Пуск
- Уведомления об обновлениях

Среднесрочно:
- Облачный relay (платный)
- Audio-only режим для подкаст-сценариев
- Health-check stream key перед выходом в эфир
- Авто-загрузка VOD после записи

Что-то конкретное нужно? Создавай feature request — ранние пользователи определяют приоритеты.

## Стек технологий

Стоит на отличных open-source проектах:

- Нативные десктопные интерфейсы: SwiftUI для macOS, WPF (.NET 8) для Windows и GTK 4 (Go) для Linux
- Локальный Go-демон (`flumixad`) с Flumixa Core на основе [datarhei Core](https://github.com/datarhei/core)
- [FFmpeg](https://ffmpeg.org) — кодирование, декодирование, мультиплексирование и стриминг
- Нативное HLS-превью: AVPlayer в macOS, LibVLCSharp в Windows, GStreamer в Linux

---

© 2026 Alexander Sharapov. Все права защищены.
