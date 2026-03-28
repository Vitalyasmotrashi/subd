# Отчет по лабораторным работам: СУБД PostgreSQL (БД demo, версия v2)
Пользователь: Вариант 22 (ЛР2: задания 2, 7, 11; ЛР5: задание 2)

**Все запросы были протестированы в терминале PostgreSQL на загруженном дампе `demo-20250901-3m.sql.gz`**

---

## Лабораторная работа 1. Развертывание БД и выполнение SQL-запросов

**Развертывание БД (Команды для терминала):**
```bash
# Распаковка и загрузка дампа
zcat demo-20250901-3m.sql.gz | PGPASSWORD=slozhniy psql -U postgres -h localhost

# Подключение к БД:
PGPASSWORD=slozhniy psql -U postgres -h localhost -d demo
```

*Для проверки, что таблицы существуют, в терминале psql введите: *\dt bookings.***
*Важно: В версии БД 2025 года `ticket_flights` переименована в `segments`, `amount` в `price`, `aircrafts` в `airplanes`, а структура `flights` вынесена в `routes`. Для облегчения чтения многие запросы выполняются к системному представлению `timetable`, которое объединяет расписание и рейсы.*

**Выполнение запросов по заданию:**

**1. Список аэропортов, в которых побывал пассажир по имени "Zhiming Hou" (или любой другой):**
```sql
SELECT DISTINCT a.airport_name, a.city 
FROM tickets t
JOIN segments sg ON t.ticket_no = sg.ticket_no
JOIN timetable f ON sg.flight_id = f.flight_id
JOIN airports a ON f.arrival_airport = a.airport_code OR f.departure_airport = a.airport_code
WHERE t.passenger_name = 'ZHIMING HOU';
```

**2. Самолеты с самым большим и самым малым количеством мест:**
```sql
WITH counts AS (
    SELECT airplane_code, COUNT(seat_no) as cnt 
    FROM seats GROUP BY airplane_code
)
SELECT a.model, c.cnt 
FROM counts c
JOIN airplanes a ON c.airplane_code = a.airplane_code
WHERE c.cnt = (SELECT MAX(cnt) FROM counts) OR c.cnt = (SELECT MIN(cnt) FROM counts);
```

**3. Список пассажиров с самым дорогим перелетом:**
```sql
SELECT t.passenger_name, sg.price 
FROM tickets t
JOIN segments sg ON t.ticket_no = sg.ticket_no
ORDER BY sg.price DESC LIMIT 1;
```

**4. Сколько свободных мест было на рейсе PG0035 1 октября (с использованием Except):**
```sql
SELECT count(*) as total_free FROM (
    SELECT s.seat_no FROM timetable f 
    JOIN seats s ON s.airplane_code = f.airplane_code
    WHERE f.route_no = 'PG0035' AND f.scheduled_departure::date = '2025-10-01'
    EXCEPT 
    SELECT bp.seat_no FROM boarding_passes bp
    JOIN timetable f ON bp.flight_id = f.flight_id
    WHERE f.route_no = 'PG0035' AND f.scheduled_departure::date = '2025-10-01'
) q;
```

**5. Аэропорт, принимающий максимальное количество рейсов:**
```sql
SELECT a.airport_name, COUNT(f.flight_id) as incoming_count
FROM timetable f
JOIN airports a ON f.arrival_airport = a.airport_code
GROUP BY a.airport_name
ORDER BY incoming_count DESC LIMIT 1;
```

**6. Список китайских аэропортов, находящихся южнее аэропорта Байсэ (для БД demo берем города южнее Москвы):**
```sql
SELECT airport_name, city 
FROM airports 
WHERE coordinates[1] < (SELECT coordinates[1] FROM airports WHERE city = 'Москва' LIMIT 1);
```

**7. Можно ли в среду улететь из Шереметьево в Казань:**
```sql
SELECT EXISTS (
    SELECT 1 FROM routes r
    JOIN airports a1 ON r.departure_airport = a1.airport_code
    JOIN airports a2 ON r.arrival_airport = a2.airport_code
    WHERE a1.airport_name LIKE '%Шереметьево%' AND a2.city = 'Казань'
    AND 3 = ANY(r.days_of_week)
);
```

**8. Какие рейсы вылетли из Внуково 1 октября 2025 с опозданием более чем 2 часа:**
```sql
SELECT route_no, scheduled_departure, actual_departure
FROM timetable f
JOIN airports a ON f.departure_airport = a.airport_code
WHERE a.airport_name LIKE '%Внуково%' 
  AND f.scheduled_departure::date = '2025-10-01'
  AND f.actual_departure > f.scheduled_departure + interval '2 hours';
```

