<!--suppress HtmlDeprecatedAttribute, HttpUrlsUsage -->

<div align="center">
  <p>
    <picture>
      <source srcset="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/app/src/main/res/mipmap-night/ic_launcher.png?raw=true" media="(prefers-color-scheme: dark)" />
      <img src="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/app/src/main/res/mipmap/ic_launcher.png?raw=true" alt="autojs6-plugin-three-shell-terminal-ic-launcher" border="0" width="128" />
    </picture>
  </p>

  <p>Многосеансовый терминал для AutoJs6 и его скриптов, запускающий системную оболочку в pty, с фоновыми сеансами, панелью клавиш и командами Node.js</p>

  <p>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/releases"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal?label=Release"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/issues"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal?color=A24232&label=Issues"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal?color=534BAE&label=License"/></a>
  </p>
</div>

******

### Языки

******

Текущий README.md поддерживает следующие языки:

- [简体中文 [zh-Hans]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-zh-Hans.md)
- [繁體中文 (香港) [zh-Hant-HK]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-zh-Hant-HK.md)
- [繁體中文 (台灣) [zh-Hant-TW]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-zh-Hant-TW.md)
- [English [en]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-en.md)
- [Français [fr]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-fr.md)
- [Español [es]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-es.md)
- [日本語 [ja]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-ja.md)
- [한국어 [ko]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-ko.md)
- Русский [ru] # текущий
- [العربية [ar]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-ar.md)

******

### Введение

******

3-Shell Terminal берет на себя встроенный терминал AutoJs6: переключатель "Терминал" в боковом меню, пункт "Открыть в терминале" в меню папок файлового менеджера и на панели проекта, а также глобальный объект `terminal` на стороне скрипта для открытия, управления и наблюдения за сеансами. Каждый сеанс - это системная оболочка (`/system/bin/sh`) в pty, которая продолжает работать в фоне после выхода с экрана.

AutoJs6 обнаруживает плагин через его Binder-сервис, открывает экран терминала явным Intent и через Binder читает число сеансов, закрывает все сеансы или управляет сеансами скриптов; вывод сеанса возвращается скриптам по каналу. Если установлен плагин Node.js Runtime, терминал напрямую читает его контракт манифеста, проверяет подпись и загрузчик и предоставляет node / npm / npx / corepack / yarn / pnpm.

******

### Состояние

******

Версия 1.2.0 дополняет отдельный терминал, фоновые сеансы, интерактивные API сценариев и настройки цветами и шрифтами терминала, уведомлениями о завершении команд и доверием к сторонним подписям Node.js. Полные API требуют AutoJs6 6.8.0 сборки 5315 или новее; базовый протокол требует сборку 5304, а пункт плагина в меню папок файлового менеджера требует сборку 5320. Поддерживается Android 7.0 и новее.

******

### Возможности

******

Плагин предоставляет следующие возможности:

