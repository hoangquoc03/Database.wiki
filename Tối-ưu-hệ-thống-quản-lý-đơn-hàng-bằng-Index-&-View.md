---
INSERT INTO customers (full_name, email, city) VALUES
('Nguyen Van An', 'an.nguyen@gmail.com', 'Ha Noi'),
('Tran Thi Binh', 'binh.tran@gmail.com', 'Da Nang'),
('Le Minh Chau', 'chau.le@gmail.com', 'Ho Chi Minh'),
('Pham Quoc Dung', 'dung.pham@gmail.com', 'Can Tho'),
('Vo Thi Hoa', 'hoa.vo@gmail.com', 'Hai Phong');
INSERT INTO products (product_name, category, price) VALUES
('Laptop Dell XPS 13', ARRAY['Electronics', 'Computer'], 32000000),
('iPhone 14', ARRAY['Electronics', 'Phone'], 25000000),
('Wireless Mouse', ARRAY['Accessories'], 450000),
('Mechanical Keyboard', ARRAY['Accessories'], 1500000),
('27 inch Monitor', ARRAY['Electronics', 'Display'], 6500000);
INSERT INTO orders (customer_id, product_id, order_date, quantity) VALUES
(1, 1, '2025-01-01', 1),
(1, 3, '2025-01-02', 2),
(2, 2, '2025-01-03', 1),
(2, 5, '2025-01-03', 1),
(3, 4, '2025-01-04', 1),
(3, 3, '2025-01-05', 3),
(4, 1, '2025-01-06', 1),
(4, 2, '2025-01-06', 2),
(5, 5, '2025-01-07', 1),
(5, 4, '2025-01-07', 1);
---
-- 2 --
create index idx_customers_email
on customers using BTREE (email);

create index idx_customers_city
on customers using HASH (city);

create index idx_products_category
on products using gin (category);

CREATE EXTENSION btree_gist;
create index idx_products_price
on products using gist (price);
---
-- 3 --
EXPLAIN ANALYZE
SELECT * FROM customers
WHERE email = 'an.nguyen@gmail.com';

EXPLAIN ANALYZE
SELECT * FROM products
WHERE category @> ARRAY['Electronics'];

EXPLAIN ANALYZE
SELECT * FROM products
WHERE price BETWEEN 500 AND 1000;
---
-- 4 --
create index idx_orders_order_date
on orders (order_date);

select order_date from idx_orders_order_date;

cluster orders using idx_orders_order_date;
SELECT relname, relhasindex, relispopulated
FROM pg_class
WHERE relname = 'orders';
---
-- 5 -- 
create view top_3_customer as
select c.full_name, sum(p.price*o.quantity)
from orders o
join customers c 
on c.customer_id = o.customer_id
join products p
on p.product_id = o.product_id
group by c.full_name
order by sum(p.price*o.quantity) DESC
limit 3;

SELECT * FROM top_3_customer;

create view total_products as
select p.product_name, sum(p.price*o.quantity)
from orders o
join products p
on p.product_id = o.product_id
group by p.product_name
SELECT * FROM total_products;
---
-- 6 --
create view v_customer_city as
select * from customers
with check option;

update v_customer_city
set full_name ='Le Hong Quoc'
where customer_id = 2;
select * from v_customer_city;
