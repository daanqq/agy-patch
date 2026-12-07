# agy-patch

Минимальный патчер Antigravity CLI (`agy`) для работы из региона, где Google отказывает в доступе, и инструкция по настройке вместе с T3 Code.

Патч только снимает блокировку на стороне клиента. Запросы к моделям при этом всё равно должны уходить в Google с IP разрешённой страны, поэтому в связке нужен свой HTTP-прокси за рубежом. Здесь это SSH-туннель до VPS `notbadde` в Германии.

## Что делает патч

`agy-patch` работает на Linux, macOS и Windows. В бинарнике `agy` (`agy.exe`) он делает две замены строк одинаковой длины без изменения раскладки секций ELF / Mach-O / PE:

1. `ineligible` → `inexigible`. Для аккаунта из неподдерживаемого региона ответ Google на `loadCodeAssist` содержит поле `ineligibleTiers`. Пропатченный клиент ищет поле `inexigibleTiers`, не находит его и не блокирует вход.
2. `https_proxy` → `AG_LS_PROXY` (1 место). Клиент берёт прокси из `AG_LS_PROXY` вместо `https_proxy`, поэтому инструменты, которые запускает агент (`git`, `curl` и т.д.), не наследуют прокси. Заглавная `HTTPS_PROXY` в бинарнике осталась и, если задана, имеет приоритет.

Платформенная постобработка:

- **macOS**: снимает `com.apple.quarantine` (если есть) и ставит ad-hoc подпись (`codesign --force --sign -`), чтобы AMFI пропустил изменённый Mach-O.
- **Windows / PE-бинарники**: снимает старую Authenticode-подпись (обнуляет Certificate Table в PE-заголовке, зануляет сертификат на месте без изменения размера файла для совместимости с проверкой `executable.bytes` в `.install-complete.json` T3 Code и обнуляет `CheckSum`), а на Windows также удаляет NTFS-поток `:Zone.Identifier` (Mark of the Web).

Скрипт:

- проверяет количество вхождений строк и ничего не пишет, если оно неожиданное (например, в новой версии `agy` строки изменились);
- повторный запуск на пропатченном файле ничего не меняет;
- перед записью сохраняет оригинальный файл (включая исходную подпись) в `~/.cache/agy-patch-backups/` на Linux/macOS или `%LOCALAPPDATA%\agy-patch-backups\` на Windows (отключается флагом `--no-backup`);
- пишет атомарно: временный файл, `fsync`, `rename`.

Проверено на `agy` 1.5.12–1.5.24.

## Требования

- `python3` 3.8+ (Linux, macOS или Windows). На Linux для автоперепатча и туннеля в примерах ниже используется systemd (пользовательские сервисы).
- `agy`, установленный официальным скриптом (`~/.local/bin/agy` на Linux/macOS, `/opt/homebrew/bin/agy` на macOS, `%LOCALAPPDATA%\agy\bin\agy.exe` на Windows) или доступный в `PATH`.
- HTTP-прокси в разрешённой стране. SOCKS не подходит: прокси читается через `AG_LS_PROXY`/`HTTPS_PROXY` и должен поддерживать `CONNECT`.

## Установка

1. Скрипт:

   ```bash
   install -m 0755 agy-patch ~/.local/bin/agy-patch
   ```

2. Туннель до прокси на VPS. В `systemd/notbadde-http-proxy.service` замените SSH-алиас `notbadde` и порт HTTP-прокси на VPS (`62790`) на свои. SSH-ключ должен работать без ssh-agent (`BatchMode=yes`).

   ```bash
   cp systemd/notbadde-http-proxy.service ~/.config/systemd/user/
   systemctl --user daemon-reload
   systemctl --user enable --now notbadde-http-proxy.service
   curl -x http://127.0.0.1:18080 https://ipinfo.io/country   # должна быть разрешённая страна
   ```

3. Патч:

   ```bash
   agy-patch            # пропатчить ~/.local/bin/agy
   agy-patch --check    # 0 = пропатчен, 2 = не пропатчен, 1 = неизвестное состояние
   ```

4. Автоматический перепатч после самообновления `agy`:

   ```bash
   cp systemd/agy-patch.path systemd/agy-patch.service ~/.config/systemd/user/
   systemctl --user daemon-reload
   systemctl --user enable --now agy-patch.path
   ```

   `agy-patch.path` следит за `~/.local/bin/agy`. Когда апдейтер заменяет файл, systemd запускает `agy-patch.service`, и через несколько секунд бинарник снова пропатчен. Сервис запускает патчер с `--no-backup`, чтобы каждое обновление не оставляло копию на 270 МБ.

5. Прокси для `agy` в терминале. Добавьте в `~/.zshrc` (или `~/.bashrc`):

   ```bash
   export AG_LS_PROXY=http://127.0.0.1:18080
   ```

6. Вход и проверка:

   ```bash
   agy                                   # первый запуск предложит войти в Google
   agy -p "Reply with exactly: pong"     # должно ответить pong
   ```

## Установка (Windows)

1. Закройте все запущенные процессы `agy.exe` (Windows не позволяет перезаписать занятый `.exe`).

2. Пропатчите бинарник (по умолчанию скрипт ищет `%LOCALAPPDATA%\agy\bin\agy.exe`, затем `agy.exe` в `PATH`; путь можно передать и явно):

   ```powershell
   py agy-patch --check
   py agy-patch
   ```

   Если `py` не установлен, используйте `python agy-patch`.

3. Задайте переменную окружения для прокси (в текущей сессии PowerShell или постоянно через переменные среды пользователя):

   ```powershell
   $env:AG_LS_PROXY = "http://127.0.0.1:18080"
   # или постоянно для пользователя:
   [Environment]::SetEnvironmentVariable("AG_LS_PROXY", "http://127.0.0.1:18080", "User")
   ```

4. Проверьте работу:

   ```powershell
   agy -p "Reply with exactly: pong"
   ```

Ограничение на Windows: если включён **Smart App Control** (в режиме Enforcement) или политики **WDAC / AppLocker**, разрешающие только валидно подписанные исполняемые файлы, пропатченный `agy.exe` потребует переподписи локальным доверенным сертификатом. После автообновления `agy.exe` патч нужно запустить повторно.

Для отката верните оригинал из `%LOCALAPPDATA%\agy-patch-backups\agy.exe-<sha>.orig` в `%LOCALAPPDATA%\agy\bin\agy.exe` (или переустановите `agy`).

## Вход в аккаунт без доступа к экрану машины

Если вы работаете с машиной удалённо, браузер для входа откроется на её экране, где вы его не увидите. Запустите вход без дисплея, тогда `agy` напечатает ссылку:

```bash
env -u DISPLAY -u WAYLAND_DISPLAY agy acp --login
```

Откройте ссылку на любом устройстве, войдите и вставьте в терминал код со страницы `antigravity.google/oauth-callback` (или её полный URL). Токен сохранится в системный keyring и будет общим для `agy` в терминале и для T3 Code.

Чтобы выйти из аккаунта, удалите из keyring запись `service=gemini`, `username=antigravity` (например, через Seahorse или `secret-tool clear service gemini username antigravity`).

## Настройка T3 Code

1. В настройках провайдера Antigravity:
   - Binary path: `~/.local/bin/agy` (полный путь). T3 будет запускать пропатченный `agy` вместо своей встроенной копии.
   - Переменные окружения:
     - `AG_LS_PROXY=http://127.0.0.1:18080`;
     - `NODE_NO_WARNINGS=1`. Нужна, если серверу T3 задан `NODE_USE_ENV_PROXY=1` (см. ниже). Без неё Node печатает в stderr предупреждение `EnvHttpProxyAgent is experimental`, и T3 не может открыть сессию Antigravity с ошибкой `Antigravity browser suppression could not be verified`.

