# AndreyErdyneev-2272
Лабораторная работа №1
<img width="761" height="601" alt="image" src="https://github.com/user-attachments/assets/1a8ac9c4-e340-4165-a5d8-791642e1fa5f" />

Лабораторная работа №2
```sql
-- Создание таблицы customer
CREATE TABLE erdyneev_2272.customer (
    customer_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    second_name VARCHAR(50),
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20)
);

-- Создание таблицы product
CREATE TABLE erdyneev_2272.product (
    product_id SERIAL PRIMARY KEY,
    brand VARCHAR(50) NOT NULL,
    model VARCHAR(100) NOT NULL,
    size VARCHAR(20),
    color VARCHAR(30),
    price DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
    stock_quantity INTEGER NOT NULL CHECK (stock_quantity >= 0)
);

-- Создание таблицы order
CREATE TABLE erdyneev_2272.orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(12, 2) NOT NULL CHECK (total_amount >= 0),
    status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'confirmed', 'shipped', 'delivered', 'cancelled')),
    FOREIGN KEY (customer_id) REFERENCES erdyneev_2272.customer(customer_id) ON DELETE CASCADE
);

-- Создание таблицы orderitem
CREATE TABLE erdyneev_2272.orderitem (
    orderitem_id SERIAL PRIMARY KEY,
    order_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL CHECK (unit_price >= 0),
    FOREIGN KEY (order_id) REFERENCES erdyneev_2272.orders (order_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES erdyneev_2272.product(product_id) ON DELETE RESTRICT
);
```
```sql
INSERT INTO erdyneev_2272.customer (first_name, second_name, email, phone) VALUES
('Анна', 'Смирнова', 'anna.smirnova@example.com', '+79001112233'),
('Дмитрий', 'Козлов', 'dmitry.kozlov@example.com', '+79004445566'),
('Елена', 'Волкова', 'elena.volkova@example.com', '+79007778899'),
('Михаил', 'Петров', 'mikhail.petrov@example.com', '+79002223344');
```
```sql
INSERT INTO erdyneev_2272.product (brand, model, size, color, price, stock_quantity) VALUES
('Nike', 'Air Max 90', '42', 'White/Red', 10990.00, 18),
('Adidas', 'Stan Smith', '43', 'Green/White', 8490.00, 22),
('Puma', 'Suede Classic', '41', 'Black', 7990.00, 15),
('New Balance', '574 Core', '44', 'Navy/Grey', 9490.00, 10);
```
```sql
INSERT INTO erdyneev_2272.orders (customer_id, total_amount, status) VALUES
(1, 10990.00, 'delivered'),   -- Анна: Nike Air Max 90
(2, 16980.00, 'shipped'),     -- Дмитрий: 2 × Adidas Stan Smith (8490 × 2)
(3, 7990.00, 'confirmed'),    -- Елена: Puma Suede
(4, 20480.00, 'pending');     -- Михаил: Nike + New Balance (10990 + 9490)
```
```sql
INSERT INTO erdyneev_2272.orderitem (order_id, product_id, quantity, unit_price) VALUES
(1, 5, 1, 10990.00),   -- Заказ 1: Nike
(2, 6, 2, 8490.00),    -- Заказ 2: 2 × Adidas
(3, 7, 1, 7990.00),    -- Заказ 3: Puma
(4, 5, 1, 10990.00),   -- Заказ 4: Nike
(4, 8, 1, 9490.00);    -- Заказ 4: New Balance
```
```sql
SELECT 
    c.first_name || ' ' || c.second_name AS customer,
    p.brand || ' ' || p.model AS sneakers,
    oi.quantity,
    oi.unit_price,
    o.status
FROM erdyneev_2272.orders o
JOIN erdyneev_2272.customer c ON o.customer_id = c.customer_id
JOIN erdyneev_2272.orderitem oi ON o.order_id = oi.order_id
JOIN erdyneev_2272.product p ON oi.product_id = p.product_id
ORDER BY o.order_id;
```
```sql
CREATE OR REPLACE VIEW erdyneev_2272.customer_order_summary AS
SELECT 
    c.first_name || ' ' || c.second_name AS customer_name,
    COUNT(o.order_id) AS total_orders,
    SUM(oi.quantity * oi.unit_price) AS total_spent,
    MAX(o.order_date) AS last_order_date
FROM erdyneev_2272.orders o
JOIN erdyneev_2272.customer c ON o.customer_id = c.customer_id
JOIN erdyneev_2272.orderitem oi ON o.order_id = oi.order_id
GROUP BY c.customer_id, c.first_name, c.second_name
ORDER BY total_spent DESC;
```

