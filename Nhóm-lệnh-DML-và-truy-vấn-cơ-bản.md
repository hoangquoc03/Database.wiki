# Quản lý thông tin sinh viên
---
create table students(
id serial primary key,
name varchar(50),
age int,
major varchar(50),
gpa decimal(3,2)
);
insert into students (name, age,major,gpa) values
('An',20,'CNTT',3.5),
('Binh',22,'Toan',3.2),
('Cuong',23,'CNTT',3.3),
('Duong',25,'Vat ly',3.4),
('Em',21,'Tieng anh',3.7);

select *
from students;

-- Thêm sinh viên mới: "Hùng", 23 tuổi, chuyên ngành "Hóa học", GPA 3.4 --
insert into students (name, age,major,gpa) values
('Hung',23,'Hóa học',3.4);
-- Cập nhật GPA của sinh viên "Bình" thành 3.6 --
update students
set gpa = 3.6
where name = 'Binh';
-- Xóa sinh viên có GPA thấp hơn 3.0
 --
Delete from students
where gpa <3;
-- Liệt kê tất cả sinh viên, chỉ hiển thị tên và chuyên ngành, sắp xếp theo GPA giảm dần
 --
select name,major
from students
order by gpa DESC
--Liệt kê tên sinh viên duy nhất có chuyên ngành "CNTT" -- 

select name
from students
where major ='CNTT';
--Liệt kê sinh viên có GPA từ 3.0 đến 3.6 --
select *
from students
where gpa >3 and gpa <3.6;
--Liệt kê sinh viên có tên bắt đầu bằng chữ 'C' (sử dụng LIKE/ILIKE) -- 
select *
from students
where name like 'C%';
select *
from students
where name ilike 'C%';
select *
from students
where name ilike 'C____';
-- Hiển thị 3 sinh viên đầu tiên theo thứ tự tên tăng dần, hoặc lấy từ sinh viên thứ 2 đến thứ 4 bằng LIMIT và OFFSET --
select *
from students
order by name ASC limit 3;
select *
from students
order by name ASC
limit 3 offset 1;
---
# Quản lý sản phẩm cửa hàng
create table products(
id serial primary key,
name varchar(50),
category varchar(50),
price decimal(10,2),
stock int
);

insert into products (name,category,price,stock) values
('Laptop','Electronics',1500.00,5),
('Chuot','Electronics',25.00,51),
('Ban phim','Electronics',1200.00,15),
('Tu lanh','Electronics',1530.00,50),
('May giat','Electronics',11.00,12);
select * from products;
-- Thêm sản phẩm mới: 'Điều hòa Panasonic', category 'Home Appliances', giá 400.00, stock 10 --
insert into products (name,category,price,stock) values
('Dieu hoa ','Home Appliances',4060.00,10);
-- Cập nhật stock của 'Laptop Dell' thành 7 -- 
update products
set stock = 7
where name ='Laptop';
--Xóa các sản phẩm có stock bằng 0 (nếu có) -- 
delete from products
where stock =0;
--Liệt kê tất cả sản phẩm theo giá tăng dần -- 
select *
from products
order by price ASC
--Liệt kê danh mục duy nhất của các sản phẩm (DISTINCT) -- 
select  distinct category
from products;
-- Liệt kê sản phẩm có giá từ 100 đến 1000--
select *
from products
where price between 100 and 1000;
--Liệt kê các sản phẩm có tên chứa từ 'LG' hoặc 'Samsung' (sử dụng LIKE/ILIKE) -- 
select *
from products
where name like '%LG%' or name like '%Samsung%';
select *
from products
where name ilike '%LG%' or name ilike '%Samsung%';
--Hiển thị 2 sản phẩm đầu tiên theo giá giảm dần, hoặc lấy sản phẩm thứ 2 đến thứ 3 bằng LIMIT và OFFSET --
select *
from products
order by price DESC limit 2;
select *
from products
order by price DESC limit 2 offset 1;

