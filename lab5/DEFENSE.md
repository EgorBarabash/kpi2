## Намір і критерії

Деталізував діаграму компонентів для UC-04 "Подати заявку на турнір". Вона детально показує з яких частин складається програма та які інтерфейси ці частини надають та потребують. Також описує порти через які система спілкується з зовнішними системами. Межа, як у UC лаби 2 з WebUI, Backend і БД; поза межею лише Представник команди. Зовнішніх систем немає - у Use Case лаби 2 їх немає. Форма - PlantUML component. Backend поділив на горизонтальні шари API -> Service -> Data Access, бо діаграми послідовності лаби 3 вже шарові. В Ai просив знайти розміжності з попередніми лабами та згенерувати діаграму за спекою. Результат перевіряв за критеріями 1-11.

## Топ-3 розбіжності

**Розбіжність 1:** коди відповідей та індекс не видно на діаграмі.
 
Що не так: На діаграмі не видно, хто видає 401 і 403 і де унікальний індекс: коди й індекс є лише в тексті spec. За самою картинкою критерії 7 і 8 перевірити неможливо.
 
До: (https://github.com/EgorBarabash/kpi2/commit/7a2846da1b32867bc6a4ca44ded7915a49c3f80b)
 
Фідбек: (https://github.com/EgorBarabash/kpi2/commit/ee9932163818ad33c411a451145091cb4c163dea)
 
Зміна spec: у критеріях 7 і 8 зробив note обов'язковими: біля AuthMiddleware - "401: немає токена або exp минув", біля ApplicationController - "BR-07 -> 403, NFR-10", біля БД - унікальний індекс (tournament_id, team_id) для заявок, які не rejected. (https://github.com/EgorBarabash/kpi2/commit/aa6b6047622da25b8eb627b1cf41b3f084a16b96)
 
Вихід після: https://github.com/EgorBarabash/kpi2/commit/a0c902cfc07295884054bcf36f35f0c4c55e4ef1
 
**Розбіжність 2:** REST API не на порту.
 
Що не так: lollipop REST API висів біля лівого краю Backend, хоча порт HTTP був угорі. Це суперечить розділу 5 spec і критерію 6.
 
До: (https://github.com/EgorBarabash/kpi2/commit/7a2846da1b32867bc6a4ca44ded7915a49c3f80b)
 
Фідбек: (https://github.com/EgorBarabash/kpi2/commit/ee9932163818ad33c411a451145091cb4c163dea)
 
Зміна spec: додав у розділі 5 і критерії 6, що REST API - це lollipop саме на порту HTTP. SQL - lollipop біля БД, з'єднаний з портом SQL out. (https://github.com/EgorBarabash/kpi2/commit/aa6b6047622da25b8eb627b1cf41b3f084a16b96)
 
Вихід після: https://github.com/EgorBarabash/kpi2/commit/a0c902cfc07295884054bcf36f35f0c4c55e4ef1
 
**Розбіжність 3:** перетин стрілок, бо критерію охайності не було.
 
Що не так: стрілка `runInTransaction` (ApplicationService -> DbClient) перетинала `findByEmail` (AuthService -> UserRepository). У spec не було жодної вимоги до охайності  .
 
До: (https://github.com/EgorBarabash/kpi2/commit/7a2846da1b32867bc6a4ca44ded7915a49c3f80b)
 
Фідбек: (https://github.com/EgorBarabash/kpi2/commit/ee9932163818ad33c411a451145091cb4c163dea)

Зміна spec: додав критерій 11 - перетинів мінімум; один перетин лишився, бо PlantUML не веде стрілку крізь пакет Data Access, це зафіксовано в audit.md. (https://github.com/EgorBarabash/kpi2/commit/aa6b6047622da25b8eb627b1cf41b3f084a16b96)
 
Вихід після: https://github.com/EgorBarabash/kpi2/commit/a0c902cfc07295884054bcf36f35f0c4c55e4ef1

## Ключове рішення — які альтернативи зважив і чому обрав цю (ADR):

ADR: 0016-concurrency-transaction-lock
 
За NFR-07 лаби 2 повторний запит має створити одну заявку (BR-01), а з одночасних заявок двох команд з одним гравцем має створитися не більше однієї (BR-02). Сервіс спершу перевіряє BR у порядку ADR 0012 і лише потім викликає `save`. Тоаму два паралельні запити можуть обидва пройти перевірки й обидва зберегтися.
 
Варіанти:
- лише унікальні індекси в БД - BR-01 так закривається, а BR-02 ні, бо гравці лежать у зв'язку `lists` без tournament_id і статусу. До того ж порушення приходить винятком БД, а не помилкою BR;
- оптимістичне блокування (поле version або updated_at у Tournament) - потрібне нове поле в ER, а при конфлікті доводиться повторювати всі перевірки;
- рівень ізоляції SERIALIZABLE - помилка серіалізації загальна, а не BR, і потрібна логіка повторів;
- транзакція з блокуванням рядка турніру + унікальний індекс для BR-01 - друга заявка на той самий турнір чекає на першу й отримує звичайну помилку BR-01 або BR-02, ER не змінюється. Ціна - заявки на один турнір обробляються по черзі.
 
Рішення: транзакція з блокуванням рядка турніру. Увесь `submitApplication` виконується в `runInTransaction` (DbClient). BR-07 перевіряється першим, без блокування. Для BR-04 турнір читається через `findByIdForUpdate`, і рядок лишається заблокованим до commit. Якщо якесь BR порушене, транзакція відкочується і сервіс кидає `ApplicationError(BR-xx)`. Унікальний індекс (tournament_id, team_id) для заявок не в статусі rejected лишається страховкою для BR-01.
 
Наслідки: у перевірці BR-04 `findByIdForUpdate` замінив `findById` з лаби 3. Сигнатури інших методів репозиторіїв не змінюються. Між репозиторіями і БД з'явився DbClient, бо транзакція одна на весь `submitApplication`.
 
ADR: 0016-concurrency-transaction-lock.md

## Перевірка — узгодженість із попередніми моделями (як перевірив):

Перед генерацією попросив AI знайти розбіжності spec з лабами 1-4. Мої відповіді - answers1.md (https://github.com/EgorBarabash/kpi2/commit/8a1cadd15e640226ad74a20324cc5ba2533d68eb). Разом із діаграмою за spec v3 попросив AI зробити аудит, щоб звірити діаграму з лабами 1-4 і нотацією лекції 11 - audit.md (https://github.com/EgorBarabash/kpi2/commit/a0c902cfc07295884054bcf36f35f0c4c55e4ef1).

1. Лаба 1: кожен репозиторій працює із сутністю ER (Tournament, Team_Member + Team_Member_Role, Game_Account, Tournament_Application + lists, User). Нових сутностей немає: сесія - це JWT, індекс - не сутність.
2. Лаба 2: NFR-01…NFR-10 прив'язані до компонентів, NFR-06 поза обсягом (це розгортання, а не UC-04). FR-03…FR-12 - ApplicationService. Зовнішніх систем у Use Case немає - <<external>> немає.
3. Лаба 3: кожен учасник діаграм S-01…S-12 (WebUI, ApplicationController, ApplicationService, 4 репозиторії, БД) є компонентом, а кожен виклик - стрілкою з тим самим методом. Нове - лише auth-ланцюжок (Router, AuthMiddleware, AuthController, AuthService, UserRepository), DbClient і `findByIdForUpdate` замість `findById` (ADR 0016, 0017).
4. Лаба 4: доріжка != компонент. "Представник команди" - актор + WebUI, "ApplicationService" - Backend і БД. Дії "Знайти заміну з акаунтом" і "Зберегти заявку pending" - GameAccountRepository і ApplicationRepository.
 

## Здача:

PR: <посилання на PR>
