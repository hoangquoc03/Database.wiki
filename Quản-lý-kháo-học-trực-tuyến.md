-- 1. Tạo bảng Course
CREATE TABLE Course (
    id SERIAL PRIMARY KEY,
    title VARCHAR(100),
    instructor VARCHAR(100),
    price NUMERIC(10,2),
    duration INT -- số giờ
);

-- 2. Thêm ít nhất 6 khóa học
INSERT INTO Course (title, instructor, price, duration) VALUES
('SQL Cơ Bản', 'Nguyễn Văn A', 800000, 25),
('SQL Nâng Cao', 'Trần Thị B', 1500000, 40),
('Lập trình Python', 'Lê Văn C', 1200000, 35),
('Java Backend Demo', 'Phạm Văn D', 600000, 20),
('Phân tích dữ liệu với SQL', 'Đỗ Thị E', 1800000, 45),
('Web Fullstack', 'Vũ Văn F', 2500000, 60);

-- 3. Cập nhật giá tăng 15% cho các khóa học có thời lượng trên 30 giờ
UPDATE Course
SET price = price * 1.15
WHERE duration > 30;

-- 4. Xóa khóa học có tên chứa từ khóa “Demo”
DELETE FROM Course
WHERE title ILIKE '%demo%';

-- 5. Hiển thị các khóa học có tên chứa từ “SQL” (không phân biệt hoa thường)
SELECT *
FROM Course
WHERE title ILIKE '%sql%';

-- 6. Lấy 3 khóa học có giá từ 500,000 đến 2,000,000
--    Sắp xếp theo giá giảm dần
SELECT *
FROM Course
WHERE price BETWEEN 500000 AND 2000000
ORDER BY price DESC
LIMIT 3;