---
# Quản lý bảng sinh viên
CREATE TABLE student (
    id INT PRIMARY KEY,
    full_name VARCHAR(100),
    gender VARCHAR(10),
    birth_year INT,
    major VARCHAR(50),
    gpa DECIMAL(3,1)
);
INSERT INTO student (id, full_name, gender, birth_year, major, gpa) VALUES
(1, 'Nguyễn Văn A', 'Nam', 2002, 'CNTT', 3.6),
(2, 'Trần Thị Bích Ngọc', 'Nữ', 2001, 'Kinh tế', 3.2),
(3, 'Lê Quốc Cường', 'Nam', 2003, 'CNTT', 2.7),
(4, 'Phạm Minh Anh', 'Nữ', 2000, 'Luật', 3.9),
(5, 'Nguyễn Văn A', 'Nam', 2002, 'CNTT', 3.6),
(6, 'Lưu Đức Tài', 'Nam', 2004, 'Cơ khí', NULL),
(7, 'Võ Thị Thu Hằng', 'Nữ', 2001, 'CNTT', 3.0);
-- Chèn dữ liệu mới--

INSERT INTO student (id, full_name, gender, birth_year, major, gpa) VALUES
(1, 'Phan Hoàng Nam', 'Nam', 2003, 'CNTT', 3.8),
-- Cập nhật dữ liệu --
update student
set gpa =3.4
where full_name ='Lê Quốc Cường';
-- Xoa --
delete from student
where gpa = NULL;
-- loai bo --
select *
from student
where gpa >= 3.0 
limit 3;
-- trung lap --
select distinct major
from student;
-- sap xep --
select *
from student
where major ='CNTT'
order by gpa DESC , full_name ASC;
-- tim kiem --
select *
from student
where full_name like 'Nguyễn%';
-- gia--
select *
from student
where birth_year between 2001 and 2003;
---
# Quản lý bảng sản phẩm

-- Tạo bảng products
CREATE TABLE product (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    category VARCHAR(50),
    price BIGINT,
    stock INT,
    manufacturer VARCHAR(50)
);

-- Chèn dữ liệu vào bảng
INSERT INTO product (id, name, category, price, stock, manufacturer) VALUES
(1, 'Laptop Dell XPS 13', 'Laptop', 25000000, 12, 'Dell'),
(2, 'Chuột Logitech M90', 'Phụ kiện', 150000, 50, 'Logitech'),
(3, 'Bàn phím cơ Razer', 'Phụ kiện', 2200000, 0, 'Razer'),
(4, 'Macbook Air M2', 'Laptop', 32000000, 7, 'Apple'),
(5, 'iPhone 14 Pro Max', 'Điện thoại', 35000000, 15, 'Apple'),
(6, 'Laptop Dell XPS 13', 'Laptop', 25000000, 12, 'Dell'),
(7, 'Tai nghe AirPods 3', 'Phụ kiện', 4500000, NULL, 'Apple');

INSERT INTO product (id, name, category, price, stock, manufacturer) VALUES
(8, 'Chuot khong day Logitech M170', 'Phu kien', 30000000, 20, 'Dell');

UPDATE product
SET price = price * 1.1
WHERE manufacturer = 'Apple';

DELETE FROM products
WHERE stock = 0;

SELECT *
FROM products
WHERE price BETWEEN 1000000 AND 30000000;

SELECT *
FROM products
WHERE stock IS NULL;

SELECT DISTINCT manufacturer
FROM products;

SELECT *
FROM products
ORDER BY price DESC, name ASC;

SELECT *
FROM products
WHERE name ILIKE '%laptop%';


SELECT *
FROM products
WHERE name LIKE '%laptop%';

SELECT *
FROM products
ORDER BY price DESC, name ASC
LIMIT 2;



---
# Quản lý Lương nhân viên

-- 1️⃣ Tạo bảng employees
CREATE TABLE employees (
    id serial PRIMARY KEY,
    full_name VARCHAR(100),
    department VARCHAR(50),
    position VARCHAR(50),
    salary INT,
    bonus INT,
    join_year INT
);

