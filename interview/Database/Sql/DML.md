### Что такое UPSERT (INSERT ON CONFLICT)?
UPSERT (UPDATE + INSERT) — атомарная операция: если запись существует — обновить, если нет — вставить.  
#### Представь: ты пишешь счётчик просмотров страницы. Логика простая: если запись существует — увеличь счётчик, если нет — создай с 1.  
Наивный подход разбивает это на два шага: сначала SELECT проверяет наличие строки, потом в зависимости от результата выполняется UPDATE или INSERT. 
```java
-- ❌ Наивный подход с race condition (два отдельных шага)
-- Шаг 1: проверяем существование
SELECT views FROM page_views WHERE url = '/home';

-- Шаг 2 (если строка есть): обновляем
UPDATE page_views SET views = views + 1 WHERE url = '/home';

-- Шаг 2 (если строки нет): вставляем
INSERT INTO page_views (url, views) VALUES ('/home', 1);
```
Что может пойти не так:
```java
Время  | Поток 1 (первый визит)       | Поток 2 (второй визит)
-------+------------------------------+------------------------------
t1     | SELECT → пусто               |
t2     |                              | SELECT → пусто
t3     | INSERT (url, views=1) ✓      |
t4     |                              | INSERT (url, views=1) ❌ ERROR!
       |                              | duplicate key violation!
```
```java
Время  | Поток 1 (update счётчика)    | Поток 2 (update счётчика)
-------+------------------------------+------------------------------
t1     | SELECT views = 100           |
t2     |                              | SELECT views = 100
t3     | UPDATE views = 101           |
t4     |                              | UPDATE views = 101 (не 102!)
```
Решение: UPSERT  
100% гарантия: если 2 потока вызовут это одновременно, счётчик станет 2, а не 1.  
```java
-- ✅ Атомарно, без race condition
INSERT INTO page_views (url, views)
VALUES ('/home', 1)
ON CONFLICT (url) DO UPDATE SET
   views = page_views.views + 1;

Синтаксис:
INSERT INTO table (columns)
VALUES (values)
ON CONFLICT [conflict_target] conflict_action
```
Все варианты обработки конфликтов:
#### 1. DO NOTHING — игнорировать конфликт

Сценарий: Импорт данных из внешней системы. Если запись уже есть — пропустить, не перезаписывать.
Реальный пример: Идемпотентный импорт
Проблема: ETL-процесс падает на полпути. Запускаем заново — получаем дубликаты.
```java
Сценарий без DO NOTHING:
09:00 - Начали импорт 1 млн пользователей
09:15 - Импортировано 500K пользователей
09:16 - Сбой сети, процесс упал
09:20 - Перезапустили импорт
09:21 - ERROR: duplicate key value (первые 500K уже есть!)
       Импорт остановился, нужно чистить вручную

-- ❌ Без защиты от дубликатов: при повторном запуске импорта
-- ERROR на первом же уже существующем email
INSERT INTO users (email, name) VALUES ('user@test.com', 'User');
```

Решение: DO NOTHING = идемпотентность
```java
-- ✅ С защитой - можно запускать сколько угодно раз
INSERT INTO users (email, name) VALUES
   ('alice@test.com', 'Alice'),
   ('bob@test.com', 'Bob')
ON CONFLICT (email) DO NOTHING;
-- Вернёт число реально вставленных строк (уже существующие пропущены)

-- Таймлайн с DO NOTHING:
-- 09:00 - Запуск 1: вставлено 500K пользователей (500K новых)
-- 09:16 - Сбой
-- 09:20 - Запуск 2: вставлено 500K пользователей (0 новых, 500K пропущено, 500K новых)
-- Итого: 1 млн пользователей, 0 дубликатов ✓
```

#### 2. DO UPDATE — обновить при конфликте
Сценарий: Синхронизация с внешней системой. Если данные изменились — обновить, если новые — добавить.