- Несколько сеансов: создание, переключение, закрытие и менеджер сеансов; служба переднего плана сохраняет сеансы после выхода с экрана, а ее уведомление показывает текущую папку и число сеансов с действием "Закрыть сеансы".
- Экран терминала: двухрядная панель клавиш (Esc / Tab / Ctrl / стрелки / частые символы), системное выделение текста с Копировать / Выделить все, копирование и отправка расшифровки, размер текста, вставка и очистка; четыре цветовые схемы терминала (как оформление / темная / светлая / с оттенком цвета темы) и шрифт терминала (системный моноширинный или встроенный JetBrains Mono без лигатур).
- Редактор команд: вставка из меню или IME из нескольких строк или более 80 символов открывает полный текст с переносом строк. Вставьте его в текущий терминал или выполните в новом сеансе текущего каталога с показом команды и кода завершения (до 16 KiB). Временные переменные и интерактивный вход su не наследуются; добавьте su в команды, требующие Root. Отправленный текст хранится только в памяти сеанса и доступен для просмотра и копирования в меню текстовых действий.
- Инструменты Node.js: при установленном плагине Node.js Runtime (1.5.0+) доступны node / npm / npx / corepack / yarn / pnpm, настройки реестра npm и "игнорировать скрипты установки", а также меню пакетов (npm init / install / run script и другое).
- Точки входа AutoJs6: переключатель бокового меню (число сеансов, закрыть все), "Открыть в терминале" в меню папок файлового менеджера и на панели проекта. Начиная со сборки AutoJs6 5320 пункт меню папок предоставляет плагин по протоколу Explorer Action, а AutoJs6 передает только путь выбранной папки. Начиная с AutoJs6 6.8.1 этот пункт находится в подменю `3-Shell Terminal`.
- API скриптов `terminal` (псевдоним `$terminal`): управление сеансами, видимое выполнение (`exec`, `npm.run`) и объект сеанса с событиями `output` / `exit`, `write` и `waitFor`; каждая ошибка - `TerminalError` со стабильным `code`.
- Уведомления о завершении команд: когда команда без интерактивной оболочки (например, `exec` сценария с `keepOpen: false`) завершается сама, уведомление открывает конец ее вывода, чтобы скопировать его, отправить или снова открыть терминал в ее папке; уведомление называет только сеанс и папку, но не команду и не вывод, и его можно отключить в настройках.
- Отдельное приложение: значок запуска сразу открывает терминал; страница настроек (оформление вслед за AutoJs6, размер текста, цвета и шрифт терминала, реестр npm, интеграция Node.js, доверенные подписи Node.js, уведомления о завершении команд, доступ ко всем файлам, очистка данных терминала), О программе и история выпусков.

******

### Использование

******

1. Установите APK плагина, соответствующий ABI устройства (или универсальный APK), из [Releases](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/releases) на устройство с AutoJs6 сборки 5304 (6.8.0) или новее.
2. Откройте центр плагинов AutoJs6, убедитесь, что `3-Shell Terminal` распознан, и включите его.
3. Включите "Терминал" в боковом меню AutoJs6, выберите "Открыть в терминале" для папки в файловом менеджере или вызовите `terminal.open(...)` из скрипта. Предоставьте "Доступ ко всем файлам", когда плагин попросит, чтобы входить в папки общего хранилища, например `/sdcard`.

******

### Команды Node.js

******

Как терминал получает node / npm и какие есть ограничения:

- Требуется плагин Node.js Runtime 1.5.0 или новее; плагин читает его контракт манифеста, проверяет подпись, загрузчик и архив npm / corepack и при каждом запуске сеанса связывает команды в `PATH`. Без плагина или при неудачной проверке терминал остается рабочим, но без этих команд.
- Android запрещает выполнение файлов, записанных приложением. npm по умолчанию отключает ссылки bin, поэтому `node_modules/.bin/*` и `npx <пакет>` не могут напрямую запускать точки входа пакетов. Используйте `node node_modules/<пакет>/<вход>.js`. Нативные исполняемые файлы из npm завершаются с `EACCES`, а нативные дополнения (`.node`) не загружаются.
- corepack по умолчанию использует встроенные pnpm 11.x и Yarn 1.x (`COREPACK_DEFAULT_TO_LATEST=0`) и скачивает явно указанную версию по запросу; реестр npm можно переключить на npmmirror или свой https-адрес в настройках.

******

### Быстрый старт

******

Скрипт, который открывает папку скрипта, видимо устанавливает зависимости и ждет результата, а также управляет интерактивной командой (доступно с этапа P4):

