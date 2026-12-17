## 1. Намір і межа системи

Ця Специфікація деталізує компонентну будову системи для UC-04 "Подати заявку на турнір": з яких частин складається система, які інтерфейси вони надають і потребують, через які порти система спілкується із зовнішнім світом. Межа системи - веб-застосунок (NFR-01). Усередині межі - WebUI, Backend і БД; шари API, Service і Data Access - усередині Backend. WebUI - клієнтська частина системи: сторінки й скрипти віддає система, а виконуються вони в браузері. Поза межею - лише Представник команди.

## 2. Стиль архітектури

Горизонтальні шари: UI -> API -> Service -> Data Access -> DB. Залежності йдуть лише згори вниз, шар знає тільки шар під собою. API, Service і Data Access - шари всередині Backend; WebUI і БД - окремі частини системи поза Backend, з'єднані з ним через порти.

- Чому шари: діаграми послідовності лаби 3 вже шарові (WebUI -> ApplicationController -> ApplicationService -> репозиторії -> БД) тому компоненти й повідомлення лаби 3 лягають на шари без змін.
- Чому не вертикальні модулі: в обсязі один UC і одна сутність, яку створюють (Tournament_Application). Модуль "Заявки" був би єдиним, а репозиторії Tournament, Team_Member, Game_Account однаково потрібні іншим UC і їх довелося б ділити між модулями.
- Напрям абстракцій: усередині Backend - пунктирні залежності від конкретних компонентів. Lollipop - лише на портах Backend: REST API (HTTP in) і SQL (SQL out).

## 3. Компоненти

UI:
- **WebUI** - учасник WebUI лаби 3; клієнтська частина, що виконується в браузері. Форма заявки, вибір складу, повідомлення про результат. NFR-03 (смартфони від 360 px, Chrome/Firefox/Safari), NFR-08 (інтерфейс і помилки українською).

Backend:
- **Backend** - нове; серверний застосунок, що містить шари API, Service і Data Access. З WebUI і БД з'єднаний лише через порти HTTP і SQL на своїй межі.

API:
- **Router** - нове. Приймає запити з порту HTTP in і маршрутизує їх: `login` -> AuthController, решту - через AuthMiddleware до ApplicationController (NFR-01).
- **AuthMiddleware** - новий компонент, у лабі 3 його не було (контролер "отримує готовий userId"). Стоїть перед контролером: перевіряє JWT з cookie (підпис ключем сервера і exp) без звернення до БД, бере з нього userId і через AuthService видає новий токен з exp = зараз + 60 хв (ковзне продовження). Немає токена, підпис не збігається або exp минув (60 хв без дій) - HTTP 401 (NFR-09).
- **ApplicationController** - ApplicationController з лаби 3. Бере userId від AuthMiddleware, передає запит сервісу й повертає у WebUI результат або `ApplicationError(BR-xx)` (ADR 0014). Виняток: `ApplicationError(BR-07)` - відмова в доступі до чужої команди - віддає як HTTP 403, бо цей код задає NFR-10 (ADR 0017).
- **AuthController** - новий компонент. Вхід за email і паролем (NFR-09); кладе JWT у cookie з HttpOnly, Secure, SameSite.

Service:
- **ApplicationService** - учасник ApplicationService лаби 3. Сутність Tournament_Application; перевіряє BR-01…BR-07 у порядку ADR 0012; FR-03…FR-12; повтор після помилки - ADR 0015. `submitApplication` виконується в одній транзакції (розділ 5, NFR-07).
- **AuthService** - нове. Перевіряє пароль за хешем bcrypt (User.hashed_password); підписує JWT (userId, exp = зараз + 60 хв) - при вході й при кожному продовженні; перевіряє підпис і exp токена (NFR-09).

Data Access:
- **TournamentRepository** - учасник лаби 3; Tournament (status, game_id, min/max_team_players, max_teams).
- **TeamMemberRepository** - учасник лаби 3; Team_Member + Team_Member_Role одним запитом.
- **GameAccountRepository** - учасник лаби 3; Game_Account (user_id, game_id).
- **ApplicationRepository** - учасник лаби 3; Tournament_Application + зв'язок `lists` (склад).
- **UserRepository** - нове; User (email, hashed_password) для AuthService.
- **DbClient** - нове; спільний клієнт БД для всіх репозиторіїв; надає транзакцію (`runInTransaction`) (NFR-07, ADR 0016).

