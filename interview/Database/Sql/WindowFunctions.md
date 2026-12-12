#### Оконные функции 
— вычисления над группой строк, но без схлопывания результата (в отличие от GROUP BY).

Анатомия оконной функции:  
```java
функция() OVER (
   PARTITION BY колонка    -- разбить на группы (опционально)
   ORDER BY колонка        -- сортировать внутри группы (опционально)
   ROWS/RANGE ...          -- определить рамку окна (опционально)
)
```
Пример
```java
SELECT
   name,
   department,
   salary,

   -- 1. Средняя зарплата по отделу (для каждой строки своя группа):
   AVG(salary) OVER (PARTITION BY department) AS dept_avg,

   -- 2. Отклонение от средней:
   salary - AVG(salary) OVER (PARTITION BY department) AS diff_from_avg,

   -- 3. Ранг внутри отдела (1 = самая высокая зарплата):
   RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rank_in_dept,

   -- 4. Средняя по компании (без PARTITION — окно = вся таблица):
   AVG(salary) OVER () AS company_avg

FROM employees;

-- Результат:
-- name   | dept  | salary | dept_avg | diff  | rank | company_avg
-- Alice  | IT    | 120000 | 100000   | 20000 | 1    | 90000
-- Bob    | IT    | 80000  | 100000   |-20000 | 2    | 90000
-- Charlie| Sales | 90000  | 80000    | 10000 | 1    | 90000
-- Diana  | Sales | 70000  | 80000    |-10000 | 2    | 90000
```

Типы оконных функций:
1. Агрегатные (работают над группой):
```java
SUM()    OVER (...)   -- сумма
AVG()    OVER (...)   -- среднее
COUNT()  OVER (...)   -- количество
MIN()    OVER (...)   -- минимум
MAX()    OVER (...)   -- максимум
```
2. Ранжирующие (присваивают номера):  
```java
ROW_NUMBER() OVER (ORDER BY ...)  -- уникальные номера
RANK()       OVER (ORDER BY ...)  -- с пропусками при равенстве
DENSE_RANK() OVER (ORDER BY ...)  -- без пропусков
NTILE(n)     OVER (ORDER BY ...)  -- разбить на N групп
```
3. Смещения (доступ к соседним строкам):
```java
LAG(col, n)  OVER (ORDER BY ...)  -- значение n строк назад
LEAD(col, n) OVER (ORDER BY ...)  -- значение n строк вперёд
FIRST_VALUE(col) OVER (...)       -- первое значение в окне
LAST_VALUE(col)  OVER (...)       -- последнее значение в окне
```

## Что такое PARTITION BY?
Разбивает данные на группы (окна). Оконная функция применяется отдельно к каждой группе:
```java
SELECT
   name,
   department,
   salary,
   ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rank_in_dept
FROM employees;
-- Нумерация начинается заново для каждого department
```

## Что такое именованное окно (WINDOW)?
Конструкция WINDOW позволяет вынести определение окна в отдельное имя и переиспользовать его в нескольких оконных функциях. Это уменьшает дублирование кода.
```java
-- Без WINDOW (дублирование):
SELECT
    customer_id,
    order_date,
    amount,
    LAG(amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS prev_amount,
    LEAD(amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS next_amount,
    SUM(amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS running_total
FROM orders;

-- С WINDOW (чище):
SELECT
    customer_id,
    order_date,
    amount,
    LAG(amount) OVER w AS prev_amount,
    LEAD(amount) OVER w AS next_amount,
    SUM(amount) OVER w AS running_total
FROM orders
WINDOW w AS (PARTITION BY customer_id ORDER BY order_date);
```