# Phân tích doanh số bán hàng theo nhóm sản phẩm
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    category VARCHAR(50) NOT NULL
);

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    product_id INT REFERENCES products(product_id) ON DELETE CASCADE,
    quantity INT NOT NULL,
    total_price NUMERIC(10,2) NOT NULL
);
insert into products(product_name,category)
values
('Laptop Dell','Electronics'),
('IPhone 15','Electronics'),
('Bàn học gỗ','Furniture'),
('Ghế xoay','Furniture');
insert into orders(order_id,product_id,quantity,total_price)
values
(101,1,2,2200),
(102,2,3,3300),
(103,3,5,2500),
(104,4,4,1600),
(105,1,1,1100);

-- 1 --
select category, sum(total_price) "Tổng doanh thu"
,sum(quantity) "Số lượng sản phẩm bán"
from orders o
inner join products  p
on o.product_id = p.product_id
group by category
having sum(o.total_price)>4000
order by "Tổng doanh thu" DESC;

# Tìm sản phẩm bán chạy nhất và so sánh doanh thu giữa các nhóm
-- 1--
select product_name from products;
select * from orders;

select product_name, sum(total_price) "Tổng doanh thu"
from orders o
inner join products p
on o.product_id = p.product_id
group by product_name;
-- 2 --
select category, sum(total_price) "Tổng doanh thu"
from orders o
inner join products p
on o.product_id = p.product_id
group by category;
-- 3 --
-- Category có sản phẩm bán chạy nhất
SELECT p.category
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY p.category
HAVING SUM(o.total_price) = (
    SELECT MAX(total_revenue)
    FROM (
        SELECT SUM(o2.total_price) AS total_revenue
        FROM orders o2
        JOIN products p2 ON o2.product_id = p2.product_id
        GROUP BY p2.category
    ) t
)

INTERSECT

-- Category có tổng doanh thu > 3000
SELECT p.category
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY p.category
HAVING SUM(o.total_price) > 3000;

# Phân tích doanh thu theo khách hàng và phát hiện khách hàng tiềm năng


-- 1 --
select customer_name, sum(total_price) "Tổng doanh thu",
count(o.customer_id) "Tổng số đơn hàng"
from orders o
join customers c
on o.customer_id = c.customer_id
group by customer_name
having sum(total_price) > 2000;

-- 2 --
select customer_name, sum(total_price) "Tổng doanh thu "
from orders o
join customers c
on o.customer_id = c.customer_id
group by customer_name
having sum(total_price) > (
select avg(total_price) 
from orders
)
-- 3 --

select city, sum(total_price) "Tổng doanh thu"
from orders o
join customers c
on o.customer_id = c.customer_id
group by city
order by sum(total_price) DESC limit 1;


SELECT c.city, SUM(o.total_price) AS total_revenue
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id
GROUP BY c.city
HAVING SUM(o.total_price) = (
    SELECT MAX(city_revenue)
    FROM (
        SELECT SUM(o2.total_price) AS city_revenue
        FROM orders o2
        JOIN customers c2 ON o2.customer_id = c2.customer_id
        GROUP BY c2.city
    ) t
);
 
# Phân tích doanh thu và đơn hàng của cửa hàng trực tuyến



-- 1 --
select c.customer_name,o.order_date,o.total_price
from orders o
join customers c
on o.customer_id = c.customer_id

-- 2 --
select 
sum(total_price) "Tong doanh thu",
avg(total_price) "Trung binh gia tri don hang",
max(total_price) "Don hang lon nhat",
min(total_price) "Don hang nho nhat",
count(total_price) "So luong don hang"
from orders;
-- 3 --
select city,sum(total_price) AS total_revenue
from orders o
join customers c
on o.customer_id = c.customer_id
group by city
having sum(total_price)> 2000
-- 4 --