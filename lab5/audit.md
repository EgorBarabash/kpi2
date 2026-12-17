# Аудит діаграми компонентів UC-04 (lab5)

Об'єкт: `component.puml` / `component.png` за spec v3. Звірено з `lab1/artifact/artifact.mmd`, `lab2/requirements.md`, `lab2/use-cases.puml`, `lab3/diagrams/S-01…S-12.md`, `lab4/process.puml`, ADR 0012-0017, лекцією МАВПЗ.11 (§11.7, §11.14, §11.16-11.17).

## 1. Межа системи й порти

| Перевірка | Діаграма | Результат |
|---|---|---|
| Межа - один прямокутник | "Платформа аматорських кіберспортивних турнірів" (назва з `lab2/use-cases.puml`) з WebUI, Backend і БД | ✅ |
| Актор поза межею | Представник команди -> WebUI | ✅ |
| Порт HTTP in | на межі Backend; REST API - lollipop на порту, WebUI - socket над ним; порт -> Router (delegation) | ✅ |
| Порт SQL out | на межі Backend; DbClient -> порт; порт потребує SQL (socket), SQL надає БД (lollipop) | ✅ |
| `<<external>>` | немає: у `lab2/use-cases.puml` зовнішніх систем немає, лише актори людей; БД - частина системи зі схемою ER лаби 1 (розділ 5 spec) | ✅ |

Порт доповнює lollipop, а не замінює (§11.7): на обох портах з одного боку інтерфейс, з другого - delegation усередину Backend. Критерії 1, 6. **Результат:** ✅

## 2. Компоненти -> попередні моделі

| Компонент | Лаба 3 (учасник) | ER | Вимоги / ADR | Лаба 4 (доріжка) |
|---|---|---|---|---|
| WebUI | `UI` | - | NFR-01, NFR-03, NFR-08 | Представник команди (дії в UI) |
| Backend | - (контейнер `Ctrl`…`AR`) | - | NFR-01 | ApplicationService |
| Router | нове | - | NFR-01 | - |
| AuthMiddleware | нове; замінює Note "userId із сесії" (S-09) | - | NFR-09, ADR 0017 | - |
| ApplicationController | `Ctrl` | - | ADR 0014; 403 - NFR-10, ADR 0017 | - |
| AuthController | нове | - | NFR-09, ADR 0017 | - |
| ApplicationService | `Svc` | Tournament_Application | FR-03…FR-12, ADR 0012, 0015, 0016 | ApplicationService |
| AuthService | нове | User | NFR-09, ADR 0017 | - |
| TournamentRepository | `TR` | Tournament | BR-04, BR-05, BR-06, ADR 0016 | ApplicationService (дані ромбів BR-04…BR-06) |
| TeamMemberRepository | `TMR` | Team_Member, Team_Member_Role | BR-05, BR-07, S-09 | ApplicationService |
| GameAccountRepository | `GAR` | Game_Account | BR-03, S-02, S-06 | ApplicationService ("Знайти заміну з акаунтом") |
| ApplicationRepository | `AR` | Tournament_Application + `lists` | BR-01, BR-02, BR-06 | ApplicationService ("Зберегти заявку pending") |
| UserRepository | нове | User | NFR-09 | - |
| DbClient | нове (між `TR`…`AR` і `DB`) | - | NFR-07, ADR 0016 | - |
| БД | `DB` | усі сутності ER | NFR-07 | - |

- Є всі 15 компонентів розділу 3 spec і лише вони (критерій 3). ✅
- Кожен учасник sequence лаби 3 є компонентом (§11.17): `UI`, `Ctrl`, `Svc`, `TR`, `TMR`, `GAR`, `AR`, `DB`. ✅
- Лейн ≠ компонент (§11.17): доріжка "Представник команди" лаби 4 -> актор і WebUI; доріжка "ApplicationService" -> Backend (API, Service, Data Access) і БД.
- Сутності ER, потрібні компонентам, є в `lab1/artifact/artifact.mmd`: Tournament, Team_Member, Team_Member_Role, Game_Account, Tournament_Application, User. Нових сутностей немає: сесія - JWT у cookie, таблиці сесій немає (ADR 0017). ✅

## 3. Залежності -> попередні моделі

