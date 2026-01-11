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


select c.customer_name "Tên khách hàng", 
o.order_date "Ngày đặt hàng",
oi.quantity "Số lượng",
oi.price "Giá"
from customers c
join orders o 
on c.customer_id = o.customer_id
join order_items oi
on o.order_id = oi.order_id

-- 5 --
select c.customer_name ,sum(total_price) AS total_amount
from orders o
join customers c
on o.customer_id = c.customer_id
group by customer_name
having sum(total_price) =(
select max(total_amount)
from (
select sum(total_price) AS total_amount
from orders o
join customers c
on o.customer_id = c.customer_id
group by customer_name
)
)
--- 6 --
SELECT city
FROM customers

UNION

SELECT ship_city AS city
FROM orders;
SELECT city
FROM customers

INTERSECT

SELECT ship_city
FROM orders;
# Phân tích học tập và điểm số sinh viên
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    full_name VARCHAR(100),
    major VARCHAR(50)
);

CREATE TABLE courses (
    course_id SERIAL PRIMARY KEY,
    course_name VARCHAR(100),
    credit INT
);

CREATE TABLE enrollments (
    student_id INT REFERENCES students(student_id),
    course_id INT REFERENCES courses(course_id),
    score NUMERIC(5,2),
    PRIMARY KEY (student_id, course_id)
);
INSERT INTO students (full_name, major) VALUES
('Nguyen Van An', 'Computer Science'),
('Tran Thi Binh', 'Information Systems'),
('Le Hoang Nam', 'Computer Science'),
('Pham Minh Chau', 'Business Administration');
INSERT INTO courses (course_name, credit) VALUES
('Database Systems', 3),
('Data Structures', 4),
('Operating Systems', 3),
('Business Management', 2);
INSERT INTO enrollments (student_id, course_id, score) VALUES
(1, 1, 8.50),
(1, 2, 7.80),
(2, 1, 9.00),
(3, 2, 6.50),
(3, 3, 7.00),
(4, 4, 8.20);

-- 1 --
SELECT s.full_name, c.course_name, e.score
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
JOIN courses c ON e.course_id = c.course_id;

-- 2 --
SELECT s.full_name,
avg(e.score) "Điểm trung bình",
max(e.score) "Điểm cao nhất",
min(e.score) "Điểm thấp nhất"
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
JOIN courses c ON e.course_id = c.course_id
group by s.full_name;

-- 3 --
SELECT s.major "Ngành học", avg(e.score) "điểm trung bình"
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
JOIN courses c ON e.course_id = c.course_id
group by s.major
having avg(e.score) > 7.5;
--4 --
SELECT s.full_name, c.course_name, e.score,c.credit
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
JOIN courses c ON e.course_id = c.course_id;
-- 5 --

SELECT s.full_name,
avg(e.score) "Điểm trung bình"
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
JOIN courses c ON e.course_id = c.course_id
group by s.full_name
having avg(e.score)> (
select avg(score)
from enrollments
)

-- 6 --

SELECT s.full_name, e.score
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
where e.score >=9
union
SELECT s.full_name,count(e.student_id) 
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
JOIN courses c ON e.course_id = c.course_id
group by e.student_id,s.full_name
having count(e.student_id)  >1



SELECT s.full_name, e.score
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
where e.score >=9
intersect 
SELECT s.full_name,count(e.student_id) 
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
JOIN courses c ON e.course_id = c.course_id
group by e.student_id,s.full_name
having count(e.student_id)  >1