```js
// Open the script directory in the terminal; the screen comes to the front and the session keeps running in the background.
let session = terminal.open(files.cwd());
console.log(session.id, terminal.sessions().length);

// Visible execution: install dependencies in a session the user can watch and wait for the exit code (0 = no timeout).
let install = terminal.exec('npm install', { cwd: '/sdcard/Scripts/my-project', keepOpen: false, wait: true, timeout: 0 });
toastLog('npm install exited with ' + install.exitCode);

// Drive an interactive command: output / exit events, write and waitFor; every failure is a TerminalError with a stable code.
let driven = terminal.exec('sleep 1; printf "name? "; read name; echo "received:$name"; sleep 1', {
    cwd: files.cwd(), show: true, keepOpen: false,
});
driven.on('output', line => { if (/name\?/.test(line)) driven.write('AutoJs6\n'); });
driven.on('exit', code => console.log('Session exited with ' + code));
console.log(driven.waitFor(/received:AutoJs6/, 15e3));
```

******

### Совместимость

******

Факты платформы, определяющие возможности плагина:

- Android 7.0 (API 24) и новее; APK для arm64-v8a, armeabi-v7a, x86_64 и x86 плюс универсальный APK, нативные библиотеки выровнены по страницам 16 КБ; сборка хоста и плагин проверяются вместе на матрице устройств из [ROADMAP.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/ROADMAP.md).
- Процессы терминала работают под собственным uid и разрешениями плагина и не наследуют разрешения AutoJs6; для команд, которым нужны разрешения AutoJs6, используйте API скриптов `shell()`.
- Сеансы живут, пока жив процесс плагина; после его завершения системой они не восстанавливаются, что служба переднего плана и ее уведомление делают маловероятным.

******

### Частые вопросы

******

- **Почему `cd /sdcard/Scripts` не работает?** Плагину нужно собственное разрешение на хранилище. Откройте настройки плагина или следуйте баннеру терминала, чтобы предоставить "Доступ ко всем файлам" (Android 11+) или разрешение на хранилище в старых системах.
- **Может ли терминал открыть папку `content://` (например, выданную через системный выбор файлов)?** Нет. Оболочка входит только в настоящие пути файловой системы, а адрес `content://` доступен лишь через своего поставщика содержимого. API сценариев отклоняет такие адреса; другие входы возвращаются в домашнюю папку с уведомлением. Для общего хранилища используйте путь вида `/sdcard/...` и разрешите доступ ко всем файлам.
- **Почему нет команды node?** Установите плагин Node.js Runtime (1.5.0+) из центра плагинов AutoJs6; "проверка окружения" в настройках плагина показывает точную причину (отсутствует, слишком старый, недоверенная подпись или неисполняемый загрузчик). Для недоверенной подписи диагностика показывает ее SHA-256; после подтверждения доверия новые сеансы смогут использовать ее команды.
- **Может ли система остановить фоновые сеансы?** Да. После завершения процесса плагина сеансы не восстанавливаются. В HyperOS, MIUI и других системах разрешите уведомления и фоновую работу в настройках Android. Открытие терминала повторяет запуск защиты, когда это разрешено. Выход с экрана обычно сохраняет сеансы, но служба не обходит системные ограничения.

******

### Разрешения и безопасность

******

Плагин соблюдает явные границы:

- Binder-сервис и вход на экран защищены разрешением подписи `org.autojs.permission.PLUGIN` и проверяют подпись вызывающего, поэтому доступ есть только у AutoJs6; вход с ярлыка лишь открывает терминал и не принимает внешних команд.
- Разрешение на хранилище ("Доступ ко всем файлам" на Android 11+) используется только для входа в выбранные вами папки; терминал никогда не сканирует и не отправляет файлы.
- Разрешение `INTERNET` используется командами, которые вы запускаете в оболочке (например `npm install`), и ручной проверкой выпусков через фиксированный GitHub Releases API этого плагина; сам плагин никогда не выходит в сеть в фоне.
- Загрузчик плагина Node.js Runtime исполняется только при официальной подписи, подписи, совпадающей с этим плагином, или подписи, которой вы доверились после проверки ее SHA-256 на экране диагностики окружения (доверие можно отозвать в настройках); плагин не записывает ввод и вывод сеансов и исключает свое приватное хранилище из резервных копий.

Получайте плагин только со страницы официальных [Releases](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/releases) или из центра плагинов AutoJs6. Пакеты из неизвестных источников могут не пройти проверку хоста или нести риски, даже если номер версии выглядит одинаково.

