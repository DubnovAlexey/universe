# Universe — опись проектов и карта витрины

> Что делает: перечисляет все проекты Алексея на Маке и на GitHub (DubnovAlexey), их состояние, библии и сайты;
> сверяет витрину Universe с UNIVERSE_BIBLE.md и прежними планами; предлагает следующие шаги цифрами.
> Составил чат «Universe», 12.12.2026 22:04 (время из `date`). Только чтение: в репозиториях ничего не менялось.

## 0. Коротко

- На GitHub **61 хранилище** (4 закрытых, 2 форка). На Маке **32 git-папки**: в Full_Stack 27 (23 портфолио + Universe + 3 папки Горн-7), в Tel-Ran 4, плюс ~/WorldForge.
- Все локальные копии портфолио **совпадают с GitHub** (0 впереди / 0 позади). Не закоммичено: Props, todo-ts,
  star-wars-ts-routing (только обновление eslint в package.json), WorldForge (12 файлов — там сейчас работает чат «Кузница»),
  Orion_device-typescript-migration (17 файлов, расходится с origin: 8 позади / 7 впереди).
- Сайты: 28 сайтов на GitHub Pages отвечают 200; 2 сломаны (404): **shmitter-react-redux**, **star-wars-react**.
  Горн-7 живёт на Cloudflare: gorn-7.pages.dev (200), оценка — gorn7-ocenka.…workers.dev (200, закрытый).
- Библии есть только у трёх: **Cosmo Game Hub** (5 языков), **UNIVERSE** (только русская), **Кабинет министров** (новая, 12.12).
  У Горн-7, Кузницы, Форекса и остальных 19 проектов портфолио библий нет.
- Витрина Universe показывает **22 планеты** — все из учебного портфолио. **Ни одного из пяти больших проектов на витрине нет.**

## 1. Пять больших проектов (разделы меню)

| Проект | Где на Маке | GitHub | Ветка · последний коммит | Не закоммичено | Библия | Сайт |
|---|---|---|---|---|---|---|
| Горн-7 (игра) | ~/Projects/Full_Stack/Gorn-7 | Gorn-7, **закрытое**, 432 МБ | main · f89da27 09.12 «рой камней у крупных тел», 217 коммитов | 0 | **нет** | gorn-7.pages.dev ✅ |
| Горн-7 на Unreal | ~/Projects/Full_Stack/Gorn7_UE | Gorn7_UE, закрытое | main · 109f4da 09.12, 1 коммит | 0 | нет, README нет | — |
| Горн-7 · Оценка | ~/Projects/Full_Stack/Gorn-7-оценка | Gorn-7-ocenka, закрытое | main · 4dcd9f4 10.12 | 0 | нет | Cloudflare Worker ✅ (по приглашению) |
| Форекс | ~/AI/forex | **нет** (и не git) | — | — | нет | — |
| Кабинет министров | ~/Projects/Full_Stack/Кабинет_министров | нет (и не git) | — | — | КАБИНЕТ_BIBLE.md ✅ | — |
| Кузница миров (станция) | ~/WorldForge | WorldForge, закрытое, 90 МБ | main · c1213c4 12.12, 80 коммитов | 12 файлов | нет (есть station/README.md) | только местная станция |
| Universe | ~/Projects/Full_Stack/universe | universe, открытое | main · 3f6909b **25.11** (17 дней тишины), 108 коммитов | 0 | UNIVERSE_BIBLE.md (только RU) | dubnovalexey.github.io/universe ✅ |

Примечание: файла **~/WorldForge/UNIVERSE_BIBLE.md нет** — единственная библия Universe лежит в самом проекте.

## 2. Портфолио в ~/Projects/Full_Stack (все с сайтом на Pages, все чистые, если не сказано иное)

