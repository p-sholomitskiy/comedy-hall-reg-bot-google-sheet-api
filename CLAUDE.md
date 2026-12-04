# comedy-hall-reg-bot

Telegram-бот регистрации гостей на вечера комедийного клуба. Данные хранятся в Google Sheets (один лист = одно мероприятие), своей БД нет. Язык интерфейса и сообщений: русский.

## Что делает бот (пользовательский сценарий)
Главное меню (reply-клавиатура): «Забронировать», «Проверить бронь», «Изменить бронь», «Отменить бронь», «Начать заново». `/start` и «Начать заново» сбрасывают сессию.
- Любой сценарий начинается с ввода телефона (`validatePhoneNumber`: форматы 375/79/370/371/48 без `+`). Ключ брони = телефон.
- Бронь: выбор мероприятий (inline-кнопки с галочками, «Завершить выбор») -> имя -> число мест -> (если мест ровно 2 и на листе включено) предложение столика на двоих -> (если на листе включён и есть) кальян -> запись в таблицу, стикер, сводка «Ваши актуальные брони», PDF `assets/rules.pdf`.
- Проверка: список броней по телефону. Изменение: выбор мероприятия, затем имя/места/столик/кальян перезаписываются. Отмена: удаление строки.
- Листы, у которых название мероприятия содержит `❌`, скрыты от бота (`filterByXMarkInPartyName`).
- Состояние диалога: `ctx.session` (telegraf `session()` в памяти, `UserSession` в `bot.types.ts`), поле `step` — `input_phone | select_party | input_name | input_places | input_hookah | input_table`, `action` — `reserve | edit | delete | check`. После рестарта процесса сессии теряются.

## Стек и запуск
TypeScript (ESM, `"type": "module"`, импорты с суффиксом `.js`), Node 22.x, telegraf 4 (long polling, `bot.launch()`), googleapis + google-auth-library (service account), dotenv. Тестов и линтера нет.
- `npm run build` — `tsc` (src -> dist, `module: nodenext`, `strict`).
- `npm start` — `node dist/bot/bot.service.js` (нужна предварительная сборка).
- `npm run dev` — `tsx watch src/test.ts`, но `src/test.ts` не существует: скрипт сломан. Для локального запуска: `npm run build && npm start` или `npx tsx watch src/bot/bot.service.ts`.
- Локально нужен `.env` (в `.gitignore`), см. переменные ниже. PDF читается по относительному пути `assets/rules.pdf`: запускать из корня репозитория.

## Переменные окружения (только имена)
- `BOT_TOKEN` — токен Telegram-бота (`bot.service.ts`).
- `SPREADSHEET_ID` — id Google-таблицы с листами мероприятий.
- `GOOGLE_SPREAD_SHEET_ACCESS_JSON` — JSON сервисного аккаунта целиком одной строкой (`google/auth.ts`, `JSON.parse` на старте, scope `spreadsheets`). Сервисному аккаунту нужен доступ редактора к таблице.
- `GS_URL` — читается в `bot.service.ts`, но нигде не используется (остаток от старой версии).

## Архитектура
Поток: Telegram -> `bot/bot.service.ts` (хендлеры, состояние) -> `api/bookings.api.ts` (бизнес-логика, валидация, логи) -> `sheets/sheets.repo.ts` -> `google/sheets.client.ts` -> Google Sheets API v4.
- `src/bot/bot.service.ts` — точка входа: меню, `bot.hears`, `bot.on('text')` (switch по `step`), `bot.action` (`select_N`, `finish_selection`, `hookah_yes|no`, `table_yes|no`), `bot.catch`, graceful shutdown (SIGINT/SIGTERM -> `bot.stop`).
- `src/bot/bot.types.ts` — `UserSession`, `SheetOption`, `MyContext` (Context + session).
- `src/api/bookings.api.ts` — `addNewBooking`, `updateBookingRows`, `deleteBookingRow`, валидаторы, `findRowsByPhone`, `getRandomMessage`; структурные логи операций.
- `src/api/messages.api.ts` — все тексты (массивы вариантов для `getRandomMessage`, welcome, `tableOfferMessage/Keyboard`).
- `src/sheets/sheets.repo.ts` — чтение (`getSheetsProperties`, `getAllSheetsData`, `getCurrentBookingsByPhone`), `appendRowToSheets` (+ форматирование строки), `batchUpdateRowsByMap`, `batchDeleteRowsByMap`, `getBookingRowsByPhone`.
- `src/sheets/sheets.constants.ts`, `sheets.types.ts` — адреса ячеек/колонок, `ISheetData`, `IBookingRow`, enum `DataCells`.
- `src/google/auth.ts`, `sheets.client.ts` — `GoogleAuth` и общий `sheetsClient`.
- `src/utils/logger.util.ts` + `src/models/utils/logger.model.ts` — `createLogEventRecord`.
- `assets/` — `rules.pdf` (отправляется после брони), `stool.png`. `dist/` — скомпилированный JS.

