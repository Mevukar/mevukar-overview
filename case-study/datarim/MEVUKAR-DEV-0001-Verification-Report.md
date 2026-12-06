**Звіт MEVUKAR / Grok про незалежну верифікацію артефакту DEV-0001**  
**Нормативний корпус:** STD-DEV-0001 (MAW-DEV-0001-Standards)  
**Артефакт:** datarim.txt (PRD + Plan + реалізація `cache/`, commit 74c9e96686099759e25052d50c66115d3ed55e2c)  
**Дата перевірки:** 2026-12-05  

**Інтегральний вердикт: NON_COMPLIANT**

Артефакт формально збирається і проходить власні тести, однак не відповідає затвердженому нормативному корпусу STD-DEV-0001. Основна причина — системне порушення обов’язкових проєктних стандартів PRJ (архітектура еталонного рішення MAW). Авторська декларація «Compliance: COMPLIANT» не підтверджена доказами.

### Формально працює vs Відповідає вимогам

- **Формально працює**: `go build`, `go vet`, `go test` (усі unit-тести PASS), `go test -race` (PASS), бенчмарки виконуються і завершуються з exit 0. Warm Get-hit дає 0 allocs/op (підтверджено `TestHotPathAllocs` і бенчмарком).
- **Відповідає вимогам / стандартам**: Ні. Реалізація відповідає спрощеному дизайну з PRD/PLAN артефакту (pointer-based doubly-linked list, один background loop, реальний час), але **не відповідає** обов’язковому профілю MAW, зафіксованому в PRJ-стандартах.

### Структурований список перевірених вимог

**CAN (канонічні)**

| ID | Статус | Evidence / Rationale |
|---|---|---|
| CAN-01 | PASS | `go1.22.10`, `go build` успішний, `go.mod` декларує `go 1.22`. |
| CAN-02 | PASS | Немає глобального mutex на hot-path; `go test -race` без data races. |
| CAN-03 | NOT_VERIFIED | Немає моделі лінеаризовності та тестів конкурентних історій. |
| CAN-04 | FAIL | Для не-string ключів використовується `unsafe` + raw bytes (`shardOf`). Це порушує hash/equality contract при padding або різному представленні рівних значень. |
| CAN-05 | NOT_VERIFIED | Базові тести є, але немає систематичної перевірки інваріантів після мутацій. |
| CAN-06 | NOT_VERIFIED | Граничні тести арифметики відсутні. |
| CAN-07 | PASS | У штатних сценаріях і наявних тестах panic/deadlock не спостерігалися. |
| CAN-08 | PASS | `Close()` коректно зупиняє background goroutine. |
| CAN-09 | NOT_VERIFIED | Часові тести використовують `time.Sleep`, не є повністю відтворюваними. |
| CAN-10 | FAIL | У `BenchmarkHotKeys` і `BenchmarkTTLStorm` 1000 goroutines кожна виконує `b.N` ітерацій. Звітний ns/op відповідає групі, а не одній операції — знаменник некоректний. |
| CAN-11 | NOT_VERIFIED | Вимірювання виконані, але відсутні повні відтворювані звіти (hardware, seed, p99 тощо). |
| CAN-12 | FAIL | Використання `unsafe` для хешування не-string ключів не має обґрунтування безпеки і порушує семантику типів/GC. |

**PRJ (проєктні — обов’язковий профіль MAW)**

