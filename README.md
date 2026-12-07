# Project Zomboid: зима, бегуны, химия

Две сборки под кооп на 2–6 человек. Ядро одинаковое: зима, зомби-бегуны, наркотики из мода, двойной опыт, сон отключён, заражение не убивает. Разница — в карте и трёх модах под неё.

Всё проверено на живом сервере: `Build 42.22.2`, обе сборки стартуют, ошибок модов нет.

## Что нужно

- Project Zomboid **Build 42.22.2** (Steam, ветка `public`) у всех игроков. Другая версия — не подключится.
- Подписки на моды выбранной сборки: 16 для `zima-russia` (карта тянет ~2.6 ГБ) или 13 для `zima-usa`.
- Для хостинга: 8 ГБ ОЗУ свободных, порт **16261 UDP** (проброс роутера, если играете не по Steam-инвайту).

## Две сборки

| | `zima-russia` | `zima-usa` |
|---|---|---|
| Карта | Project Russia beta demo: Дмитров, Сходня, Долгопрудный, Назарово, Черноязёмск | ванильный Кентукки: Muldraugh, West Point, Rosewood, Riverside |
| Модов | 16 | 13 (без карты PR, P.A.R.C и Post Soviet Armory) |
| Спавн | только русские города | ванильные города |
| Файлы | `Server/zima-russia.*` | `Server/zima-usa.*` |

## Моды

### Только для `zima-russia`