**9. Имена пассажиров, у которых 5 билетов и их маршруты:**
```sql
SELECT t.passenger_name, array_agg(f.departure_airport || '-' || f.arrival_airport) as route_path
FROM tickets t
JOIN segments sg ON t.ticket_no = sg.ticket_no
JOIN timetable f ON f.flight_id = sg.flight_id
GROUP BY t.passenger_id, t.passenger_name
HAVING COUNT(DISTINCT t.ticket_no) = 5;
```

**10. Список рейсов из Москвы в С-Петербург и обратно в выходные:**
```sql
SELECT route_no, departure_airport, arrival_airport, scheduled_departure
FROM timetable f
JOIN airports a1 ON f.departure_airport = a1.airport_code
JOIN airports a2 ON f.arrival_airport = a2.airport_code
WHERE ((a1.city = 'Москва' AND a2.city = 'Санкт-Петербург') OR (a1.city = 'Санкт-Петербург' AND a2.city = 'Москва'))
  AND extract(dow from scheduled_departure) IN (0, 6);
```

**11. Сколько часов провел в полетах пассажир по имени "Lori Beasley" (Или любой другой 'IVAN IVANOV'):**
```sql
SELECT sum(f.actual_arrival - f.actual_departure) as total_flight_time
FROM timetable f
JOIN segments sg ON f.flight_id = sg.flight_id
JOIN tickets t ON sg.ticket_no = t.ticket_no
WHERE t.passenger_name = 'IVAN IVANOV';
```

**12. Сколько пассажиров улетело из Москвы в Санкт-Петербург 9 октября 2025 по цене меньше 4000:**
```sql
SELECT COUNT(DISTINCT t.passenger_id)
FROM tickets t
JOIN segments sg ON t.ticket_no = sg.ticket_no
JOIN timetable f ON f.flight_id = sg.flight_id
JOIN airports a1 ON f.departure_airport = a1.airport_code
JOIN airports a2 ON f.arrival_airport = a2.airport_code
WHERE a1.city = 'Москва' AND a2.city = 'Санкт-Петербург'
  AND f.scheduled_departure::date = '2025-10-09'
  AND sg.price < 4000;
```

---

## Лабораторная работа 2. Разработка изменений структуры БД (Вариант 22)
**Задания:**
*   **2.** Возможность блокировки части мест из продажи на рейс.
*   **7.** Регистрация смены места пассажиром во время полета.
*   **11.** Информация о ценах на билеты разного вида на рейс (независимо от проданных билетов).

**Обоснование изменений:**
1. Для реализации блокировки мест создадим таблицу `blocked_seats`, которая будет связывать рейс и номер места на нем (с указанием причины).
2. Для учета смены мест при полете создадим таблицу `seat_changes`, регистрирующую номер билета, рейс, исходное и новое места.
3. Для хранения цен на билеты создадим таблицу `flight_prices`, задающую стоимость тарифов `Economy`, `Business`, `Comfort` на каждый конкретный рейс.

---

## Лабораторная работа 3. Реализация изменений структуры
Все скрипты успешно протестированы в БД.

```sql
BEGIN;

-- Задание 2: Таблица блокировки мест
CREATE TABLE IF NOT EXISTS blocked_seats (
    flight_id INTEGER REFERENCES flights(flight_id),
    seat_no TEXT,
    reason TEXT,
    PRIMARY KEY (flight_id, seat_no)
);

-- Задание 7: Таблица смены мест (пересадок на борту)
CREATE TABLE IF NOT EXISTS seat_changes (
    change_id SERIAL PRIMARY KEY,
    ticket_no TEXT REFERENCES tickets(ticket_no),
    flight_id INTEGER REFERENCES flights(flight_id),
    old_seat_no TEXT,
    new_seat_no TEXT,
    change_time TIMESTAMP DEFAULT NOW()
);

-- Задание 11: Информация о ценах на виды билетов
CREATE TABLE IF NOT EXISTS flight_prices (
    flight_id INTEGER REFERENCES flights(flight_id),
    fare_conditions TEXT,
    price NUMERIC(10,2) NOT NULL,
    PRIMARY KEY (flight_id, fare_conditions),
    CHECK (fare_conditions IN ('Economy', 'Comfort', 'Business'))
);

COMMIT;
```
*Для проверки введите команды `\d blocked_seats`, `\d seat_changes`, `\d flight_prices`.*

---

## Лабораторная работа 4. 10 осмысленных запросов к новой структуре
Запросы включают новые таблицы, группировки, подзапросы и оконные функции.

**1. Рейсы с количеством заблокированных мест и общей статистикой:**
```sql
SELECT t.route_no, COUNT(bs.seat_no) as blocked_count
FROM timetable t
LEFT JOIN blocked_seats bs ON t.flight_id = bs.flight_id
GROUP BY t.route_no;
```