| Проект | Ветка · последний коммит | На витрине Universe | Библия |
|---|---|---|---|
| cosmo-game-hub | main · 14.11 | ✅ флагман | ✅ 5 языков |
| smart-fridge-app | main · 14.11 | ✅ флагман | нет |
| Olympic-Rings-Gallery | main · 13.11 | ✅ | нет |
| Three-Pixels-to-Centaur | main · 14.11 (репо **845 МБ** — близко к пределу Pages 1 ГБ) | ✅ | нет |
| Props | main · 16.11 · не закоммичен eslint | ✅ | нет |
| Mars-project2 | main · 16.11 | ✅ | нет |
| cosmo-market | main · 14.11 | ✅ | нет |
| Best-Coffee-Regions_05L | main · 13.11 | ✅ | нет |
| Library | master · 14.11 | ✅ | нет |
| AI_Logistic_Pipeline | main · 13.11 | ✅ | нет |
| Cosmo-Glass-Chess | main · 13.11 | ✅ | нет |
| star-wars-ts-routing | master · 14.11 · не закоммичен typescript-eslint | ✅ | нет |
| todo-ts | master · 09.11 · не закоммичен typescript-eslint | ✅ | нет |
| weather-ts | master · 25.11 | ✅ | нет |
| devil-cat-card | main · 14.11 | ✅ | нет |
| cosmo-martians | main · 13.11 | ✅ мини | нет |
| game-of-life-main | на Маке ветка зовётся main, на GitHub — master (коммит тот же) · 13.11 | ✅ мини | нет |
| Clock | master · 13.11 | ✅ мини | нет |
| Shakshuka | main · 14.11 | ✅ мини | нет |
| L_12_HandCrafts | main · 14.11 | ✅ мини | нет |
| L_09_Google | main · 13.11 | ✅ мини | нет |
| Star_Wars (HTML) | main · 14.11 | ✅ мини | нет |
| **L_06_Coffee_vanil** | ветка bootstrap · 13.11; origin — файл .bundle на Диске | ❌ | нет — **на GitHub его нет** |

Не проекты (папки-хранилища в Full_Stack): reports, research_notes, gorn7-kosmos2 (только скриншоты), КОММИТ_0912_патчи,
плюс ~60 отдельных .md/.txt в корне (планы, отчёты, тексты коммитов 29.11–09.12).

## 3. Учёба Tel-Ran (~/Projects/Tel-Ran)

| Папка | Куда смотрит origin | Ветка · коммит | Состояние |
|---|---|---|---|
| Orion_device | FullStack66-webinars/devices-control (курс) | hw46/Orion · 07.12 | чисто |
| Orion_device-typescript-migration | то же | feature/typescript-migration · 04.12 | **17 файлов не закоммичено, 8 позади / 7 впереди** |
| Orion_device-control | DubnovAlexey/Orion_devices-control (форк) | feature/device-registration · 26.11 | у ветки нет пары на GitHub |
| typescript-detective-lab | DubnovAlexey/typescript-detective-lab | main · 03.12 | чисто, README нет |
| DeviceForm.jsx | — | — | одиночный файл в корне Tel-Ran |

Инструменты без git: ~/Projects/Tools/qa, ~/Projects/Tools/tokens-lab.

## 4. Только на GitHub (на Маке копии нет) — 32 хранилища, учёба 2025–2026

FS_66, FS-66, FS66_L_03, FS_66_L_03_clon, Fish, L_12_HW_css-grid-vs-bootstrap, L_10_float, HTML_Form, chess-board, L_04_CSS,
html_webinars, book-store, shmitter, shmitter-react-redux, test3-key-react, ts-intro, star-wars-ts, 24-react-todo, weather,
star-wars-react, homework.js, 20-hw-company, 19-hw-persons, 17-hw-library-stats.js, Mars-project, 14-hw-library-dom,
12-js-intro3, W_L_hw_js (122 МБ), JS_L1HW, coffee-bootstrap, HWL-8, webinar-css (форк).
С сайтом из них: Fish, 24-react-todo, 20-hw-company, 17-hw-library-stats.js, coffee-bootstrap (200);
shmitter-react-redux и star-wars-react — **404** (Pages включены, а сайта нет).

## 5. Копии и дубли

- **Tel_Ran / Projects_JS — дубли.** Старые копии с Windows (C:\Tel_Ran\FS_66\Lessons, C:\Projects\Projects_JS) сверены с GitHub
  ещё в PORTFOLIO_PROJECTS_PLAN_RU.md. На Маке: ~/Диск/Резервная копия курсов/Tel_Ran (332 КБ, по сути ярлыки Диска) — дубль.
  Папки Projects_JS на Маке нет.
- **Резерв Windows** ~/Диск/Кузница миров — переезд и обмен/РЕЗЕРВ-WINDOWS/2026-11-2x/репозитории — снимки тех же 23 проектов.
- Родня по названию (не точные копии, решать Алексею): FS_66 ↔ FS-66; FS66_L_03 ↔ FS_66_L_03_clon (clon = копия);
  Mars-project → Mars-project2; star-wars-ts / star-wars-react / Star_Wars → star-wars-ts-routing;
  weather → weather-ts; 24-react-todo → todo-ts; shmitter → shmitter-react-redux; 14-hw-library-dom → Library (Library начат с него).