| Мод | Что даёт | Ссылка |
|---|---|---|
| Project Russia beta demo | Русская карта под B42. Это демо полной карты, не весь Project Russia | [3734334068](https://steamcommunity.com/sharedfiles/filedetails/?id=3734334068) |
| P.A.R.C 42 | Русские машины под B42. Зависимость карты | [3662567901](https://steamcommunity.com/sharedfiles/filedetails/?id=3662567901) |
| Post Soviet Armory B42 | 140+ стволов постсоветского мира до 1993 года, разбитых по редкости | [3722136144](https://steamcommunity.com/sharedfiles/filedetails/?id=3722136144) |

### Обе сборки

| Мод | Что даёт | Ссылка |
|---|---|---|
| Knox Cannabis & Contraband | 10 сортов, гров и переработка, кокаин, крэк, мет, MDMA, LSD, аддерал. Толерантность, ломка, кома и передозы | [3747951740](https://steamcommunity.com/sharedfiles/filedetails/?id=3747951740) |
| Bandits NPC | Вооружённые НПС-бандиты, чтобы карта не была пустой между городами | [3268487204](https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204) |
| Dynamic Traits and Expanded Moodles | Черты меняются от образа жизни: тренировки, вес, привычки, зависимости | [2459400130](https://steamcommunity.com/sharedfiles/filedetails/?id=2459400130) |
| Moodle Framework | Библиотека moodle'ов для Dynamic Traits | [3396446795](https://steamcommunity.com/sharedfiles/filedetails/?id=3396446795) |
| Common Sense | Монтировкой вскрывать двери, окна и машины, открывать банки ножом, фонарь на поясе | [3750253491](https://steamcommunity.com/sharedfiles/filedetails/?id=3750253491) |
| Push Vehicle | Толкать заглохшие и брошенные машины с места, сила от Strength, тратится стамина | [3780639614](https://steamcommunity.com/sharedfiles/filedetails/?id=3780639614) |
| Rain Cleans Blood | Дождь и снег постепенно смывают кровь со стен, пола и машин | [2956146279](https://steamcommunity.com/sharedfiles/filedetails/?id=2956146279) |
| Skill Recovery Journal | Журнал навыков: после смерти новый персонаж читает его и возвращает прогресс | [2503622437](https://steamcommunity.com/sharedfiles/filedetails/?id=2503622437) |
| Mod Update and Alert System | Требуется журналом навыков | [3077900375](https://steamcommunity.com/sharedfiles/filedetails/?id=3077900375) |
| errorMagnifier | Читаемые ошибки модов вместо красных простыней | [2896041179](https://steamcommunity.com/sharedfiles/filedetails/?id=2896041179) |
| Players On Map Redux | Маркеры игроков на карте и мини-карте, дистанция и фильтры | [3792135936](https://steamcommunity.com/sharedfiles/filedetails/?id=3792135936) |
| Mod Load Order Sorter | Сортировка порядка загрузки и предупреждения об ошибках порядка | [3423660713](https://steamcommunity.com/sharedfiles/filedetails/?id=3423660713) |
| Russian Translate B42 | Русский интерфейс и перевод модов | [3388178510](https://steamcommunity.com/sharedfiles/filedetails/?id=3388178510) |

## Установка

1. Подписаться на моды нужной сборки, дождаться загрузки.
2. Скопировать четыре файла этой сборки из `Server/` в папку серверных настроек:
   - macOS: `~/Zomboid/Server/`
   - Windows: `%USERPROFILE%\Zomboid\Server\`
   - Linux: `~/Zomboid/Server/`
3. Запустить игру → **Мультиплеер → Хост** → выбрать `zima-russia` или `zima-usa` → Start.
4. При первом запуске сервер попросит пароль администратора — задать свой.
5. Друзей звать через Steam (Friends → пригласить) или по IP с портом `16261`.

Файлы на сборку: `<имя>.ini`, `<имя>_SandboxVars.lua`, `<имя>_spawnregions.lua`, `<имя>_spawnpoints.lua`.

Проверить, что всё встало: в мире зима, при встрече зомби переходит с шага на бег, шкала навыков качается вдвое быстрее обычного, в крафте доступен Skill Recovery Journal, укус не убивает.

## Настройки мира

| Параметр | Значение | Ключ |
|---|---|---|
| Месяц старта | декабрь | `StartMonth = 12` |
| Погода | обычная смена | `ClimateCycle = 1` |
| Снег на земле | включён | `EnableSnowOnGround = true` |
| Температура | очень холодная | `Temperature = 1` |
| Осадки | дождливо | `Rain = 4` |
| Скорость зомби | случайная | `ZombieLore.Speed = 4` |
| Доля бегунов | 6% | `ZombieLore.SprinterPercentage = 6` |
| Смерть от заражения | никогда | `ZombieLore.Mortality = 7` |
| Плотность зомби | 0.7 | `ZombieConfig.PopulationMultiplier` |
| Множитель опыта | ×2 | `MultiplierConfig.Global = 2.0`, `GlobalToggle = true` |
| Машин на карте | нормально (4 из 5) | `CarSpawnRate = 4` |
| Машин «недавних выживших» | 2 | `RecentlySurvivorVehicles = 2` |
| Сон | отключён | `SleepAllowed=false`, `SleepNeeded=false` в `.ini` |
| PvP | выключен | `PVP=false` в `.ini` |
| Игроков | 6 | `MaxPlayers=6` в `.ini` |

Всё меняется в `Server/<имя>_SandboxVars.lua` и `Server/<имя>.ini`. Правки применять на **остановленном** сервере, иначе игра перезапишет файл при выключении.

Хочется ада — поставь `Speed = 1` (все зомби бегуны) или подними `SprinterPercentage` до 50. Хочется тише — `SprinterPercentage = 0`. Смерть от укуса возвращается значением `Mortality = 5` (2–3 дня), мгновенная — `Mortality = 1`.

## Чего не ставить

- Brita's Weapon/Armor, Hydrocraft, Paw Low Loot, Cryogenic Winter, вторые карты и любые тайл-моды — конфликтуют с картой PR в `zima-russia`.
- Другие моды на наркотики (Ted's Drugs, N&C's Narcotics, DrugTime) — дадут дубли предметов и битые рецепты.
- Моды на машины (KI5 и подобные) — возможны глюки колёс с P.A.R.C.
- RV Interior Addon (`3349717941`) — требует полную B41-карту, с демо не запустится.
- KillCount (`2553809727`) — краши в мультиплеере и конфликт с Bandits NPC.
- Evolving Traits World (`2914075159`) — тянет KillCount и пока не совместим с мультиплеером.
- Expanded Helicopter Events и Extra Map Symbols — на B42 либо не работают, либо требуют костылей на сервере.

## Известные грабли

- **Версия игры.** Смотреть в `~/Zomboid/console.txt` (строка `version=`), а не в `version.txt` — второй может остаться от старого запуска и врать.
- **Обновления карты ломают сейв.** Перед обновлением модов делать бэкап `Zomboid/Saves` и `Zomboid/Server`. Новые локации появляются только на новом мире.
- **Смена настроек на сгенерированной карте.** `CarSpawnRate` и лут влияют только на непосещённые чанки: в старых районах машин задним числом не прибавится.
- **Все на одной версии.** Клиент другой ветки к серверу не подключится; с 42.21 игра сама предупреждает о несовпадении.
- **Бегуны — прототип.** Студия включила их в мультиплеере с 42.17 и просит сообщать о проблемах. Если начнётся рассинхрон, снижай процент.
- **Снег — это погода, а не карта.** Стоит обычная смена погоды (`ClimateCycle = 1`) при очень холодной температуре и дождливом климате — зимой снег идёт часто, но не постоянно. Чтобы снег пошёл сразу при старте сессии, хост вводит `/startrain` в консоли сервера: при минусовой температуре это снегопад. Постоянный снег — `ClimateCycle = 5`, метель — `6`.
- **Один процесс на мир.** Нельзя запускать второй сервер или клиент-хост на том же профиле, пока первый работает: `map_meta.bin` пишется двумя процессами и мир ломается. Симптом — сотни строк `invalid building metaID ... while reading map_meta.bin`, часть зданий и лута пропадает. Лечится только новым миром.
- **Останавливать через `quit`** в консоли сервера, а не убийством процесса. Признак чистой остановки в логе — `Shutdown handling finished`.
- **Незагруженные подписки.** Если моды не подписаны, кооп-экран при старте пишет `__div not defined ... in onCoopServerMessage` и `Stream closed`: это ванильный прогресс-бар загрузки воркшоп-айтемов. Подписка убирает эти ошибки.
- **Выделенный сервер на macOS** запускается только с `-Dzomboid.steam=0`, иначе падает в библиотеке Steam; в этом режиме моды берутся из `~/Zomboid/mods`, а не из воркшопа.
- **Порт.** По умолчанию 16261 UDP. Без проброса работают только Steam-инвайты.