DB:
- **БД** - учасник БД лаби 3; одна реляційна база з усіма сутностями ER; заявка є після перезапуску (NFR-07).

## 4. Інтерфейси provided / required

- **Router** provides REST API на порту HTTP (для WebUI): `submitApplication`, `getAvailablePlayers`, `login` (нове). Requires: AuthController, AuthMiddleware.
- **ApplicationController** provides: `submitApplication(tournamentId, teamId, playerIds)`, `getAvailablePlayers(teamId)`. Requires: ApplicationService; userId отримує від AuthMiddleware.
- **AuthController** provides (через Router): `login(email, password)` (нове). Requires: AuthService.
- **AuthMiddleware** provides: перевірений запит з userId. Requires: AuthService (`verifyToken`, `issueToken`), ApplicationController (передає йому запит з userId).
- **ApplicationService** provides: `submitApplication(tournamentId, teamId, playerIds, userId)` -> `Application(pending)` | `ApplicationError(BR-xx)`; `getAvailablePlayers(teamId, userId)`. Requires: TournamentRepository, TeamMemberRepository, GameAccountRepository, ApplicationRepository, DbClient (`runInTransaction`).
- **AuthService** provides: `login(email, password)` -> JWT, `verifyToken(token)` -> userId, `issueToken(userId)` -> JWT (нове). Requires: UserRepository.
- **TournamentRepository** provides: `findByIdForUpdate(tournamentId)` (замінює `findById` лаби 3 у перевірці BR-04: те саме читання, але з блокуванням турніру до кінця транзакції, ADR 0016).
- **TeamMemberRepository** provides: `findActiveRoles(teamId, userId)`, `findActivePlayers(teamId)`.
- **GameAccountRepository** provides: `findUsersWithAccount(playerIds | candidateIds, gameId)`.
- **ApplicationRepository** provides: `findNotRejectedByTeam(tournamentId, teamId)`, `countAccepted(tournamentId)`, `findPlayersInNotRejected(tournamentId, playerIds)`, `save(application)`.
- **UserRepository** provides: `findByEmail(email)` (нове).
- **DbClient** provides: `runInTransaction(fn)` (нове). Requires: SQL через порт SQL out.
- **Репозиторії** require DbClient; їхні `query` / `insert` ідуть через DbClient до БД.
- **БД** provides SQL (lollipop): `query(сутність [+ зв'язок], filter)`, `insert(сутність [+ зв'язок], дані)` - операції з діаграм лаби 3.

## 5. Порти й зовнішні інтеграції

- **Порт HTTP in** - на межі Backend, між WebUI і Router (NFR-01); HTTPS, бо cookie має прапорець Secure. Через нього йдуть `submitApplication`, `getAvailablePlayers`, `login`; повертаються результат, `ApplicationError(BR-xx)`, 401 і 403. На діаграмі REST API - lollipop на порту HTTP in; WebUI стоїть над портом і потребує REST API (socket).
- **Порт SQL out** - на межі Backend, між DbClient і БД; потребує інтерфейсу SQL, який надає БД (`query`, `insert`). БД - окремий процес усередині межі системи, а не `<<external>>`: її схема - ER з лаби 1, і жодна інша система її не використовує.
- **Зовнішніх систем немає.** В UC-04 їх немає. OIDC-провайдер суперечить NFR-09 (вхід за email і паролем); SMTP потрібен лише для сповіщень і скидання пароля, а вони поза обсягом.
- **Конкурентність:** ApplicationService виконує `submitApplication` в одній транзакції (`runInTransaction` від DbClient). Перевірка BR-04 (друга за ADR 0012, після BR-07) читає турнір через `findByIdForUpdate` і блокує його до commit, тож заявки на один турнір обробляються по черзі. Додатково БД має унікальний індекс (tournament_id, team_id) для заявок не в статусі rejected. Деталі - ADR 0016.
- **Auth (NFR-09, NFR-10):** вхід і сесії - власні компоненти всередині системи (AuthController, AuthService, AuthMiddleware), без зовнішнього провайдера. Сесія - JWT у cookie з ковзним продовженням; refresh-токена й таблиці сесій немає, бо NFR-09 вимагає лише 60 хв без дій, а відкликання сесії у вимогах немає. Наслідок: токен не можна відкликати раніше exp. Відмова в доступі до чужих даних (NFR-10) - `ApplicationError(BR-07)` від ApplicationService; контролер віддає її як 403. Рішення - ADR 0017.
- **Черга й кеш не потрібні:** заявка обробляється синхронно в одному запиті; при 200 турнірах і 500 одночасних користувачах (NFR-02, NFR-04, NFR-05) вистачає однієї БД з індексами.