Лабораторная работа №3
```sql
CREATE OR REPLACE VIEW erdyneev_2272.customer_order_summary AS
SELECT 
    c.first_name || ' ' || c.second_name AS customer_name,
    COUNT(o.order_id) AS total_orders,
    SUM(oi.quantity * oi.unit_price) AS total_spent,
    MAX(o.order_date) AS last_order_date
FROM 
    erdyneev_2272.orders o
JOIN 
    erdyneev_2272.customer c ON o.customer_id = c.customer_id
JOIN 
    erdyneev_2272.orderitem oi ON o.order_id = oi.order_id
GROUP BY 
    c.customer_id, c.first_name, c.second_name
ORDER BY 
    total_spent DESC;
```
```sql
CREATE OR REPLACE VIEW erdyneev_2272.product_sales_report AS
SELECT 
    p.product_id,
    p.brand,
    p.model,
    p.color,
    SUM(oi.quantity) AS total_sold,
    SUM(oi.quantity * oi.unit_price) AS total_revenue,
    p.stock_quantity
FROM 
    erdyneev_2272.product p
JOIN 
    erdyneev_2272.orderitem oi ON p.product_id = oi.product_id
GROUP BY 
    p.product_id, p.brand, p.model, p.color, p.stock_quantity;
```
```sql
CREATE OR REPLACE VIEW erdyneev_2272.pending_orders AS
SELECT 
    o.order_id,
    c.first_name || ' ' || c.second_name AS customer_name,
    o.order_date,
    o.total_amount,
    o.status
FROM 
    erdyneev_2272.orders o
JOIN 
    erdyneev_2272.customer c ON o.customer_id = c.customer_id
WHERE 
    o.status = 'pending';
```
```sql
CREATE OR REPLACE FUNCTION erdyneev_2272.get_customer_orders_by_date_range(
    p_customer_id INT,
    p_start_date DATE,
    p_end_date DATE
)
RETURNS TABLE (
    order_id INT,
    order_date DATE,
    total_amount NUMERIC,
    status VARCHAR
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        o.order_id,
        o.order_date,
        o.total_amount,
        o.status
    FROM 
        erdyneev_2272.orders o
    WHERE 
        o.customer_id = p_customer_id
        AND o.order_date BETWEEN p_start_date AND p_end_date;
END;
$$ LANGUAGE plpgsql;
```
```sql
CREATE OR REPLACE FUNCTION erdyneev_2272.update_product_stock(
    p_product_id INT,
    p_quantity_change INT
)
RETURNS VOID AS $$
BEGIN
    UPDATE erdyneev_2272.product
    SET stock_quantity = stock_quantity + p_quantity_change
    WHERE product_id = p_product_id;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Product with ID % not found', p_product_id;
    END IF;
END;
$$ LANGUAGE plpgsql;
```
```sql
CREATE OR REPLACE VIEW erdyneev_2272.all_orders_with_customer AS
SELECT 
    o.order_id,
    o.customer_id,
    c.first_name || ' ' || c.second_name AS customer_name,
    o.order_date,
    o.total_amount,
    o.status
FROM 
    erdyneev_2272.orders o
JOIN 
    erdyneev_2272.customer c ON o.customer_id = c.customer_id;
```

Лабораторная работа №4