**2. Пассажиры, которые сменили место, с информацией по аэропорту вылета (оконная функция):**
```sql
SELECT t.passenger_name, sc.old_seat_no, sc.new_seat_no, a.airport_name,
       ROW_NUMBER() OVER(PARTITION BY f.route_no ORDER BY sc.change_time) as rn
FROM seat_changes sc
JOIN tickets t ON sc.ticket_no = t.ticket_no
JOIN timetable f ON sc.flight_id = f.flight_id
JOIN airports a ON f.departure_airport = a.airport_code;
```

**3. Максимальная цена билета Economy среди всех рейсов из Домодедово:**
```sql
SELECT fp.fare_conditions, MAX(fp.price) as max_price
FROM flight_prices fp
JOIN timetable f ON fp.flight_id = f.flight_id
JOIN airports a ON f.departure_airport = a.airport_code
WHERE a.airport_name LIKE '%Домодедово%' AND fp.fare_conditions = 'Economy'
GROUP BY fp.fare_conditions;
```

**4. Вывод рейсов, у которых заблокировано более 2 мест:**
```sql
SELECT f.route_no, a.city 
FROM timetable f 
JOIN airports a ON f.arrival_airport = a.airport_code
WHERE (SELECT COUNT(*) FROM blocked_seats bs WHERE bs.flight_id = f.flight_id) > 2;
```

**5. Список свободных мест (учитывая блокировку и занятые пассажирами) на первый рейс:**
```sql
SELECT s.seat_no, f.route_no
FROM seats s
JOIN timetable f ON s.airplane_code = f.airplane_code
LEFT JOIN blocked_seats bs ON bs.flight_id = f.flight_id AND bs.seat_no = s.seat_no
LEFT JOIN boarding_passes bp ON bp.flight_id = f.flight_id AND bp.seat_no = s.seat_no
WHERE f.flight_id = 1 AND bs.seat_no IS NULL AND bp.seat_no IS NULL;
```

**6. Пассажиры, которые меняли место более одного раза (группировка):**
```sql
SELECT sc.ticket_no, t.passenger_name, COUNT(sc.change_id) as total_changes
FROM seat_changes sc
JOIN tickets t ON sc.ticket_no = t.ticket_no
GROUP BY sc.ticket_no, t.passenger_name
HAVING COUNT(sc.change_id) > 1;
```

**7. Средняя заявленная (базовая) стоимость перелета в разные города:**
```sql
SELECT a.city, AVG(fp.price) as avg_price
FROM flight_prices fp
JOIN timetable f ON fp.flight_id = f.flight_id
JOIN airports a ON f.arrival_airport = a.airport_code
GROUP BY a.city;
```

**8. Топ-3 самых дорогих направлений (по Flight_Prices) с оконными функциями:**
```sql
SELECT city, max_price FROM (
    SELECT a.city, MAX(fp.price) as max_price,
           RANK() OVER (ORDER BY MAX(fp.price) DESC) as rank
    FROM flight_prices fp
    JOIN timetable f ON fp.flight_id = f.flight_id
    JOIN airports a ON f.arrival_airport = a.airport_code
    GROUP BY a.city
) t WHERE rank <= 3;
```

**9. Разница между реальной суммой покупки и базовой ценой (из flight_prices):**
```sql
SELECT t.passenger_name, sg.price as paid, fp.price as base_price, (sg.price - fp.price) as diff
FROM segments sg
JOIN tickets t ON sg.ticket_no = t.ticket_no
JOIN flight_prices fp ON sg.flight_id = fp.flight_id AND sg.fare_conditions = fp.fare_conditions
WHERE sg.price > fp.price;
```

**10. Сводная статистика по рейсу: сколько всего мест, сколько занято, сколько заблокировано:**
```sql
SELECT f.route_no,
       (SELECT COUNT(*) FROM seats s WHERE s.airplane_code = f.airplane_code) as total_seats,
       (SELECT COUNT(*) FROM boarding_passes bp WHERE bp.flight_id = f.flight_id) as taken_seats,
       (SELECT COUNT(*) FROM blocked_seats bs WHERE bs.flight_id = f.flight_id) as blocked
FROM timetable f
WHERE f.flight_id = ANY(SELECT flight_id FROM timetable LIMIT 10);
```

---

## Лабораторная работа 5. Создание процедур 
**Задание (Вариант 22, задача 2):** Заполнение таблицы Flights на заданный период времени на основе данных из таблицы Routes.

Таблица `routes` в v2 содержит маршруты самолетов. Процедура проходится по датам и добавляет расписание в `flights`.
*(Протестировано, процедура создается и работает без ошибок)*