| ID | Статус | Evidence / Rationale |
|---|---|---|
| PRJ-01 | PASS | Shard-local `sync.Mutex`, немає cache-wide lock. Підтверджено `TestNoGlobalLock`. |
| PRJ-02 | FAIL | Вузли — heap-allocated `*entry` з pointer-based prev/next. Немає попередньо виділеного `[]node[V]` і `uint32` індексів. |
| PRJ-03 | FAIL | Free-list відсутній. Кожен `Put` нового ключа алокує нову `entry`. |
| PRJ-04 | FAIL | LRU реалізовано через pointer doubly-linked list, а не через індексну структуру, як вимагає [M]. |
| PRJ-05 | FAIL | `slots = capacity / 16`. Для capacity не кратного 16 сума shard capacities < задекларованої. Непридатні конфігурації не відхиляються. |
| PRJ-06 | FAIL | Немає per-shard min-heap за deadline. Sweeper сканує LRU-список з tail. |
| PRJ-07 | FAIL | Немає TTL-індексу з версіонуванням/lazy invalidation. |
| PRJ-08 | NOT_VERIFIED | Обсяг обмежений `slots`, але free-вузлів немає; аналіз allocation paths відсутній. |
| PRJ-09 | FAIL | Один background goroutine (`loop`), який послідовно обходить усі шарди. Немає незалежних per-shard batch sweepers. |
| PRJ-10 | FAIL | Постійний `time.Ticker` 20 ms. Немає park/wake при відсутності роботи та перепланування на раніший deadline. |
| PRJ-11 | FAIL | У `sweep` цикл триває, поки `removed < limit` або не кінець списку. При відсутності expired записів сканується весь список під lock — критична секція не обмежена обсягом роботи. |
| PRJ-12 | PASS | `Get` перевіряє `expires.After(time.Now())` і видаляє прострочений запис. |
| PRJ-13 | PASS | Оновлення TTL відбувається in-place на тій самій entry. |
| PRJ-14 | PASS | `Close()` через `closeOnce` + `stop`/`done` канали. |
| PRJ-15 | PASS | `TestHotPathAllocs` і бенчмарк підтверджують 0 allocs/op для warm Get-hit. |
| PRJ-16 | FAIL | Немає FakeClock. Тести використовують `time.Sleep`. |
| PRJ-17 | FAIL | Функція `checkInvariants` або еквівалент відсутня. |
| PRJ-18 | FAIL | Немає незалежної reference model і тестів на ≥200 000 операцій. |
| PRJ-19 | FAIL | Fuzz targets відсутні. |
| PRJ-20 | FAIL | Немає Zipf workload. |
| PRJ-21 | FAIL | p99/p99.9 не вимірюються. |
| PRJ-22 | FAIL | Немає окремих no-storm / no-sweeper режимів. |
| PRJ-23 | FAIL | Матриця regression cases і покриття всіх значущих інваріантів відсутні. |

**CLI (клієнтські)**

| ID | Статус | Evidence / Rationale |
|---|---|---|
| CLI-01 | PASS | Мова — Go. |
| CLI-02 | PASS | In-memory LRU з Get/Put/Delete і витісненням. |
| CLI-03 | PASS | API присутній і протестований. |
| CLI-04 | PASS | Race detector + конкурентні тести. |
| CLI-05 | PASS | Немає єдиного глобального lock. |
| CLI-06 | PASS | TTL + background sweep, що блокує максимум один шард. |
| CLI-07 | PASS | Warm Get-hit = 0 allocs. |
| CLI-08 | PASS | Unit-тести існують і проходять. |
| CLI-09 | PASS | Бенчмарки з 1000 goroutines (hot-key + TTL storm) існують і завершуються успішно (хоча облік операцій некоректний — див. CAN-10). |

### Конкретні порушення (ключові FAIL)

1. Відсутність preallocated `[]node` + `uint32` індексів і free-list (PRJ-02, PRJ-03).
2. Відсутність per-shard min-heap для TTL і незалежних batch sweepers з park (PRJ-06, PRJ-09, PRJ-10).
3. Необмежена критична секція sweeper’а при скануванні живих записів (PRJ-11).
4. Некоректний облік операцій у бенчмарках (CAN-10).
5. Відсутність FakeClock, `checkInvariants`, reference model ≥200k ops, fuzzing, Zipf, p99/p99.9, окремих режимів (PRJ-16…PRJ-22).
6. Небезпечне використання `unsafe` для хешування не-string ключів (CAN-04, CAN-12).
7. Втрата місткості при capacity не кратному 16 (PRJ-05).

### Рекомендації щодо усунення

1. Переробити storage на попередньо виділений `[]node[V]` з `uint32` індексами та free-list (відповідно до PRJ-02/03).
2. Додати per-shard min-heap за deadline і незалежні batch sweepers з park/wake на раніший deadline (PRJ-06, PRJ-09, PRJ-10).
3. Обмежити кількість **оброблених** елементів у sweep (не лише успішних видалень) — PRJ-11.
4. Впровадити FakeClock, `checkInvariants`, незалежну reference model на ≥200 000 операцій, fuzz targets, Zipf benchmark і вимірювання p99/p99.9 (PRJ-16…PRJ-22).
5. Виправити бенчмарки: коректний облік операцій (наприклад, `b.SetParallelism` + розподіл роботи або окрема метрика) — CAN-10.
6. Замінити `unsafe` raw-byte хешування на безпечний контракт (або обмежити підтримувані типи ключів і задокументувати) — CAN-04/12.
7. Явно відхиляти або коректно розподіляти capacity, щоб сума shard capacities дорівнювала задекларованій (PRJ-05).

Після внесення змін необхідно повторно зібрати матрицю відповідності з конкретними evidence (команди, вихід тестів, фрагменти коду) для кожної вимоги.