```sql
-- Генерация 20 000 клиентов
INSERT INTO erdyneev_2272.customer (first_name, second_name, email, phone)
SELECT
    'FirstName_' || i,
    'LastName_' || i,
    'user' || i || '@example.com',
    '+7900' || LPAD((1000000 + i % 9000000)::TEXT, 7, '0')
FROM generate_series(1, 20000) AS i;


-- Генерация 20 000 товаров
INSERT INTO erdyneev_2272.product (brand, model, size, color, price, stock_quantity)
SELECT
    'Brand_' || (i % 20 + 1),
    'Model_' || (i % 100 + 1),
    CASE i % 5
        WHEN 0 THEN 'XS'
        WHEN 1 THEN 'S'
        WHEN 2 THEN 'M'
        WHEN 3 THEN 'L'
        ELSE 'XL'
    END,
    CASE i % 6
        WHEN 0 THEN 'Red'
        WHEN 1 THEN 'Blue'
        WHEN 2 THEN 'Green'
        WHEN 3 THEN 'Black'
        WHEN 4 THEN 'White'
        ELSE 'Gray'
    END,
    ROUND((random() * 15000 + 100)::NUMERIC, 2),
    (random() * 200)::INTEGER
FROM generate_series(1, 20000) AS i;


-- Генерация 20 000 заказов
INSERT INTO erdyneev_2272.orders (customer_id, order_date, total_amount, status)
SELECT
    (random() * 19999 + 1)::INTEGER,
    CURRENT_TIMESTAMP - (random() * 365 * '1 day'::INTERVAL),
    ROUND((random() * 20000 + 50)::NUMERIC, 2),
    (ARRAY['pending', 'confirmed', 'shipped', 'delivered', 'cancelled'])[floor(random() * 5 + 1)::INT]
FROM generate_series(1, 20000) AS i;


-- Генерация 20 000 записей в orderitem
-- Связываем случайные заказы с товарами
INSERT INTO erdyneev_2272.orderitem (order_id, product_id, quantity, unit_price)
SELECT
    o.order_id,
    p.product_id,
    (random() * 9 + 1)::INTEGER,
    p.price
FROM (
    SELECT order_id FROM erdyneev_2272.orders ORDER BY random() LIMIT 20000
) o
CROSS JOIN LATERAL (
    SELECT product_id, price
    FROM erdyneev_2272.product
    WHERE product_id = (random() * 19999 + 1)::INTEGER
    LIMIT 1
) p;
```
```sql
EXPLAIN ANALYZE
SELECT 
    p.product_id,
    p.brand,
    p.model,
    p.color,
    p.price,
    p.stock_quantity
FROM erdyneev_2272.product p
LEFT JOIN erdyneev_2272.orderitem oi ON p.product_id = oi.product_id
WHERE 
    p.brand IN ('Brand_3', 'Brand_7', 'Brand_12', 'Brand_18')
    AND p.price BETWEEN 1000.00 AND 12000.00
    AND p.color IN ('Red', 'Black', 'White')
    AND p.stock_quantity > 0
ORDER BY p.price DESC, p.brand, p.model
LIMIT 100;
```
```sql
CREATE INDEX idx_product_brand_price_color_stock 
ON erdyneev_2272.product (brand, price, color, stock_quantity)
INCLUDE (model);
```