2. Чтобы через прокси ходил и сам сервер T3 (например, для запросов лимитов), добавьте drop-in из `t3/proxy.conf`. В `NO_PROXY` перечислите внутренние домены, которые не должны уходить за рубеж.

   ```bash
   mkdir -p ~/.config/systemd/user/t3code.service.d
   cp t3/proxy.conf ~/.config/systemd/user/t3code.service.d/proxy.conf
   systemctl --user daemon-reload
   systemd-run --user --collect systemctl --user restart t3code.service
   ```

   Через этот прокси пойдёт весь исходящий трафик сервера T3 и запускаемых им агентов, кроме доменов из `NO_PROXY`. Перезапуск T3 прерывает текущие сессии. `systemd-run` нужен, чтобы команда не оборвалась вместе с терминалом T3.

3. Лимиты Antigravity в T3. На момент написания T3 читает токен для лимитов из `<профиль T3>/antigravity-acp/acp_token.json` (поля `client_id`, `client_secret`, `refresh_token`), а `agy` 1.5.x такой файл не создаёт, поэтому лимиты показываются как «Unavailable». Это ошибка T3, а не патча. Обойти можно, только собрав файл вручную; после смены аккаунта его нужно пересоздать.

## Откат

```bash
systemctl --user disable --now agy-patch.path
agy-patch --check                       # убедиться, что файл пропатчен
cp ~/.cache/agy-patch-backups/agy-<sha>.orig ~/.local/bin/agy   # оригинал, если сохранялся
# или просто дождаться/запустить обновление: agy update
```

Дальше уберите `AG_LS_PROXY` из shell-профиля и из настроек провайдера T3, очистите Binary path и при необходимости удалите `t3code.service.d/proxy.conf` и `notbadde-http-proxy.service`.

## Отладка

- `journalctl --user -u agy-patch.service` показывает каждый автоматический перепатч. Ошибка `unexpected pattern counts` означает, что в новой версии `agy` изменились строки и патч надо обновить.
- `journalctl --user -u notbadde-http-proxy.service` показывает состояние туннеля.
- `agy` пишет логи в `~/.gemini/antigravity-cli/log/`, T3 в `<профиль T3>/antigravity-acp/log/`. Строка `Account ineligible` значит, что патч не применён; ошибка 400 `User location is not supported` значит, что запросы идут не через прокси.

## Риски

- Патч клиента нарушает условия использования Google. Возможна блокировка аккаунта, и использовать его стоит на свой страх и риск.
- Самообновление `agy` заменяет бинарник. Если `agy-patch.path` выключен или патч перестал подходить к новой версии, Antigravity снова начнёт отказывать по региону.
- Прокси видит, к каким хостам вы обращаетесь (содержимое защищено TLS). Используйте только свой сервер.
