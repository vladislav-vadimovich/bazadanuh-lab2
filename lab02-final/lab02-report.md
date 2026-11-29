Лабораторна робота 2. Створення складних SQL запитів

Загальна інформація

Здобувач освіти: Дроздов Владислав Вадимович
Група: 33
Обраний рівень складності: 2

Виконання завдань

Рівень 1

1. З'єднання таблиць

Завдання 1.1: INNER JOIN - список товарів з категоріями та постачальниками

-- З'єднуємо товари з категоріями та постачальниками, залишаємо лише товари, що мають обидва зв'язки
SELECT p.product_name, c.category_name, s.company_name, p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY c.category_name, p.product_name;

Результат виконання:

![1.1](images/1-1.png)

Пояснення: запит з'єднує три таблиці: products (товари), categories (за category_id) та suppliers (за supplier_id). INNER JOIN повертає лише ті товари, для яких є і категорія, і постачальник. Виведено 25 товарів, тобто всі товари мають обидва зв'язки.

Завдання 1.2: LEFT JOIN - клієнти з кількістю замовлень

-- LEFT JOIN залишає всіх клієнтів, навіть тих, хто не має замовлень (для них order_count = 0)
SELECT c.contact_name, c.customer_type, r.region_name,
       COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id = r.region_id
GROUP BY c.customer_id, c.contact_name, c.customer_type, r.region_name
ORDER BY order_count DESC;

Результат виконання:

![1.2](images/1-2.png)

Пояснення: INNER JOIN залишив би лише клієнтів, які мають замовлення, а LEFT JOIN завжди зберігає всі рядки лівої таблиці (customers), а для відсутніх замовлень ставить NULL (COUNT дає 0). У нашій базі виведено 15 клієнтів: Петров Іван має 3 замовлення, решта по 2. Клієнтів без замовлень немає, тому тут результат збігся б із INNER JOIN, але LEFT JOIN гарантує, що новий клієнт без замовлень не зникне зі звіту.

Завдання 1.3: Множинне з'єднання - детальна інформація про замовлення

-- Замовлення -> клієнти -> позиції -> товари -> категорії -> постачальники
SELECT o.order_id, o.order_date, cu.contact_name AS customer,
       p.product_name, c.category_name, s.company_name AS supplier,
       oi.quantity, oi.unit_price,
       oi.quantity * oi.unit_price * (1 - oi.discount) AS line_total
FROM orders o
JOIN customers cu   ON o.customer_id = cu.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p     ON oi.product_id = p.product_id
JOIN categories c   ON p.category_id = c.category_id
JOIN suppliers s    ON p.supplier_id = s.supplier_id
ORDER BY o.order_date, o.order_id;

Результат виконання (47 рядків, наведено початок і кінець таблиці):

![1.3 початок](images/1-3a.png)

![1.3 кінець](images/1-3b.png)

Аналіз складності: висока, 6 таблиць і 5 з'єднань. Послідовність така: orders (початкова таблиця) -> customers (хто замовив) -> order_items (що в замовленні) -> products (назва товару) -> categories (категорія) -> suppliers (постачальник). Кожне з'єднання йде по зв'язку первинного й зовнішнього ключа, тому кількість рядків дорівнює кількості позицій у замовленнях (47). Для прискорення потрібні індекси на order_items(order_id), order_items(product_id) та orders(customer_id).

2. Агрегатні функції

Завдання 2.1: Статистика товарів за категоріями

-- COUNT, AVG, MIN, MAX по категоріях; LEFT JOIN залишає навіть порожні категорії
SELECT c.category_name,
       COUNT(p.product_id) AS product_count,
       AVG(p.unit_price) AS avg_price,
       MIN(p.unit_price) AS min_price,
       MAX(p.unit_price) AS max_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY product_count DESC;

Результат виконання:

![2.1](images/2-1.png)