Лабораторная работа №5
```sql
-- ЗАДАНИЕ 1: Триггер каскадного удаления (customer → orders)

-- Создаем таблицу аудита
CREATE TABLE IF NOT EXISTS erdyneev_2272.audit (
    operation TEXT NOT NULL,
    stamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    table_name TEXT NOT NULL,
    record_id INTEGER,
    details TEXT
);

-- Функция каскадного удаления + аудит
CREATE OR REPLACE FUNCTION erdyneev_2272.fn_cascade_delete_customer_orders()
RETURNS TRIGGER AS $$
BEGIN
    DELETE FROM erdyneev_2272.orders WHERE customer_id = OLD.customer_id;
    INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
    VALUES ('DELETE_CASCADE', 'orders', OLD.customer_id, 'Удалены все заказы клиента '  OLD.first_name  ' ' || OLD.second_name);
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

-- Триггер
CREATE TRIGGER trg_cascade_delete_customer_orders
BEFORE DELETE ON erdyneev_2272.customer
FOR EACH ROW
EXECUTE FUNCTION erdyneev_2272.fn_cascade_delete_customer_orders();

-- ЗАДАНИЕ 2 & 3: Аудит изменений (INSERT, UPDATE, DELETE) + таблица журнала

-- Функция аудита для customer
CREATE OR REPLACE FUNCTION erdyneev_2272.log_customer_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('DELETE', 'customer', OLD.customer_id, 'Имя: '  OLD.first_name  ', Email: ' || OLD.email);
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('UPDATE', 'customer', NEW.customer_id, 'Было: '  OLD.first_name  ' -> Стало: ' || NEW.first_name);
    ELSIF TG_OP = 'INSERT' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('INSERT', 'customer', NEW.customer_id, 'Имя: '  NEW.first_name  ', Email: ' || NEW.email);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_customer
AFTER INSERT OR UPDATE OR DELETE ON erdyneev_2272.customer
FOR EACH ROW EXECUTE FUNCTION erdyneev_2272.log_customer_changes();


-- Функция аудита для product
CREATE OR REPLACE FUNCTION erdyneev_2272.log_product_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('DELETE', 'product', OLD.product_id, 'Модель: '  OLD.model  ', Цена: ' || OLD.price);
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('UPDATE', 'product', NEW.product_id, 'Было: '  OLD.model  ' -> Стало: ' || NEW.model);
    ELSIF TG_OP = 'INSERT' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('INSERT', 'product', NEW.product_id, 'Модель: '  NEW.model  ', Цена: ' || NEW.price);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_product
AFTER INSERT OR UPDATE OR DELETE ON erdyneev_2272.product
FOR EACH ROW EXECUTE FUNCTION erdyneev_2272.log_product_changes();


-- Функция аудита для orders
CREATE OR REPLACE FUNCTION erdyneev_2272.log_orders_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('DELETE', 'orders', OLD.order_id, 'Клиент: '  OLD.customer_id  ', Сумма: ' || OLD.total_amount);
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('UPDATE', 'orders', NEW.order_id, 'Статус: '  OLD.status  ' -> ' || NEW.status);
    ELSIF TG_OP = 'INSERT' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('INSERT', 'orders', NEW.order_id, 'Клиент: '  NEW.customer_id  ', Сумма: ' || NEW.total_amount);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_orders
AFTER INSERT OR UPDATE OR DELETE ON erdyneev_2272.orders
FOR EACH ROW EXECUTE FUNCTION
erdyneev_2272.log_orders_changes();


-- Функция аудита для orderitem
CREATE OR REPLACE FUNCTION erdyneev_2272.log_orderitem_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('DELETE', 'orderitem', OLD.orderitem_id, 'Заказ: '  OLD.order_id  ', Продукт: '  OLD.product_id  ', Кол-во: ' || OLD.quantity);
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('UPDATE', 'orderitem', NEW.orderitem_id, 'Кол-во: '  OLD.quantity  ' -> ' || NEW.quantity);
    ELSIF TG_OP = 'INSERT' THEN
        INSERT INTO erdyneev_2272.audit (operation, table_name, record_id, details)
        VALUES ('INSERT', 'orderitem', NEW.orderitem_id, 'Заказ: '  NEW.order_id  ', Продукт: '  NEW.product_id  ', Кол-во: ' || NEW.quantity);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_orderitem
AFTER INSERT OR UPDATE OR DELETE ON erdyneev_2272.orderitem
FOR EACH ROW EXECUTE FUNCTION erdyneev_2272.log_orderitem_changes();
```
```sql
DELETE FROM erdyneev_2272.customer WHERE customer_id = 1;
SELECT * FROM erdyneev_2272.audit WHERE table_name = 'orders' ORDER BY stamp DESC LIMIT 1;
```
```sql
INSERT INTO erdyneev_2272.customer (first_name, email) VALUES ('Test', 'test@example.com');
UPDATE erdyneev_2272.customer SET first_name = 'Updated' WHERE email = 'test@example.com';
DELETE FROM erdyneev_2272.customer WHERE email = 'test@example.com';

SELECT * FROM erdyneev_2272.audit ORDER BY stamp DESC LIMIT 5;
```

