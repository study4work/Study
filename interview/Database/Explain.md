### Что показывает EXPLAIN?
План выполнения запроса (без выполнения):   
```java
EXPLAIN SELECT * FROM orders WHERE customer_id = 123;

-- Результат:
-- Seq Scan on orders  (cost=0.00..1250.00 rows=50 width=100)
--   Filter: (customer_id = 123)
```
* cost — оценочная стоимость (startup..total)
* rows — ожидаемое количество строк
* width — ширина строки в байтах

Что значит cost: Это не секунды, а условные единицы. Важно сравнение между планами.  

**Чем EXPLAIN отличается от EXPLAIN ANALYZE?**  
EXPLAIN — только план (быстро, не выполняет запрос) EXPLAIN ANALYZE — план + реальное выполнение

**Важно: ANALYZE реально выполняет запрос! Для DELETE/UPDATE используйте транзакцию:**
```java
BEGIN;
EXPLAIN ANALYZE DELETE FROM orders WHERE id < 100;
ROLLBACK;
```

#### Какие типы сканов существуют?
* Seq Scan -> Полный скан таблицы -> Нет индекса, низкая селективность
* Index Scan -> Поиск по индексу + чтение из таблицы -> Есть индекс, мало строк
* Index Only Scan -> Только индекс (без таблицы) -> 	Все колонки в индексе
* Bitmap Index Scan -> Двухфазный поиск -> Много строк, OR условия