******

### Интерфейс плагина

******

Следующая информация предназначена разработчикам хоста AutoJs6 и плагинов; хост использует эти идентификаторы для обнаружения плагина и согласования совместимости:

```text
application id: io.github.supermonster003.autojs6.plugin.three.shell.terminal
plugin id: three-shell-terminal
engine: terminal
variant: default
service action: org.autojs.plugin.TERMINAL
service category: terminal
info action: org.autojs.plugin.INFO
aidl interface: org.autojs.plugin.terminal.api.ITerminalPlugin
minimum host build: 5304 (6.8.0)
```

`ThreeShellTerminalPluginService` отвечает на `org.autojs.plugin.TERMINAL` (category `terminal`) и с этапа P2 реализует контракт хоста terminal-api `org.autojs.plugin.terminal.api.ITerminalPlugin`. `ThreeShellTerminalPluginInfoService` отвечает на `org.autojs.plugin.INFO` объектом PluginInfo. `WakeActivity` позволяет хосту активировать плагин; экран терминала открывается через `org.autojs.plugin.TERMINAL_OPEN`. `ThreeShellTerminalExplorerActionService` отвечает на `org.autojs.plugin.EXPLORER_ACTION` (протокол Explorer Action v23) действием "Открыть в терминале" для одной папки, которое выполняет `ThreeShellTerminalExplorerActivity`.

******

### Дорожная карта

******

Планы и прогресс плагина записаны в виде списка с отметками в ROADMAP.md, организованного по этапам с критериями приемки и уровнями доказательств. Неотмеченные пункты не были реализованы.

- [Открыть ROADMAP.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/ROADMAP.md)

******

### История выпусков

******

#### v1.2.2

_2026/12/04_

- `Исправление` Если оформление плагина отличалось от системного (например, светлая система и плагин, который следует тёмному AutoJs6), при холодном запуске сначала показывались тема и язык системы, а затем всё переключалось на оформление плагина. Теперь плагин запоминает последние язык, тему и цвет оформления AutoJs6, и первый экран холодного запуска сразу использует их; на Android 12 и новее плагин также сообщает системе своё оформление, поэтому начиная со второго запуска после установки и заставка сразу использует его (на Android 11 и более ранних версиях заставка по-прежнему следует системе)
- `Улучшение` Ссылки на autojs6.com заменены адресами на GitHub (срок регистрации домена истекает в марте 2027 года)

#### v1.2.1

_2026/11/20_

- `Исправление` Поле ввода редактора команд вытеснялось из виду, а кнопки обрезались при открытии клавиатуры на невысоких экранах; теперь окно редактора подстраивается под содержимое и остается между строкой состояния и клавиатурой
- `Исправление` Сеанс терминала, закрытый вскоре после создания на загруженном устройстве, иногда удерживал два файловых дескриптора до сборки мусора
- `Зависимость` Обновлен патч jackpal emulatorview 1.0.42-p8.1 -> 1.0.42-p8.2: если сеанс закрыт до запуска потока записи, поток сразу освобождает дескрипторы eventfd и epoll своей очереди сообщений; изменен только `TermSession`, остальные классы совпадают побайтно, `locks/vendored-aars.lock` обновлен

#### v1.2.0

_2026/11/20_