## 6. Поза обсягом

- **UC-10 "Розглянути заявку", UC-24 "Змінити склад заявки", UC-23** (крім S-09 - доступні гравці) - компонентів для них немає.
- **Реєстрація, скидання пароля, вихід, відкликання сесій** - лише вхід, потрібний для UC-04.
- **NFR-06 (HTTP 503 понад 1 000 одночасних користувачів)** - вимога до всієї системи, а не до UC-04; обмеження навантаження зазвичай ставлять перед застосунком, то воно належить до розгортання. Компонента для нього на діаграмі немає.
- **FR-01 (дія "Подати заявку" на сторінці турніру)** - у лабах 2-4 UC-04 починається, коли Представник уже обрав турнір, а сторінку турніру показує інший UC. Статус турніру однаково перевіряє BR-04 (S-07).
- **Закінчення сесії між проходами S-02** - Gherkin не описує, скільки часу минає між проходами; на заміну гравця вистачає кількох хвилин із 60 (NFR-09).
- **Точні HTTP-коди інших помилок BR (контракт API)** - поза обсягом; ApplicationController повертає тип помилки `ApplicationError(BR-xx)` (ADR 0014). HTTP-коди в архітектурі - лише 401 (AuthMiddleware) і 403 (ApplicationController, NFR-10).

## 7. Критерії прийняття

1. Одна компонентна діаграма UML (PlantUML); межа системи - один прямокутник з WebUI, Backend і БД; Представник команди - поза нею.
2. Шари API, Service і Data Access - усередині Backend; WebUI і БД - поза Backend, усередині межі системи; залежності лише згори вниз; шарів-обхідників (UI -> Data Access, Controller -> Repository) немає.
3. Є всі компоненти розділу 3 і лише вони; кожен на діаграмі або в аудиті має посилання на учасника лаби 3, сутність ER або REQ.
4. Усередині Backend усі залежності - пунктирні стрілки від залежного (Router -> AuthMiddleware -> ApplicationController, Router -> AuthController, контролери -> сервіси, сервіси -> репозиторії й DbClient, репозиторії -> DbClient); lollipop/socket - лише на портах: REST API (HTTP in) і SQL (наданий БД, потрібний SQL out).
5. Імена інтерфейсів і методів збігаються з повідомленнями лаби 3 (розділ 4); нові методи позначені "(нове)", замінені - "(замінює …)".
6. На межі Backend два порти з підписами: HTTP in (WebUI -> Router) і SQL out (DbClient -> БД); REST API - lollipop саме на порту HTTP in, SQL - lollipop біля БД, з'єднаний з портом SQL out; `<<external>>` немає, а аудит пояснює чому (розділ 5).
7. На сервері сесія не зберігається (JWT, розділ 5): компонента-сховища сесій немає, ER не змінено. 401 видає AuthMiddleware, 403 - ApplicationController для BR-07 (NFR-10); інших HTTP-кодів немає, ApplicationService кодів не має (ADR 0014). На діаграмі коди - note біля AuthMiddleware ("401: немає токена або exp минув") і біля ApplicationController ("BR-07 -> 403, NFR-10").
8. Видно, де гарантується NFR-07: транзакція `runInTransaction` від DbClient, `findByIdForUpdate` у TournamentRepository, унікальний індекс у БД (ADR 0016); індекс - note біля БД ("унікальний індекс (tournament_id, team_id) для заявок не в статусі rejected").
9. `audit.md`: трасування кожного компонента й залежності до ER, вимог, діаграм лаби 3 і процесу лаби 4; перевірка напряму залежностей; топ-3 розбіжності (зокрема DbClient між репозиторіями й БД замість прямих запитів лаби 3).
10. Є ADR 0016 (конкурентність) і 0017 (Auth) у MADR.
11. Діаграма охайна: шари стопкою, підписи не накладаються на компоненти, перетинів стрілок мінімум; єдиний допустимий перетин - `runInTransaction` (ApplicationService -> DbClient) з `findByEmail`, бо стрілка обходить пакет Data Access (обмеження розкладки PlantUML), аудит його фіксує.