-- 2️⃣ Chèn dữ liệu
INSERT INTO employees ( full_name, department, position, salary, bonus, join_year)
VALUES
( 'Nguyễn Văn Huy', 'IT', 'Developer', 18000000, 1000000, 2021),
( 'Trần Thị Mai', 'HR', 'Recruiter', 12000000, NULL, 2020),
( 'Lê Quốc Trung', 'IT', 'Tester', 15000000, 800000, 2023),
( 'Nguyễn Văn Huy', 'IT', 'Developer', 18000000, 1000000, 2021),
( 'Phạm Ngọc Hân', 'Finance', 'Accountant', 14000000, NULL, 2019),
( 'Bùi Thị Lan', 'HR', 'HR Manager', 20000000, 3000000, 2018),
( 'Đặng Hữu Tài', 'IT', 'Developer', 17000000, NULL, 2022);

select * from employees;
-- chuẩn hóa dữ liệu --
delete from employees
where id not in (
select min(id)
from employees
group by full_name,department,position
);
-- cap nhat luong thuong --
update employees
set salary = salary*1.1
where department ='IT' and salary <18000000
update employees
set salary = 500000
where bonus =NULL;

-- truy van --
select *
from employees
where department ='IT' or department ='HR'
and join_year< 2020 and (salary+bonus)> 15000000
SELECT *
FROM employees
WHERE department IN ('IT', 'HR')
  AND join_year > 2020
  AND (salary + COALESCE(bonus, 0)) > 15000000;
select *
from employees
order by salary DESC limit 3;
-- truy van theo mau ten --
select *
from employees
where full_name like 'Nguyễn%' or full_name like '%Hân';

-- truy van dac biet --
SELECT DISTINCT department
FROM employees
WHERE bonus IS NOT NULL;
-- khoang--
SELECT *
FROM employees
WHERE join_year BETWEEN 2019 AND 2022;

---
# Quản lý sách thư viên
CREATE TABLE books (
    id serial PRIMARY KEY,
    title VARCHAR(200),
    author VARCHAR(100),
    category VARCHAR(50),
    publish_year INT,
    price INT,
    stock INT
);
INSERT INTO books ( title, author, category, publish_year, price, stock)
VALUES
( 'Lập trình C cơ bản', 'Nguyễn Văn Nam', 'CNTT', 2018, 95000, 20),
( 'Học SQL qua ví dụ', 'Trần Thị Hạnh', 'CSDL', 2020, 125000, 12),
( 'Lập trình C cơ bản', 'Nguyễn Văn Nam', 'CNTT', 2018, 95000, 20),
( 'Phân tích dữ liệu với Python', 'Lê Quốc Bảo', 'CNTT', 2022, 180000, NULL),
( 'Quản trị cơ sở dữ liệu', 'Nguyễn Thị Minh', 'CSDL', 2021, 150000, 5),
( 'Học máy cho người mới bắt đầu', 'Nguyễn Văn Nam', 'AI', 2023, 220000, 8),
( 'Khoa học dữ liệu cơ bản', 'Nguyễn Văn Nam', 'AI', 2023, 220000, NULL);
select * from books;
-- chuẩn hóa dữ liệu --
DELETE FROM books
WHERE id NOT IN (
    SELECT MIN(id)
    FROM books
    GROUP BY title, author, publish_year
);
-- cap nhat --
UPDATE books
SET price = price * 1.10
WHERE publish_year >= 2021
  AND price < 200000;
-- truy van --
SELECT *
FROM books
WHERE category IN ('CNTT', 'AI')
  AND price BETWEEN 100000 AND 250000
ORDER BY price DESC, title ASC;
SELECT *
FROM books
WHERE title ILIKE '%học%';
SELECT *
FROM books
WHERE title LIKE '%học%';
SELECT DISTINCT category
FROM books
WHERE publish_year > 2020;
SELECT *
FROM books
ORDER BY id
LIMIT 2 OFFSET 1;

---
# Bài tổng hợp

---