Пояснення: виведено 10 категорій. Найбільше товарів у категоріях «Ноутбуки та комп'ютери» і «Смартфони та телефони» (по 5). Три категорії (Спортивні технології, Фото та відео, Розумний дім) не мають товарів, тому там product_count = 0, а ціни NULL.

Завдання 2.2: Продажі за регіонами з використанням HAVING

-- Сума продажів з урахуванням знижки; HAVING залишає лише регіони із сумою понад 50000
SELECT r.region_name,
       COUNT(DISTINCT o.order_id) AS orders_count,
       SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) AS total_sales
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN customers cu   ON o.customer_id = cu.customer_id
JOIN regions r      ON cu.region_id = r.region_id
GROUP BY r.region_id, r.region_name
HAVING SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) > 50000
ORDER BY total_sales DESC;

Результат виконання:

![2.2](images/2-2.png)

Пояснення: WHERE не можна використати для фільтрації за SUM, бо він виконується до групування. HAVING працює після GROUP BY і відсікає регіони із сумою не більше 50000. У результаті 5 регіонів; найбільші продажі у Дніпропетровській області (894191.64) та м. Києві (889560.66).

Завдання 2.3: Постачальники з кількістю товарів більше 2

-- HAVING фільтрує групи після підрахунку товарів
SELECT s.company_name, COUNT(p.product_id) AS product_count
FROM suppliers s
JOIN products p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name
HAVING COUNT(p.product_id) > 2
ORDER BY product_count DESC;

Результат виконання:

![2.3](images/2-3.png)

Пояснення: знайдено 4 постачальники, що мають понад 2 товари; найбільше у ТОВ «Електроніка Плюс» (6 товарів).

3. Базові підзапити

Завдання 3.1: Товари з ціною вище середньої по категорії

-- Корельований підзапит рахує середню ціну категорії поточного товару
SELECT p.product_name, p.unit_price, c.category_name
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
)
ORDER BY c.category_name, p.unit_price DESC;

Результат виконання:

![3.1](images/3-1.png)

Пояснення: підзапит посилається на p.category_id із зовнішнього запиту, тому виконується для кожного товару окремо (корельований). Знайдено 14 товарів, дорожчих за середню ціну своєї категорії. Складність середня; для прискорення можна додати індекс на products(category_id, unit_price) або замінити підзапит віконною функцією AVG() OVER (PARTITION BY category_id).

Завдання 3.2: Клієнти з замовленнями у 2024 році

-- Підзапит з IN повертає список customer_id, що мали замовлення у 2024 році
SELECT customer_id, contact_name
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01'
);

Результат виконання:

![3.2](images/3-2.png)

Пояснення: підзапит некорельований і виконується один раз, а зовнішній запит перевіряє входження customer_id у цей список. Усі 15 клієнтів мали замовлення у 2024 році. Діапазон дат використано замість функції YEAR(), щоб запит міг використати індекс.

Завдання 3.3: Товари з загальною кількістю продажів

-- Скалярний підзапит у SELECT додає обчислюване поле для кожного товару
SELECT p.product_name, p.unit_price,
       (SELECT COALESCE(SUM(oi.quantity), 0)
        FROM order_items oi
        WHERE oi.product_id = p.product_id) AS total_sold
FROM products p
ORDER BY total_sold DESC;

Результат виконання:

![3.3](images/3-3.png)

Пояснення: для кожного з 25 товарів підзапит підсумовує продану кількість. COALESCE замінює NULL на 0 для товарів без продажів. Найбільше продано iPad Air M2 (19 одиниць) та MacBook Air M2 (15 одиниць).

Завдання 3.4 (додатково, вимога методички про IN та EXISTS): клієнти із замовленнями у 2024 році через EXISTS

-- EXISTS перевіряє наявність хоча б одного замовлення і зупиняється на першому знайденому
SELECT c.customer_id, c.contact_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
      AND o.order_date >= '2024-01-01' AND o.order_date < '2025-01-01'
);

Результат виконання:

![3.4](images/3-4.png)

