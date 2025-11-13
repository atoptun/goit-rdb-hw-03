# Neoversity. RDB. Homeworks 3

Опис домашнього завдання

1. Напишіть SQL команду, за допомогою якої можна:

    * вибрати всі стовпчики (За допомогою wildcard “*”) з таблиці products;
    * вибрати тільки стовпчики name, phone з таблиці shippers,

    та перевірте правильність її виконання в MySQL Workbench.

    ```sql
    SELECT * 
    FROM goit_rdb.products;
    ```

    ![Result 1_1](data/p1_1.png)

    ```sql
    SELECT name,phone
    FROM goit_rdb.shippers;
    ```

    ![Result 1_2](data/p1_2.png)

2. Напишіть SQL команду, за допомогою якої можна знайти середнє, максимальне та мінімальне значення стовпчика price таблички products, та перевірте правильність її виконання в MySQL Workbench

    ```sql
    SELECT AVG(price) as avg_price, MAX(price) as max_price, MIN(price) as min_price
    FROM goit_rdb.products;
    ```

    ![Result 2](data/p2.png)

3. Напишіть SQL команду, за допомогою якої можна обрати унікальні значення колонок category_id та price таблиці products.
Оберіть порядок виведення на екран за спаданням значення price та виберіть тільки 10 рядків. Перевірте правильність виконання команди в MySQL Workbench.

    ```sql
    SELECT DISTINCT category_id, price
    FROM goit_rdb.products
    ORDER BY price DESC
    LIMIT 10;    
    ```

    ![Result 3](data/p3.png)

4. Напишіть SQL команду, за допомогою якої можна знайти кількість продуктів (рядків), які знаходиться в цінових межах від 20 до 100, та перевірте правильність її виконання в MySQL Workbench.

    ```sql
    SELECT COUNT(*) as cnt_products
    FROM goit_rdb.products
    WHERE price >= 20 and price <= 100;
    ```

    ![Result 4](data/p4.png)

5. Напишіть SQL команду, за допомогою якої можна знайти кількість продуктів (рядків) та середню ціну (price) у кожного постачальника (supplier_id), та перевірте правильність її виконання в MySQL Workbench.

    ```sql
    SELECT p.supplier_id, s.name, COUNT(*) as cnt, AVG(price) as avg_price
    FROM goit_rdb.products p INNER JOIN goit_rdb.suppliers s ON p.supplier_id = s.id
    GROUP BY supplier_id;
    ```

    ![Result 5](data/p5.png)
