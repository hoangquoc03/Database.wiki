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