## Раскладка Google Sheets
Один лист = одно мероприятие; бот перебирает все листы таблицы. Шапка читается из фиксированных ячеек (`DataCells`, `sheets.types.ts`):
- `J1` название мероприятия; `S1` свободных мест; `W1` свободных кальянов; `Q1` свободных столиков; `O1` цена столика; `M1` флаг «предлагать столик»; `U1` флаг «предлагать кальян» (флаги — строка `TRUE`). Свободные места и остатки считаются формулами в самой таблице, бот их только читает.
- Брони: диапазон `A2:H`, колонки: A время (ISO), B чекбокс «пришёл» (бот пишет пусто и ставит валидацию BOOLEAN), C имя, D телефон (ключ поиска), E места, F ник Telegram (`no_nickname`, если нет), G кальян (`1` или пусто), H столик на двоих (`1` или пусто).
- Добавление и обновление не трогают колонки I:W (там формулы/служебное). Новая строка добавляется после последней непустой в A:H, затем ей выставляются границы и выравнивание. Обновление пишет только C:H.
- Удаление (`deleteDimension`, `dimension: 'ROWS'`) удаляет строку целиком, включая её ячейки I:W, а строки ниже сдвигаются вверх. Не держать в I:W той же строки данные, которые должны пережить отмену брони.
- `PARTY_META_RANGES` и `PHONE_COLUMN_INDEX` в `sheets.constants.ts` сейчас не используются. Изменение раскладки таблицы требует правок в `DataCells`, `BOOKINGS_START_ROW`, `START_*_COL/END_COL` и маппинга в `getAllSheetsData`.

## Конвенции
- Код в стиле проекта: 2 пробела, одинарные кавычки, точки с запятой, ESM-импорты с `.js`. Тексты и комментарии на русском (часть комментариев на английском).
- Логи: `createLogEventRecord({event, fields, level})` печатает `event | timestamp= | level= | key="value" | operationId=`. События `booking.<add|update|cancel>.<requested|success|failed|not_found>`, `booking.summary.failed`. Каждая операция имеет `operationId` (UUID). В логи пишутся имя и телефон гостя (ПДн) — не расширять без необходимости.
- Ошибки: репозиторий и api бросают исключения; api логирует `failed` и пробрасывает дальше; `bot.catch` отвечает пользователю общим сообщением. В части веток `bot.service.ts` ошибка только `console.log` и проглатывается.
- Новые тексты добавлять в `messages.api.ts`, новые данные листа — через `DataCells` и `ISheetData`.
- `dist/` указан в `.gitignore`, но 12 файлов `dist/` уже отслеживаются git (закоммичены ранее). Деплой пересобирает проект сам (`tsc`), поэтому коммитить `dist/` не требуется; при правках `src` не обновляй `dist/` вручную. Если `git status` показывает изменения в `dist/` после сборки, не включай их в коммит без явного решения.

## Деплой
Бот не деплоится из этого репозитория напрямую. Он подключён как git-submodule `bots/comedy-hall` в `/Users/solomickijpavel/Desktop/heroku/telegram-bots-deploy` (рядом второй бот `globusbus`). В deploy-репозитории (не править отсюда):
- `heroku-postbuild`/`build:bots`: `npm ci` и `npm run build` в `bots/comedy-hall`; `npm start` запускает оба бота через `concurrently` (`cd bots/comedy-hall && npm start`).
- `Dockerfile.worker` (node:22-slim, multi-stage, `npm prune --omit=dev`, запуск от `node`), `Procfile`: `worker: npm start`. Workflow `.github/workflows/deploy.yml` (ручной `workflow_dispatch`, input `release`): `heroku container:push worker` и опционально `container:release` в приложение `comedy-hall-bot` (секрет `HEROKU_API_KEY`).
- Процесс: запушить изменения в этот репозиторий (PR в main) -> в `telegram-bots-deploy` обновить указатель сабмодуля (`git -C bots/comedy-hall fetch origin`, затем `git -C bots/comedy-hall checkout origin/main` или нужный коммит, затем `git add bots/comedy-hall` и коммит; `pull` не подходит: сабмодуль в detached HEAD) -> запустить workflow деплоя. Без обновления указателя Heroku соберёт старую версию. Переменные окружения задаются на стороне Heroku.
- Локальный `Procfile` в этом репозитории (`worker: npm start`) нужен только при отдельном деплое.
- Бот работает как один процесс long polling: два одновременных экземпляра с одним токеном дадут конфликт 409.

## Особенности и ловушки
- Дубль логики: ветки edit/reserve в `input_places` и обработчики `hookah_*`/`table_*` содержат почти одинаковые блоки (запись, сообщения, сброс сессии). Правя поток, менять все копии.
- Правило столика различается: в `edit` свой столик сохраняется, даже если свободных нет (`hasTableForTwo`), в `reserve` нужен `tables > 0`. Столик предлагается только при ровно 2 местах.
- `maxAvailable` стартует с 155 и берёт минимум по выбранным листам (`availableSeats + currentSeats`).
- Бронь по телефону ищется по первому совпадению строки; два гостя с одним телефоном на одном листе не поддерживаются. Номер сохраняется как введён (строкой).
- Состояние `allTablesData` снимается при вводе телефона и может устареть; поэтому сводка брони перечитывает данные заново (`getCurrentBookingsByPhone`). Проверки наличия мест в момент записи нет (гонка между гостями возможна).
- Валидация имени: только буквы/пробел/дефис/апостроф; слово «отмен» даёт шуточный отказ.
- В `bot.service.ts` захардкожены Telegram sticker file_id и закомментированный код прогресс-бара.
- В `package.json` `@types/node` и `ts-node` объявлены и в dependencies, и в devDependencies; `main` указывает на несуществующий `dist/bot.js`.
- `GoogleAuth` создаётся на импорте: без `GOOGLE_SPREAD_SHEET_ACCESS_JSON` процесс падает на старте. `bot.launch()` вызывается на импорте модуля.
- Ошибки в `bot.on('text')` из `addNewBooking` в ветке reserve без кальяна только логируются: пользователю ответа об ошибке не будет.