Пояснення: результат збігається з варіантом через IN (15 клієнтів). EXISTS зазвичай ефективніший для великих підзапитів, бо не будує повний список значень.

Рівень 2

4. Складні з'єднання

Завдання 4.1: RIGHT JOIN - аналіз категорій та товарів

-- RIGHT JOIN залишає всі категорії, навіть без товарів
SELECT c.category_name,
       COUNT(p.product_id) AS products_count,
       COALESCE(AVG(p.unit_price), 0) AS avg_price
FROM products p
RIGHT JOIN categories c ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY products_count DESC;

Результат виконання:

![4.1](images/4-1.png)

Пояснення: RIGHT JOIN зберігає всі рядки правої таблиці (categories). Три категорії без товарів мають products_count = 0, а середня ціна замінена на 0 через COALESCE. RIGHT JOIN зазвичай переписують як LEFT JOIN із зміною порядку таблиць.

Завдання 4.2: Self-join - співробітники та керівники

-- Таблиця employees з'єднується сама з собою за полем reports_to
SELECT e1.first_name || ' ' || e1.last_name AS employee,
       e1.title AS employee_title,
       e2.first_name || ' ' || e2.last_name AS manager,
       e2.title AS manager_title
FROM employees e1
LEFT JOIN employees e2 ON e1.reports_to = e2.employee_id
ORDER BY e2.last_name, e1.last_name;

Результат виконання:

![4.2](images/4-2.png)

Пояснення: e1 це співробітник, e2 це його керівник (поле reports_to посилається на employee_id тієї самої таблиці). LEFT JOIN потрібен, щоб не втратити генерального директора Олександра Петренка, у якого керівника немає (NULL). Виведено 8 співробітників.

Завдання 4.3 (додатково): FULL OUTER JOIN - усі категорії та всі товари

-- FULL OUTER JOIN показує і категорії без товарів, і товари без категорії
SELECT c.category_name, p.product_name
FROM categories c
FULL OUTER JOIN products p ON c.category_id = p.category_id
ORDER BY c.category_name, p.product_name;

Результат виконання:

![4.3](images/4-3.png)

Пояснення: виведено 28 рядків (25 товарів і 3 категорії без товарів). NULL у стовпці product_name означає категорію без товарів, наприклад «Розумний дім». Товарів без категорії немає.

Завдання 4.4 (додатково): умовне з'єднання - кількість доставлених замовлень кожного клієнта

-- Додаткова умова в ON відфільтровує замовлення до з'єднання, тому клієнти без доставлених замовлень не зникають
SELECT c.contact_name,
       COUNT(o.order_id) AS delivered_orders
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
                  AND o.order_status = 'delivered'
GROUP BY c.customer_id, c.contact_name
ORDER BY delivered_orders DESC;

Результат виконання:

![4.4](images/4-4.png)

Пояснення: 11 клієнтів мають по 2 доставлені замовлення, 4 клієнти по одному (загалом доставлено 26 замовлень). Якби умову order_status = 'delivered' поставити у WHERE, клієнти без доставлених замовлень зникли б із результату.

5. Віконні функції

Завдання 5.1: Ранжування товарів за ціною в категоріях

-- RANK має пропуски при однакових значеннях, DENSE_RANK без пропусків, ROW_NUMBER завжди унікальний
SELECT p.product_name,
       c.category_name,
       p.unit_price,
       RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_rank,
       DENSE_RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_dense_rank,
       ROW_NUMBER() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS row_num
FROM products p
JOIN categories c ON p.category_id = c.category_id
ORDER BY c.category_name, p.unit_price DESC;

Результат виконання:

![5.1](images/5-1.png)

Пояснення: PARTITION BY розбиває товари на групи за категорією, ранжування виконується всередині кожної групи. Оскільки однакових цін у межах категорії немає, три функції дають однакові числа. Різниця проявилася б при однакових цінах: для 1000, 800, 800, 600 RANK дає 1, 2, 2, 4, DENSE_RANK дає 1, 2, 2, 3, а ROW_NUMBER дає 1, 2, 3, 4.