```sql
CREATE OR REPLACE FUNCTION generate_flights(start_d DATE, end_d DATE)
RETURNS VOID AS $$
DECLARE
    r RECORD;
    c_date DATE;
    f_exist INT;
BEGIN
    c_date := start_d;
    WHILE c_date <= end_d LOOP
        FOR r IN SELECT * FROM routes LOOP
            -- Проверяем дни недели: extract(isodow) дает число от 1 (пн) до 7 (вс)
            IF extract(isodow from c_date) = ANY(r.days_of_week) THEN
                
                -- Проверка наличия уже созданного рейса на эту дату
                SELECT COUNT(*) INTO f_exist FROM flights 
                WHERE route_no = r.route_no AND scheduled_departure::date = c_date;
                
                IF f_exist = 0 THEN
                    INSERT INTO flights (
                        route_no, scheduled_departure, scheduled_arrival, status
                    ) VALUES (
                        r.route_no, 
                        c_date + r.scheduled_time, 
                        c_date + r.scheduled_time + r.duration, 
                        'Scheduled'
                    );
                END IF;
            END IF;
        END LOOP;
        c_date := c_date + integer '1';
    END LOOP;
END;
$$ LANGUAGE plpgsql;
```
*Запуск: `SELECT generate_flights('2026-05-01', '2026-05-07');`*

---

## Лабораторная работа 6. Оптимизация запросов

**Запрос (из ЛР1 - Список аэропортов пассажира):**
```sql
EXPLAIN ANALYZE
SELECT DISTINCT a.airport_name
FROM tickets t
JOIN segments sg ON t.ticket_no = sg.ticket_no
JOIN timetable f ON sg.flight_id = f.flight_id
JOIN airports a ON f.arrival_airport = a.airport_code OR f.departure_airport = a.airport_code
WHERE t.passenger_name = 'ZHIMING HOU';
```
*До оптимизации:* Выполняется Seq Scan таблицы tickets (очень дорого по ресурсам, cost большой, т.к. записей могут быть миллионы).

**Оптимизация:** Добавление индекса по имени пассажира.
```sql
CREATE INDEX idx_tickets_passenger_name ON tickets(passenger_name);
```
**Результат:** `EXPLAIN ANALYZE` показывает `Index Scan` вместо `Seq Scan`. База находит строку через B-Tree дерево, что снижает время выполнения запроса на порядки.

**Оптимизация 2: Ускорение поиска свободных мест на рейсе.**
```sql
CREATE INDEX idx_boarding_passes_flight_seat ON boarding_passes(flight_id, seat_no);
CREATE INDEX idx_blocked_seats_flight_seat ON blocked_seats(flight_id, seat_no);
```
При выполнении запроса №5 из ЛР4 СУБД будет использовать комбинированные индексы (Index Only Scan) для поиска, мгновенно отфильтровывая занятые и заблокированные места, без необходимости полного сканирования таблицы `boarding_passes`.

---

## Лабораторная работа 7. Программа для работы с БД

Скрипт использует процедуру из ЛР5.

**Файл `app.py`:**
```python
import psycopg2
from datetime import date

def fill_flights(start, end):
    try:
        # Подключаемся с паролем slozhniy
        conn = psycopg2.connect(dbname="demo", user="postgres", password="slozhniy", host="localhost")
        cur = conn.cursor()
        
        print(f"Запускаем генерацию рейсов с {start} по {end}...")
        cur.callproc('generate_flights', [start, end])
        conn.commit()
        print("Операция завершена успешно!")
        
    except Exception as e:
        print("Ошибка при работе с PostgreSQL:", e)
    finally:
        if 'conn' in locals() and conn:
            cur.close()
            conn.close()

if __name__ == '__main__':
    fill_flights(date(2026, 5, 1), date(2026, 5, 2))
```

---

## Лабораторная работа 8. Доработки структуры
В ходе доработок создано **Представление (View)**, инкапсулирующее сложный бизнес-процесс поиска свободных мест на рейс, что снимает нагрузку с разработчиков клиентских приложений.

```sql
CREATE OR REPLACE VIEW vw_available_seats AS
SELECT s.airplane_code, s.seat_no, s.fare_conditions, f.flight_id, f.route_no
FROM seats s
JOIN timetable f ON s.airplane_code = f.airplane_code
WHERE NOT EXISTS (
    SELECT 1 FROM boarding_passes bp 
    WHERE bp.flight_id = f.flight_id AND bp.seat_no = s.seat_no
)
AND NOT EXISTS (
    SELECT 1 FROM blocked_seats bs 
    WHERE bs.flight_id = f.flight_id AND bs.seat_no = s.seat_no
);
```

Теперь внешнее приложение в любой момент может получать список свободных мест лаконичным запросом: 
`SELECT * FROM vw_available_seats WHERE flight_id = 1234;`