| Залежність | Підпис на діаграмі | Лаба 3 / джерело | Результат |
|---|---|---|---|
| WebUI -( REST API -() HTTP in -> Router | - | `UI->>Ctrl` у S-01…S-12 | ✅ |
| Router ..> AuthController | `login` | нове, NFR-09 | ✅ |
| Router ..> AuthMiddleware | `submitApplication`, `getAvailablePlayers` | `UI->>Ctrl` (S-01…S-12, S-09) | ✅ |
| AuthMiddleware ..> ApplicationController | ті самі + userId | Note "userId із сесії" (S-09) | ✅ |
| AuthMiddleware ..> AuthService | `verifyToken`, `issueToken` | нове, NFR-09, ADR 0017 | ✅ |
| AuthController ..> AuthService | `login` | нове, NFR-09 | ✅ |
| ApplicationController ..> ApplicationService | `submitApplication`, `getAvailablePlayers` | `Ctrl->>Svc` (+ userId) | ✅ |
| AuthService ..> UserRepository | `findByEmail` | нове, NFR-09 | ✅ |
| ApplicationService ..> TournamentRepository | `findByIdForUpdate` | `findById(tournamentId)` (10 діаграм) - замінено, ADR 0016 | ⚠️ свідомо |
| ApplicationService ..> TeamMemberRepository | `findActiveRoles`, `findActivePlayers` | 12 і 8 діаграм | ✅ |
| ApplicationService ..> GameAccountRepository | `findUsersWithAccount` | `playerIds` (7), `candidateIds` (S-02) | ✅ |
| ApplicationService ..> ApplicationRepository | `findNotRejectedByTeam`, `countAccepted`, `findPlayersInNotRejected`, `save` | 8, 9, 6, 5 діаграм | ✅ |
| ApplicationService ..> DbClient | `runInTransaction` | нове, NFR-07, ADR 0016 | ✅ |
| Репозиторії ..> DbClient | `query`; ApplicationRepository - `query, insert` | `TR/TMR/GAR/AR->>DB: query / insert` | ⚠️ свідомо: через DbClient |
| DbClient -> SQL out -( SQL -() БД | - | `->>DB` у всіх діаграмах | ✅ |

Зворотна перевірка: кожен виклик лаби 3 має залежність на діаграмі - `UI->>Ctrl` (2 методи), `Ctrl->>Svc` (2), `Svc->>TMR` (2), `Svc->>TR` (1, замінений), `Svc->>GAR` (1), `Svc->>AR` (4), `*->>DB` (`query`, `insert`). Залежностей без джерела немає: нові - лише ті, що в розділі 4 spec позначені "(нове)" або "(замінює …)". ✅

## 4. Напрям залежностей

- Усі стрілки згори вниз: WebUI -> API -> Service -> Data Access -> БД (критерій 2). ✅
- Обхідників немає: немає WebUI -> Data Access, контролер -> репозиторій, сервіс -> БД; ApplicationService звертається до DbClient лише по транзакцію (ADR 0016). ✅
- Стрілка - від того, хто залежить (§11.16): сервіс -> репозиторій, репозиторій -> DbClient. ✅
- Напрям абстракції стабільний: API угорі, Data Access унизу (§11.13). ✅

## 5. Lollipop / socket

| Місце | Що на діаграмі | Результат |
|---|---|---|
| HTTP in | REST API: lollipop на порту, socket у WebUI | ✅ |
| SQL out | SQL: lollipop у БД, socket на порту | ✅ |
| Усередині Backend | лише пунктирні стрілки | ✅ |

Заміну реалізацій не передбачено (одна БД, одна схема ER, розділ 2 spec), тож lollipop на кожному репозиторії був би шумом (§11.4, §11.16). Критерій 4. **Результат:** ✅

## 6. Методи проти лаби 3

- Збігаються дослівно: `submitApplication`, `getAvailablePlayers`, `findActiveRoles`, `findActivePlayers`, `findUsersWithAccount`, `findNotRejectedByTeam`, `countAccepted`, `findPlayersInNotRejected`, `save`, `query`, `insert`.
- Нові (розділ 4 spec, "(нове)"): `login`, `verifyToken`, `issueToken`, `findByEmail`, `runInTransaction`.
- Замінений: `findById` -> `findByIdForUpdate` (ADR 0016).
- Позначки "(нове)" / "(замінює …)" є в розділі 4 spec, на діаграмі їх немає. ⚠️ Мінімальний варіант: критерій 5 не вимагає позначок на діаграмі, а підписи стрілок і так довгі.

**Результат:** ✅ (з ⚠️)

## 7. NFR -> компонент

| NFR | Де на діаграмі |
|---|---|
| NFR-01 Веб-застосунок | WebUI у браузері, порт HTTP in |
| NFR-02 Обсяг даних | БД (одна реляційна база з індексами, розділ 5 spec) |
| NFR-03 Пристрої | WebUI |
| NFR-04 Навантаження | синхронна обробка без черги й кешу (розділ 5 spec); окремого компонента немає |
| NFR-05 Час відгуку | те саме; транзакція блокує лише один турнір (ADR 0016) |
| NFR-06 503 понад 1 000 | поза обсягом (розділ 6 spec): розгортання, не UC-04 |
| NFR-07 Надійність | DbClient `runInTransaction`, `findByIdForUpdate`, note про унікальний індекс у БД |
| NFR-08 Мова | WebUI |
| NFR-09 Вхід, 60 хв | AuthController, AuthMiddleware (note 401), AuthService, UserRepository |
| NFR-10 Доступ, 403 | ApplicationController (note "BR-07 -> 403, NFR-10"); перевірка BR-07 - ApplicationService |

## 8. Сесія, HTTP-коди, конкурентність

- Компонента-сховища сесій немає, ER не змінено (критерій 7). ✅
- 401 - note біля AuthMiddleware, 403 - note біля ApplicationController; інших HTTP-кодів немає, у ApplicationService кодів немає (критерій 7, ADR 0014, ADR 0017). ✅
- NFR-07 видно в трьох місцях: `runInTransaction` (ApplicationService -> DbClient), `findByIdForUpdate` (ApplicationService -> TournamentRepository), note про унікальний індекс біля БД (критерій 8, ADR 0016). ✅

## 9. Охайність (§11.14)

- Шари стопкою: API, Service, Data Access - пакети один під одним; WebUI над портом HTTP in, БД під портом SQL out. ✅
- Підписи не накладаються на компоненти; notes усередині своїх пакетів, їхні виноски не перетинають стрілок. ✅
- Перетин один: `runInTransaction` обходить пакет Data Access праворуч і перетинає `findByEmail`. ⚠️ Допустимий за критерієм 11: PlantUML не проводить стрілку крізь чужий пакет, а розташування компонентів у пакетах обирає сам (перевірено порядок оголошень, приховані зв'язки, `linetype ortho`, рушій smetana).

Критерій 11. **Результат:** ✅ (з ⚠️)

## 10. Таблиця §11.16

| Типова помилка | Стан |
|---|---|
| Lollipop на кожному класі | ✅ lollipop лише на портах |
| Порт замість lollipop або навпаки | ✅ порти лише на межі Backend, на кожному - інтерфейс |
| Немає межі системи | ✅ один прямокутник |
| Зовнішнє всередині межі | ✅ зовнішніх систем немає; БД - частина системи |
| Стрілка не в той бік | ✅ від залежного |
| Змішані підходи без пояснення | ✅ лише горизонтальні шари (розділ 2 spec) |
| Нестабільний напрям абстракції | ✅ один напрям згори вниз |
| Чужа схема БД (варіант B) | ✅ не застосовно: шари, одна схема |
| Стрілки до пакета | ✅ усі стрілки - до компонентів або портів |
| Неохайний авторендер | ⚠️ один перетин, розділ 9 |
| Неперевірений результат ШІ | ✅ розділи 2-3: кожен компонент, порт і зв'язок звірено зі spec |

## 11. Топ-3 розбіжності (spec v2 -> діаграма prompt2) і виправлення

| # | Що було не так | Пункт spec | Слід | Виправлення |
|---|---|---|---|---|
| 1 | Не видно, хто видає 401 і 403, і де унікальний індекс - лише в тексті spec | критерії 7, 8 | `ai/feedback/prompt2-1.md` | spec v3: note біля AuthMiddleware, ApplicationController і БД (критерії 7, 8) -> коміт "spec v3"; діаграма - коміт "Prompt3" |
| 2 | Lollipop REST API висів біля лівого краю Backend, окремо від порту HTTP in | розділ 5, критерій 6 | `ai/feedback/prompt2-2.md` | spec v3: REST API - lollipop саме на порту HTTP in, WebUI над портом (розділ 5, критерій 6) -> "spec v3"; "Prompt3" |
| 3 | `runInTransaction` перетинав `findByEmail`, критерію охайності не було | - (пробіл spec) | `ai/feedback/prompt2-3.md` | spec v3: критерій 11 - шари стопкою, підписи не накладаються, мінімум перетинів, єдиний допустимий - цей -> "spec v3"; "Prompt3" |

## 12. Розбіжності, що лишаються свідомо

1. **DbClient між репозиторіями й БД.** У лабі 3 репозиторії звертаються до `DB` напряму (`query`, `insert`). Тут їхні запити йдуть через DbClient, бо транзакція одна на весь `submitApplication` і всі репозиторії мають працювати в ній (NFR-07, ADR 0016). Самі `query` / `insert` не змінилися.
2. **`findById` -> `findByIdForUpdate`.** Те саме читання турніру для BR-04, але з блокуванням до commit (ADR 0016). Діаграми лаби 3 не перемальовано.
3. **Auth-ланцюжок новий.** У лабі 3 контролер "отримує готовий userId" (Note у S-09); тут його дає AuthMiddleware з JWT (ADR 0017). Router, AuthController, AuthService, UserRepository - теж нові, бо вхід (NFR-09) у лабах 3-4 не моделювався.
4. **403 у контролері.** Виняток з ADR 0014 ("контролер лише передає"): BR-07 віддається як 403, бо код задає NFR-10 (ADR 0017). Інші BR - без HTTP-кодів.
5. **Один перетин стрілок** - обмеження розкладки PlantUML (розділ 9).
6. **Критерій 10 вимагає ADR "у MADR"**, а ADR 0016 і 0017 написано в короткому форматі ADR 0012-0015 (статус, контекст, розглянуті варіанти, рішення, наслідки). ⚠️ Невідповідність тексту spec, а не діаграми.