- coffee-bootstrap (08.2025) и L_06_Coffee_vanil (07.2026) — **разные** проекты, не дубль.

## 6. Карта Universe: что входит и под каким видом

- **Вид:** проекты — планеты вокруг Уробороса. Появляются с визиткой первого цикла, в покое под «пеленой», при наведении —
  цвет и фавикон, клик — окно-просмотрщик с живым сайтом в iframe, «Код на GitHub ↗», «Открыть отдельно ↗».
- **Размеры:** flagship — Cosmo Game Hub, Умный холодильник; showcase — 13 проектов; mini — 7 проектов (см. §2).
- **Каталог** — frontend/src/core/projectCatalog.ts, 22 записи; адреса строятся как dubnovalexey.github.io/<id>/.
- **Языки сцены:** ru, en, he, es. Имена планет — только ru и en.

## 7. Чего не хватает на витрине

1. **Горн-7** — главный проект, на витрине его нет. Репо закрытое, сайт на Cloudflare (gorn-7.pages.dev) —
   каталог умеет только github.io и открытые репо.
2. **Кузница миров, Кабинет министров, Форекс** — нет. Они закрытые/личные: в iframe их показывать нельзя,
   нужна «витринная карточка» (описание, кадры, видео) без кода и без личных данных. Форекс — только с «да» Алексея.
3. **Gorn7_UE** (Unreal) — не веб, нужен ролик или кадры.
4. **L_06_Coffee_vanil** — был в планах как мини-проект, но нет на GitHub и в каталоге.
5. **Французский** в сцене и в именах планет; иврит/испанский — в именах планет.
6. **Новейшие учебные работы** (Orion devices, typescript-detective-lab) — не отобраны, решать Алексею.

## 8. Где бумага расходится с жизнью

| Бумага | Жизнь |
|---|---|
| Задание: библия в ~/WorldForge/UNIVERSE_BIBLE.md | такого файла нет; есть только universe/UNIVERSE_BIBLE.md |
| Правило 08.11: «у каждого проекта библия на 5 языках» | библии у 3 проектов; UNIVERSE — только RU; Горн-7 и Кузница — без библии |
| Библия §8.5: «у каждого из 21 проекта», «ветка site» | в каталоге 22 (Props добавлен 11.11); ветка site целиком влита в main и стоит с 07.11 |
| Библия и README: 5 языков (RU, HE, EN, ES, FR) | README — 5 языков ✅; сцена — 4 (нет FR); имена планет — 2 |
| Universe = витрина всех проектов (12.12) | на витрине только учебное портфолио ноября |
| PORTFOLIO_PRESENTATION_REVIEW: 22 проекта, в том числе photoclub-objectiv | photoclub-objectiv нет ни на Маке, ни на GitHub |
| ПРОЕКТЫ_ОБЗОР §7: «включить Pages у шести репо» | сделано — все 22 планеты открываются (200) |
| Правило «файлы ≤1000 строк» | в Universe один файл больше: tests/parityAndSeams.test.ts — 1134 строки |
| PORTFOLIO_HANDOFF §9: ссылка на план интеграции | ведёт на путь Windows C:\Users\alex4\.codex\… — на Маке не открывается |

## 9. Предложения (ничего не делаю без «да»)

1. Добавить на витрину **Горн-7** планетой-флагманом (ссылка на gorn-7.pages.dev, без ссылки на закрытый код).
2. Придумать **витринные карточки** для закрытых проектов (Кузница, Кабинет, Unreal): текст + кадры, без iframe.
3. Обновить UNIVERSE_BIBLE §8.5 под жизнь (22 проекта, ветка site влита, новые разделы меню) — сначала копия в ~/AI/logs/.
4. Добавить **французский** в сцену и имена планет на всех 5 языках.
5. Починить или выключить сайты-404: shmitter-react-redux, star-wars-react (делает Алексей в настройках GitHub).
6. Разобрать дубли из §5: что оставить, что пометить «архив» на GitHub (делает Алексей).
7. Решить судьбу L_06_Coffee_vanil: выложить на GitHub (Алексей) и добавить мини-планетой — или оставить в учёбе.
8. Сделать эту опись страницей для телефона (закрытая ссылка, только для Алексея).
