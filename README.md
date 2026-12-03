# Winter 26 — модпак нашего сервера

Minecraft **1.20.1**, загрузчик **Forge 47.4.10**. Моды управляются через [packwiz](https://packwiz.infra.link/): в репозитории лежат не сами jar-файлы, а маленькие `.pw.toml` со ссылками на Modrinth/CurseForge. Лаунчер друзей при каждом запуске сверяется с репозиторием и докачивает изменения.

Основа — пак [Christmas Holidays (New Christmas Modpack)](https://www.curseforge.com/minecraft/modpacks/new-christmas-modpack) версии 24.3.0 от автора Lupin. Из него взяты список модов и настройки (папки `config/`, `kubejs/`, `journeymap/`, включая квесты FTB Quests). Рекламные сообщения хостинга BisectHosting в чате отключены.

Ссылка на пак (её вставляют в лаунчер и на сервер):

```
https://raw.githubusercontent.com/Alexan2024/minecraft-modpack-winter26/main/pack.toml
```

> Репозиторий должен быть **публичным**, иначе лаунчер не сможет скачать `pack.toml`.

---

## Для друзей: настройка Prism Launcher (один раз)

1. Установите [Prism Launcher](https://prismlauncher.org/download/) и войдите в свой аккаунт Microsoft.
2. **Добавить экземпляр** → Minecraft **1.20.1**, загрузчик **Forge 47.4.10** → OK.
3. Скачайте [packwiz-installer-bootstrap.jar](https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest/download/packwiz-installer-bootstrap.jar).
4. ПКМ по экземпляру → **Папка** (Folder). Откройте папку `minecraft` (или `.minecraft`) и положите туда `packwiz-installer-bootstrap.jar`.
5. ПКМ по экземпляру → **Изменить** → **Настройки** → **Пользовательские команды** (Custom commands) → включите галочку и в поле **Команда перед запуском** (Pre-launch command) вставьте:

   ```
   "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/Alexan2024/minecraft-modpack-winter26/main/pack.toml
   ```

6. Там же, во вкладке **Java**, выставьте память: минимум **6–8 ГБ** (пак тяжёлый, 330+ модов).
7. Запускайте. Первый запуск качает все моды (несколько минут). Потом каждый запуск проверяет обновления за пару секунд.

Если всплывёт окно «нужно скачать вручную» — это мод с CurseForge, автор которого запретил скачивание сторонними программами. Откройте ссылку из окна, скачайте файл в папку «Загрузки» и нажмите продолжить, либо напишите Алексу: он заменит мод.

Шейдеры по умолчанию выключены, чтобы игра шла на средних компьютерах. Если компьютер мощный, нажмите **K**, чтобы их включить (Complementary). Дальность прорисовки по умолчанию 10 чанков.

**Квесты вместе.** Прогресс квестов (FTB Quests) общий для команды. Один игрок создаёт команду: `/ftbteams party create Деревня`, потом приглашает остальных: `/ftbteams party invite <ник>`. Приглашённый принимает приглашение: `/ftbteams party join Деревня`. После этого все квесты и награды у команды общие.

---

## Для Алекса: как добавить мод

Один раз поставьте packwiz: скачайте бинарник из [Actions](https://github.com/packwiz/packwiz/actions) (последний успешный билд → Artifacts) или `go install github.com/packwiz/packwiz@latest`.

Добавление мода (сначала ищите на Modrinth):

```bash
cd minecraft-modpack-winter26
packwiz modrinth add <ссылка-или-название>      # например: packwiz mr add sodium-extra
# если мода нет на Modrinth:
packwiz curseforge add <ссылка-или-название>
```

packwiz сам подтянет зависимости и спросит про них. Дальше:

1. Проверьте поле `side` в созданном `mods/<мод>.pw.toml`:
   - `both` — нужен и игрокам, и серверу (новые блоки, предметы, мобы, механики);
   - `client` — только у игроков (шейдеры, миникарты, интерфейс, звук, FPS-оптимизации). На сервер такие моды не ставятся, иначе он может упасть;
   - `server` — только на сервере (редко).
2. Поднимите `version` в `pack.toml` (например 1.0.0 → 1.1.0).
3. `packwiz refresh`
4. `git add -A && git commit -m "Добавлен <мод>" && git push`

Друзьям ничего делать не нужно — при следующем запуске лаунчер сам скачает мод.

Полезное:

```bash
packwiz update --all        # обновить все моды
packwiz update <мод>        # обновить один
packwiz remove <мод>        # удалить
packwiz list                # список модов
```

Настройки модов (файлы в `config/`) правятся прямо в репозитории; после правки — `packwiz refresh` и push.

Сервер и клиенты должны быть на **одной и той же** версии пака: после изменений перезапустите сервер (см. ниже).

---

## Сервер (Pterodactyl, например Superhub)

1. Создайте сервер с ядром **Forge 1.20.1** версии **47.4.10** (в панели обычно «Forge» → выбрать версию). Памяти — от **8 ГБ**.
2. Через файловый менеджер панели загрузите `packwiz-installer-bootstrap.jar` в корень сервера.
3. Чтобы моды обновлялись при каждом перезапуске, в **Startup** поменяйте команду запуска на (если хостинг разрешает её редактировать):

   ```
   java -jar packwiz-installer-bootstrap.jar -g -s server https://raw.githubusercontent.com/Alexan2024/minecraft-modpack-winter26/main/pack.toml && <исходная команда запуска>
   ```

   Флаг `-s server` ставит только серверные моды (без шейдеров и клиентских модов), `-g` — без окон.
4. Если команду запуска менять нельзя — один раз скачайте моды у себя на компьютере тем же `java -jar packwiz-installer-bootstrap.jar -g -s server <ссылка>` в пустую папку и загрузите получившиеся `mods/`, `config/`, `kubejs/` на сервер через SFTP. После каждого изменения пака повторите.
5. **Голосовой чат (Simple Voice Chat)** работает по отдельному UDP-порту, по умолчанию `24454`. В Pterodactyl добавьте ещё один порт во вкладке **Network** (на Superhub это делается в панели или через поддержку) и пропишите его номер в `config/voicechat/voicechat-server.properties` в строке `port=`. Без этого игра работает, но голоса не будет.
6. В `server.properties` поставьте спокойную сложность: `difficulty=easy`. При смерти вещи не пропадают, а остаются в могиле (мод Corail Tombstone), поэтому `keepInventory` не нужен.
7. Памяти серверу хватит **8 ГБ** на 2–4 игроков. Если тарифы идут шагами, 10 ГБ дадут запас.
8. Включите `allow-flight=true` в `server.properties` (с модами ложные кики за полёт — частая история).

---

## Состав пака

- `mods/` — моды. 258 файлов ссылаются на Modrinth, 74 — на CurseForge (на Modrinth их нет).
- `resourcepacks/`, `shaderpacks/` — текстуры и шейдеры (только клиент).
- `config/`, `kubejs/`, `journeymap/` — настройки, рецепты, квесты из базового пака.

## Лицензия и авторство

Моды не хранятся в репозитории: packwiz скачивает их напрямую с Modrinth и CurseForge, так что авторы получают свои загрузки. Папки `config/`, `kubejs/`, `journeymap/` взяты из пака Christmas Holidays (автор Lupin, CurseForge). У пака не указана открытая лицензия, то есть по умолчанию «все права защищены»; используем для частного сервера друзей и уберём по просьбе автора.
