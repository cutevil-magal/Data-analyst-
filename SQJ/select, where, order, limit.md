# Конспект: SQL — выборка данных (SELECT, WHERE, ORDER BY, LIMIT)
https://sqlbolt.com/lesson/select_queries_review
## 1. Базовый запрос

```sql
SELECT column, another_column
FROM mytable;
```

## 2. Фильтрация строк (`WHERE`)

```sql
SELECT column, another_column
FROM mytable
WHERE condition
  AND/OR another_condition
  AND/OR ...;
```

## 3. Операторы сравнения (числа)

| Оператор | Условие | Пример |
|---|---|---|
| `=`, `!=`, `<`, `<=`, `>`, `>=` | Стандартные числовые сравнения | `col != 4` |
| `BETWEEN … AND …` | Число в диапазоне (включительно) | `col BETWEEN 1.5 AND 10.5` |
| `NOT BETWEEN … AND …` | Число вне диапазона | `col NOT BETWEEN 1 AND 10` |
| `IN (…)` | Число в списке | `col IN (2, 4, 6)` |
| `NOT IN (…)` | Числа нет в списке | `col NOT IN (1, 3, 5)` |

## 4. Операторы сравнения (строки)

| Оператор | Условие | Пример |
|---|---|---|
| `=` | Точное сравнение (регистрозависимое) | `col = "abc"` |
| `!=` / `<>` | Точное неравенство (регистрозависимое) | `col != "abcd"` |
| `LIKE` | Сравнение без учёта регистра | `col LIKE "ABC"` |
| `NOT LIKE` | Неравенство без учёта регистра | `col NOT LIKE "ABCD"` |
| `%` | 0 и более символов (с `LIKE`) | `col LIKE "%AT%"` |
| `_` | Ровно один символ (с `LIKE`) | `col LIKE "AN_"` |
| `IN (…)` | Строка в списке | `col IN ("A", "B", "C")` |
| `NOT IN (…)` | Строки нет в списке | `col NOT IN ("D", "E", "F")` |

## 5. Уникальные значения (`DISTINCT`)

```sql
SELECT DISTINCT column, another_column
FROM mytable
WHERE condition(s);
```

## 6. Сортировка (`ORDER BY`)

```sql
SELECT column, another_column
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC;
```

## 7. Ограничение выборки (`LIMIT` / `OFFSET`)

```sql
SELECT column, another_column
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

---

## Практика (таблица `cities`)
<img width="847" height="323" alt="image" src="https://github.com/user-attachments/assets/102b99ff-9222-412c-a414-b5f69949727d" />

**1. Канадские города и население**
```sql
SELECT city, population
FROM cities
WHERE country = 'Canada';
```

**2. Города США с севера на юг (по убыванию широты)**
```sql
SELECT city
FROM cities
WHERE country = 'United States'
ORDER BY latitude DESC;
```

**3. Города западнее Чикаго (с запада на восток)**
```sql
SELECT city
FROM cities
WHERE longitude < -87.629798
ORDER BY longitude ASC;
```

**4. Два крупнейших города Мексики**
```sql
SELECT city, population
FROM cities
WHERE country = 'Mexico'
ORDER BY population DESC
LIMIT 2;
```

**5. Третий и четвёртый по населению города США**
```sql
SELECT city, population
FROM cities
WHERE country = 'United States'
ORDER BY population DESC
LIMIT 2 OFFSET 2;
```

---

## Ключевые выводы

- `WHERE` фильтрует строки до сортировки/ограничения.
- `LIKE` нечувствителен к регистру; `=` — чувствителен.
- `ORDER BY` по умолчанию — `ASC` (по возрастанию).
- `LIMIT N OFFSET M` — пропустить `M` строк и взять `N`.
- Логические связки: `AND` (строже), `OR` (шире).
- `DISTINCT` убирает дубликаты из выборки.
