# Project Zomboid: зима, бегуны, химия

Готовая сборка под кооп на 2–6 человек: русская карта, зомби-бегуны, наркотики из мода, старт в декабре и двойной опыт.

Всё проверено на живом сервере: `Build 42.22.2`, 20 модов, карта грузится, ошибок модов нет.

## Что нужно

- Project Zomboid **Build 42.22.2** (Steam, ветка `public`) у всех игроков. Другая версия — не подключится.
- Подписки на 20 модов из списка ниже (карта тянет ~2.6 ГБ).
- Для хостинга: 8 ГБ ОЗУ свободных, порт **16261 UDP** (проброс роутера, если играете не по Steam-инвайту).

## Моды

### Карта и техника

| Мод | Что даёт | Ссылка |
|---|---|---|
| Project Russia beta demo | Русская карта под B42: Дмитров, Сходня, Долгопрудный, Назарово, Черноязёмск. Это демо полной карты, не весь Project Russia | [3734334068](https://steamcommunity.com/sharedfiles/filedetails/?id=3734334068) |
| P.A.R.C 42 | Русские машины под B42. Зависимость карты | [3662567901](https://steamcommunity.com/sharedfiles/filedetails/?id=3662567901) |
| Post Soviet Armory B42 | 140+ стволов постсоветского мира до 1993 года, разбитых по редкости | [3722136144](https://steamcommunity.com/sharedfiles/filedetails/?id=3722136144) |

### Наркотики

| Мод | Что даёт | Ссылка |
|---|---|---|
| Knox Cannabis & Contraband | 10 сортов, гров и переработка, кокаин, крэк, мет, MDMA, LSD, аддерал. Толерантность, ломка, кома и передозы. Лут по умолчанию редкий, настраивается в сандбоксе | [3747951740](https://steamcommunity.com/sharedfiles/filedetails/?id=3747951740) |

### Мир и выживание

| Мод | Что даёт | Ссылка |
|---|---|---|
| Bandits NPC | Вооружённые НПС-бандиты, чтобы карта не была пустой между городами | [3268487204](https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204) |
| Dynamic Traits and Expanded Moodles | Черты меняются от образа жизни: тренировки, вес, привычки, зависимости | [2459400130](https://steamcommunity.com/sharedfiles/filedetails/?id=2459400130) |
| Moodle Framework | Библиотека moodle'ов для Dynamic Traits | [3396446795](https://steamcommunity.com/sharedfiles/filedetails/?id=3396446795) |
| Common Sense | Монтировкой вскрывать двери, окна и машины, открывать банки ножом, фонарь на поясе | [3750253491](https://steamcommunity.com/sharedfiles/filedetails/?id=3750253491) |
| Push Vehicle | Толкать заглохшие и брошенные машины с места, сила от Strength, тратится стамина | [3780639614](https://steamcommunity.com/sharedfiles/filedetails/?id=3780639614) |
| Rain Cleans Blood | Дождь и снег постепенно смывают кровь со стен, пола и машин | [2956146279](https://steamcommunity.com/sharedfiles/filedetails/?id=2956146279) |

### Музыка

| Мод | Что даёт | Ссылка |
|---|---|---|
| True Music B42 | Бумбокс, карманный плеер, винил, кассетник в каждой машине. Музыка приманивает зомби | [3397198968](https://steamcommunity.com/sharedfiles/filedetails/?id=3397198968) |
| Tsar's Common Library B42 | Библиотека, нужна True Music | [3402491515](https://steamcommunity.com/sharedfiles/filedetails/?id=3402491515) |
| True Music B42 MP Fixes | Починка кассет и настроек устройства в мультиплеере. Нужна всем игрокам | [3770558003](https://steamcommunity.com/sharedfiles/filedetails/?id=3770558003) |

### Прогресс и интерфейс

| Мод | Что даёт | Ссылка |
|---|---|---|
| Skill Recovery Journal | Журнал навыков: после смерти новый персонаж читает его и возвращает прогресс | [2503622437](https://steamcommunity.com/sharedfiles/filedetails/?id=2503622437) |
| Mod Update and Alert System | Требуется журналом навыков | [3077900375](https://steamcommunity.com/sharedfiles/filedetails/?id=3077900375) |
| errorMagnifier | Читаемые ошибки модов вместо красных простыней | [2896041179](https://steamcommunity.com/sharedfiles/filedetails/?id=2896041179) |
| Players On Map Redux | Маркеры игроков на карте и мини-карте, дистанция и фильтры | [3792135936](https://steamcommunity.com/sharedfiles/filedetails/?id=3792135936) |
| Has Been Read | Отметки прочитанных книг и журналов | [2544353492](https://steamcommunity.com/sharedfiles/filedetails/?id=2544353492) |
| Mod Load Order Sorter | Сортировка порядка загрузки и предупреждения об ошибках порядка | [3423660713](https://steamcommunity.com/sharedfiles/filedetails/?id=3423660713) |
| Russian Translate B42 | Русский интерфейс и перевод модов | [3388178510](https://steamcommunity.com/sharedfiles/filedetails/?id=3388178510) |

## Установка

1. Подписаться на все 20 модов, дождаться загрузки.
2. Скопировать файлы из `Server/` в папку серверных настроек:
   - macOS: `~/Zomboid/Server/`
   - Windows: `%USERPROFILE%\Zomboid\Server\`
   - Linux: `~/Zomboid/Server/`
3. Запустить игру → **Мультиплеер → Хост** → выбрать **zima** → Start.
4. При первом запуске сервер попросит пароль администратора — задать свой.
5. Друзей звать через Steam (Friends → пригласить) или по IP с портом `16261`.

Проверить, что всё встало: в мире декабрь и снег, при встрече зомби переходит с шага на бег, шкала навыков качается вдвое быстрее обычного, в крафте доступен Skill Recovery Journal.

## Настройки мира

| Параметр | Значение | Где |
|---|---|---|
| Месяц старта | декабрь | `StartMonth` |
| Скорость зомби | случайная | `ZombieLore.Speed = 4` |
| Доля бегунов | 15% | `ZombieLore.SprinterPercentage = 15` |
| Множитель опыта | ×2 | `MultiplierConfig.Global = 2.0`, `GlobalToggle = true` |
| Плотность зомби | 0.65 | `ZombieConfig.PopulationMultiplier` |
| PvP | выключен | `zima.ini` |
| Игроков | 6 | `zima.ini` |

Всё меняется в `Server/zima_SandboxVars.lua` и `Server/zima.ini`. Правки применять на **остановленном** сервере, иначе игра перезапишет файл при выключении.

Хочется ада — поставь `Speed = 1` (все зомби бегуны) или подними `SprinterPercentage` до 50. Хочется тише — `SprinterPercentage = 0`.

## Чего не ставить

- Brita's Weapon/Armor, Hydrocraft, Paw Low Loot, Cryogenic Winter, вторые карты и любые тайл-моды — конфликтуют с картой PR.
- Другие моды на наркотики (Ted's Drugs, N&C's Narcotics, DrugTime) — дадут дубли предметов и битые рецепты.
- Моды на машины (KI5 и подобные) — возможны глюки колёс с P.A.R.C.
- RV Interior Addon (`3349717941`) — требует полную B41-карту, с демо не запустится.
- KillCount (`2553809727`) — краши в мультиплеере и конфликт с Bandits NPC.
- Evolving Traits World (`2914075159`) — тянет KillCount и пока не совместим с мультиплеером.
- Expanded Helicopter Events и Extra Map Symbols — на B42 либо не работают, либо требуют костылей на сервере.

## Известные грабли

- **Версия игры.** Смотреть в `~/Zomboid/console.txt` (строка `version=`), а не в `version.txt` — второй может остаться от старого запуска и врать.
- **Обновления карты ломают сейв.** Перед обновлением модов делать бэкап `Zomboid/Saves` и `Zomboid/Server`. Новые локации появляются только на новом мире.
- **Все на одной версии.** Клиент другой ветки к серверу не подключится; с 42.21 игра сама предупреждает о несовпадении.
- **Бегуны — прототип.** Студия включила их в мультиплеере с 42.17 и просит сообщать о проблемах. Если начнётся рассинхрон, снижай процент.
- **Выделенный сервер на macOS** запускается только с `-Dzomboid.steam=0`, иначе падает в библиотеке Steam; в этом режиме моды берутся из `~/Zomboid/mods`, а не из воркшопа.
- **Порт.** По умолчанию 16261 UDP. Без проброса работают только Steam-инвайты.
- **Один процесс на мир.** Нельзя запускать второй сервер или клиент-хост на том же профиле, пока первый работает: `map_meta.bin` пишется двумя процессами и мир ломается. Симптом — сотни строк `invalid building metaID ... while reading map_meta.bin` при загрузке, часть зданий и лута пропадает. Лечится только новым миром.
- **Останавливать через `quit`** в консоли сервера, а не убийством процесса. Признак чистой остановки в логе — `Shutdown handling finished`.
- **Незагруженные подписки.** Если моды не подписаны, кооп-экран при старте пишет `__div not defined ... in onCoopServerMessage` и `Stream closed`: это ванильный прогресс-бар загрузки воркшоп-айтемов, который делит на неизвестное количество. Подписка на все 20 модов убирает эти ошибки.