- `Функция` Редактор команд: многострочная или длинная вставка открывается с переносом строк; текст можно вставить в текущий терминал или выполнить в новом сеансе текущего каталога с показом полной команды, кода завершения и просмотром с копированием
- `Исправление` Потеря последнего байта UTF-8 у эмодзи и других дополнительных символов при вводе с клавиатуры, а также повреждение следующих символов, например китайских
- `Исправление` Блокировка интерфейса и эха при большой вставке; ввод отправляется по порядку в фоне, вставка обходит закрепленные Ctrl / Alt, а переполненная очередь явно отклоняет ввод без обрезки
- `Исправление` Обрезка символов вне ASCII в аргументах команд, именах каталогов и переменных окружения при запуске сеанса
- `Улучшение` Страница "История версий" теперь называется "История выпусков" и разворачивается и сворачивается по версиям: свёрнутая версия показывает дату и число записей в каждой категории, развёрнутая называет каждую категорию один раз; все версии можно развернуть или свернуть сразу, при открытии развёрнута новейшая, а подзаголовок показывает название плагина
- `Улучшение` Инструкция в Центре плагинов переписана и разделена на пять частей: начало работы, основные возможности, использование в скриптах, требования и частые вопросы
- `Улучшение` В меню в правом верхнем углу страницы настроек добавлен пункт "Открыть общие настройки", который открывает страницу общих настроек этого плагина в AutoJs6 (нужен AutoJs6 6.8.1 или новее; в более ранних версиях этот пункт меню не показывается)
- `Зависимость` Добавлены Jetpack Compose BOM версии 2026.09.00 и androidx.activity:activity-compose версии 1.12.2 (страница истории выпусков)

##### Полная история выпусков

* [CHANGELOG.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/app/src/main/assets/doc/CHANGELOG-ru.md)

******

### Сборка и проверка

******

Этот раздел предназначен разработчикам, желающим собрать плагин из исходного кода; обычные пользователи могут просто установить готовый APK со страницы Releases.

Собрать отладочный APK:

```powershell
.\gradlew.bat :app:assembleDebug
```

Запустить модульные тесты JVM и собрать APK инструментальных тестов:

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebugAndroidTest
```

Собрать выпускной APK:

```powershell
.\gradlew.bat :app:assembleRelease
```

Собрать выпускной артефакт и добавить версию и контрольную сумму CRC32 к имени файла:

```powershell
.\gradlew.bat :app:appendDigestToReleasedFiles
```

Проверить, что источники многоязычной документации и сгенерированные артефакты синхронизированы (также проверяется в CI):

```powershell
py .python\generate_markdown.py --check
```

Для сборки требуются JDK 21 или новее и Android SDK 37; версии Gradle и плагинов централизованно управляются через `version.properties` и `io.github.supermonster003.autojs6-platform-versions`.

******

### Локализация и генерация документации

******

```text
.readme/common.json
.readme/lang_*.json
.readme/template_readme.md
.readme/template_plugin_instruction.md
.changelog/lang_*.json
.changelog/template_changelog.md
.python/generate_markdown.py
app/src/main/assets/doc/CHANGELOG-*.md
app/src/main/res/raw-*/plugin_instruction.md
```

Языковые JSON-файлы в `.readme/` и `.changelog/` являются единственным источником README, инструкций центра плагинов и журнала изменений. Всегда редактируйте эти JSON-источники и перезапускайте `py .python/generate_markdown.py`; сгенерированные README, `plugin_instruction.md` и журнал изменений никогда не правятся вручную. Запустите `py .python/generate_markdown.py --check`, чтобы проверить все сгенерированные артефакты.

******

### Лицензия

******

Код проекта распространяется по лицензии [Mozilla Public License 2.0](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/LICENSE). Сторонние компоненты и их лицензии перечислены в [уведомлениях о сторонних компонентах](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/THIRD_PARTY_NOTICES.md).

******

### Ссылки

******

- Проект AutoJs6: https://github.com/SuperMonster003/AutoJs6
- Документация AutoJs6: https://supermonster003.github.io/AutoJs6-Documentation
- Документация модуля terminal: https://supermonster003.github.io/AutoJs6-Documentation/#/terminal
- Плагин Node.js Runtime: https://github.com/SuperMonster003/AutoJs6-Plugin-NodeJs-Runtime
- jackpal Android-Terminal-Emulator (эмуляция терминала и нативные библиотеки pty, Apache-2.0): https://github.com/jackpal/Android-Terminal-Emulator
- Уведомления о сторонних компонентах: https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/THIRD_PARTY_NOTICES.md