Завдання 5.2: Порівняння замовлень з попередніми датами

-- PARTITION BY customer_id: порівняння відбувається лише в межах замовлень одного клієнта
SELECT customer_id, order_id, order_date, freight,
       LAG(order_date)  OVER (PARTITION BY customer_id ORDER BY order_date) AS prev_order_date,
       LEAD(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS next_order_date,
       order_date - LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS days_since_prev,
       freight - LAG(freight) OVER (PARTITION BY customer_id ORDER BY order_date) AS freight_change
FROM orders
ORDER BY customer_id, order_date;

Результат виконання:

![5.2](images/5-2.png)

Пояснення: LAG бере значення з попереднього рядка в межах клієнта, LEAD з наступного. Для першого замовлення клієнта prev_order_date і freight_change дорівнюють NULL, для останнього next_order_date NULL. Наприклад, у клієнта 1 між першим (15.01) і другим (01.05) замовленням минуло 107 днів.

Завдання 5.3 (додатково): аналіз у розрізі категорій з PARTITION BY

-- На відміну від GROUP BY, усі товари зберігаються, а до кожного додається статистика його категорії
SELECT p.product_name,
       c.category_name,
       p.unit_price,
       ROUND(AVG(p.unit_price) OVER (PARTITION BY c.category_name), 2) AS category_avg,
       ROUND(p.unit_price - AVG(p.unit_price) OVER (PARTITION BY c.category_name), 2) AS diff_from_avg,
       ROUND(p.unit_price * 100.0 / SUM(p.unit_price) OVER (PARTITION BY c.category_name), 1) AS percent_of_category
FROM products p
JOIN categories c ON p.category_id = c.category_id
ORDER BY c.category_name, p.unit_price DESC;

Результат виконання:

![5.3](images/5-3.png)

Пояснення: до кожного з 25 товарів додано середню ціну його категорії, відхилення від неї та частку в сумі цін категорії. На відміну від GROUP BY, рядки не згортаються.

Аналіз продуктивності

Дослідження планів виконання

Найповільніший (найскладніший) запит: множинне з'єднання з завдання 1.3 (6 таблиць, 5 з'єднань, 47 рядків у результаті).

EXPLAIN (ANALYZE, BUFFERS)
SELECT o.order_id, o.order_date, cu.contact_name, p.product_name, c.category_name, s.company_name,
       oi.quantity * oi.unit_price * (1 - oi.discount) AS line_total
FROM orders o
JOIN customers cu   ON o.customer_id = cu.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p     ON oi.product_id = p.product_id
JOIN categories c   ON p.category_id = c.category_id
JOIN suppliers s    ON p.supplier_id = s.supplier_id;

План виконання (EXPLAIN ANALYZE) до створення індексів:

![План до індексів](images/explain.png)

План складається з Seq Scan по таблицях order_items (47 рядків), orders (31), customers (15) та Hash Join для їх об'єднання. Planning Time = 2.434 ms, Execution Time = 0.547 ms.

План виконання після створення індексів:

![План після індексів](images/explain2.png)

Planning Time = 2.024 ms, Execution Time = 0.450 ms. План не змінився: PostgreSQL і далі використовує Seq Scan і Hash Join, бо таблиці дуже малі, і повне сканування для нього швидше за звернення до індексу. Різниця в часі незначна і частково пояснюється похибкою вимірювання.

Запропоновані оптимізації:
1. Створити індекси на зовнішні ключі, що використовуються в з'єднаннях: order_items(order_id), order_items(product_id), orders(customer_id), products(category_id).
2. Вибирати лише потрібні стовпці й обмежувати вибірку умовою WHERE за датою або статусом якомога раніше, щоб зменшити кількість рядків, які об'єднуються.
3. Для звіту, що виконується часто, створити матеріалізоване представлення, щоб не повторювати важке з'єднання щоразу.

Створені індекси

Індекс 1:

CREATE INDEX idx_order_items_order ON order_items(order_id);

Обґрунтування: order_id є зовнішнім ключем для з'єднання orders з order_items, і саме ця таблиця найбільша (47 рядків). Індекс дозволяє швидко знаходити позиції замовлення, коли таблиця зросте.

Індекс 2:

CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date);

Обґрунтування: складений індекс прискорює з'єднання orders з customers та фільтрацію й сортування за датою для окремого клієнта (запити 3.2, 3.4, 5.2). Порядок стовпців важливий: індекс працює для customer_id та для пари customer_id + order_date.

Також створено індекси idx_order_items_product (order_items(product_id)) та idx_products_category_price (products(category_id, unit_price)) для з'єднань з товарами та підзапитів за категорією.

Порівняльний аналіз

Ефективність різних підходів

Завдання: знайти топ-5 найдорожчих товарів у кожній категорії

Підхід 1: Віконні функції

EXPLAIN (ANALYZE)
SELECT product_name, category_name, unit_price
FROM (
    SELECT p.product_name, c.category_name, p.unit_price,
           ROW_NUMBER() OVER (PARTITION BY p.category_id ORDER BY p.unit_price DESC) AS rn
    FROM products p
    JOIN categories c ON p.category_id = c.category_id
) t
WHERE rn <= 5
ORDER BY category_name, unit_price DESC;

Підхід 2: Корельований підзапит

EXPLAIN (ANALYZE)
SELECT p.product_name, c.category_name, p.unit_price
FROM products p
JOIN categories c ON p.category_id = c.category_id
WHERE (
    SELECT COUNT(*)
    FROM products p2
    WHERE p2.category_id = p.category_id
      AND p2.unit_price > p.unit_price
) < 5
ORDER BY c.category_name, p.unit_price DESC;

Результат виконання підходу 1 (віконні функції):

![Підхід 1](images/compare1.png)

Результат виконання підходу 2 (корельований підзапит):

![Підхід 2](images/compare2.png)

Час виконання:
- Віконні функції: Execution Time = 2.831 мс (Planning Time = 0.664 мс)
- Корельований підзапит: Execution Time = 0.518 мс (Planning Time = 1.544 мс)

Висновок: обидва запити повертають однаковий результат (усі 25 товарів, бо в кожній категорії не більше 5 товарів). На нашій малій навчальній базі корельований підзапит виявився швидшим за час виконання (0.518 мс проти 2.831 мс). Причина в тому, що віконні функції потребують додаткового сортування за PARTITION BY та операції WindowAgg, а внутрішній підзапит сканує лише 25 рядків і тому майже нічого не коштує. Водночас планування підзапиту тривало довше (1.544 мс проти 0.664 мс), тож загальний час обох підходів близький. На великих таблицях картина зміниться: корельований підзапит виконується для кожного рядка окремо (складність близько N у квадраті), а віконна функція проходить дані один раз із сортуванням (близько N log N), тому для великих обсягів віконні функції ефективніші та читабельніші. Отже, результат залежить від розміру даних, і на малих обсягах різниця не є показовою.

Висновки

Самооцінка: 4

Обгрунтування: У роботі виконано завдання рівнів 1–2: з'єднання таблиць (INNER, LEFT, RIGHT, FULL OUTER, множинні, самоз'єднання та умовне), агрегатні функції з GROUP BY і HAVING, підзапити (IN, EXISTS, корельовані та в SELECT), а також віконні функції RANK, DENSE_RANK, ROW_NUMBER, LAG, LEAD з PARTITION BY. Також проаналізовано плани виконання через EXPLAIN ANALYZE, створено індекси та порівняно два підходи до розв'язання однієї задачі. Найскладнішим було розрізнити WHERE і HAVING, зрозуміти різницю між умовою в ON та у WHERE для LEFT JOIN і працювати з віконними функціями. На малій навчальній базі індекси не змінили план виконання, тому їхній ефект проявиться лише на більших обсягах даних.