EXCLUDED — это специальная псевдо-таблица, содержащая значения, которые вы пытались вставить.
```java
-- Что происходит под капотом:
INSERT INTO users (email, name, age)
VALUES ('test@test.com', 'John', 25)  -- это попадает в EXCLUDED
ON CONFLICT (email) DO UPDATE SET
   name = EXCLUDED.name;  -- EXCLUDED.name = 'John'

-- По сути:
-- users.name = то_что_мы_пытались_вставить.name
```
Пример 1: Полная замена (Last Write Wins)
```java
-- Синхронизация профиля из внешней системы
INSERT INTO users (email, name, age, country)
VALUES ('john@example.com', 'John Doe', 30, 'USA')
ON CONFLICT (email) DO UPDATE SET
   name = EXCLUDED.name,        -- заменить на новое
   age = EXCLUDED.age,           -- заменить на новое
   country = EXCLUDED.country,   -- заменить на новое
   updated_at = NOW();           -- зафиксировать время

-- Результат:
-- Запись есть → обновлены все поля
-- Записи нет → вставлена новая
```
Пример 2: Счётчики — классический use case
```java
-- Реальный сценарий: аналитика кликов
-- Каждый клик по кнопке увеличивает счётчик

INSERT INTO button_clicks (button_id, clicks, last_click_at)
VALUES ('buy-now', 1, NOW())
ON CONFLICT (button_id) DO UPDATE SET
   clicks = button_clicks.clicks + 1,
   last_click_at = NOW();

-- Таймлайн (3 клика подряд):
-- Клик 1: INSERT → {button_id: 'buy-now', clicks: 1}
-- Клик 2: CONFLICT → UPDATE → {clicks: 2}
-- Клик 3: CONFLICT → UPDATE → {clicks: 3}
```
#### 3. WHERE условие — обновлять выборочно
Сценарий: Хочешь обновить только если новые данные "лучше" старых.  
```java
Логика работы:
1. Попытка INSERT
2. Конфликт обнаружен?
   Нет → INSERT выполнен ✓
   Да → переходим к шагу 3
3. WHERE условие истинно?
   Да → UPDATE выполнен ✓
   Нет → UPDATE пропущен, строка НЕ изменилась
```
Пример 1: Рекорды (обновлять только если новый результат лучше)\
```java
-- Таблица рекордов игроков
INSERT INTO high_scores (user_id, score, achieved_at)
VALUES (1, 100, NOW())
ON CONFLICT (user_id) DO UPDATE SET
   score = EXCLUDED.score,
   achieved_at = EXCLUDED.achieved_at
WHERE EXCLUDED.score > high_scores.score;  -- обновить ТОЛЬКО если новый рекорд

-- Сценарий:
-- Игрок 1 уже имеет рекорд: 150 очков
-- Попытка 1: INSERT (user_id=1, score=100)
--   → Конфликт → WHERE 100 > 150? Нет → UPDATE НЕ выполнен, осталось 150 ✓
-- Попытка 2: INSERT (user_id=1, score=200)
--   → Конфликт → WHERE 200 > 150? Да → UPDATE выполнен, стало 200 ✓
```
Ловушка: WHERE не блокирует INSERT
```java
-- ❌ ОШИБКА мышления: "WHERE проверяется всегда"
INSERT INTO users (email, name, age)
VALUES ('new@test.com', 'New User', 15)  -- возраст < 18
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name
WHERE EXCLUDED.age >= 18;  -- думаем, что это защитит от несовершеннолетних

-- Результат: INSERT выполнен! WHERE работает только для UPDATE
-- Новый пользователь 15 лет добавлен в базу ✓

-- ✅ ПРАВИЛЬНО: проверка через CHECK constraint
ALTER TABLE users ADD CONSTRAINT age_check CHECK (age >= 18);
```
#### 4. ON CONSTRAINT — по имени constraint
Когда полезно: У таблицы несколько уникальных индексов, нужно обработать конфликт только одного конкретного.
Реальный кейс: регистрация с выбором метода

Проблема: Пользователь может зарегистрироваться через email, username или телефон. Каждое поле уникально, но конфликт нужно обработать по-разному.

Обычный INSERT при нарушении любого из уникальных ограничений вернёт ошибку, но по её тексту неудобно понимать, какое именно поле уже занято. Чтобы выдать пользователю точное сообщение (email занят / username занят / телефон уже зарегистрирован), удобнее адресовать конкретное ограничение явно через ON CONSTRAINT и по результату определить, была ли вставка успешной.

С использованием ON CONSTRAINT для наглядности:
```java
-- Проверка email через ON CONSTRAINT
INSERT INTO users (email, username, phone, password_hash)
VALUES ('test@test.com', 'testuser', '+1234567890', 'hash123')
ON CONFLICT ON CONSTRAINT users_email_key
DO UPDATE SET email = EXCLUDED.email   -- «пустое» обновление, чтобы строка вернулась
RETURNING (xmax = 0) AS is_new_user;

-- is_new_user = true  → строку вставили, регистрация успешна
-- is_new_user = false → сработал конфликт, email уже занят
```
Две детали, без которых запрос не будет работать так, как задумано.

Почему DO UPDATE, а не DO NOTHING. RETURNING отдаёт только те строки, которые запрос действительно вставил или обновил. При DO NOTHING конфликтная строка не обрабатывается, и результат оказывается пустым — отличить «email занят» от «ничего не произошло» уже нельзя. Поэтому в ветке конфликта делают формальное обновление поля на его же значение: строка попадает в RETURNING, и признак is_new_user вычисляется.

Что такое xmax. Это системный столбец, который есть у каждой строки таблицы: он хранит идентификатор транзакции, удалившей или обновившей версию строки. У только что вставленной строки удалять нечего, поэтому xmax = 0. Если же сработала ветка DO UPDATE, строка обновлена в текущей транзакции, и xmax содержит её номер. Сравнение xmax = 0 и служит признаком «это новая строка, а не конфликт».

Для username и phone запрос строится так же — меняется только имя ограничения в ON CONFLICT ON CONSTRAINT и поле в DO UPDATE SET.

####  RETURNING — вернуть результат

Проблема: После UPSERT не знаешь, что произошло — INSERT или UPDATE? А это важно для логирования, метрик, уведомлений.
```java
-- Базовый RETURNING — вернуть финальное состояние
INSERT INTO users (email, name)
VALUES ('test@test.com', 'John')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name
RETURNING *;

-- Результат:
-- id | email           | name | created_at | updated_at
-- 1  | test@test.com   | John | 2024-...   | 2024-...
```
Определить INSERT vs UPDATE через xmax:
```java
INSERT INTO users (email, name)
VALUES ('test@test.com', 'John')
ON CONFLICT (email) DO UPDATE SET
   name = EXCLUDED.name,
   updated_at = NOW()
RETURNING
   *,
   (xmax = 0) AS inserted,  -- TRUE если INSERT, FALSE если UPDATE
   (xmax::text::int > 0) AS updated;  -- TRUE если UPDATE

-- Первый запуск (INSERT):
-- email         | name | inserted | updated
-- test@test.com | John | true     | false

-- Второй запуск (UPDATE):
-- email         | name | inserted | updated
-- test@test.com | John | false    | true
```
