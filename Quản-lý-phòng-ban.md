-- 1. Liệt kê danh sách nhân viên cùng tên phòng ban (INNER JOIN)
SELECT
    e.id,
    e.full_name,
    d.name AS department_name,
    e.salary
FROM Employee e
INNER JOIN Department d
    ON e.department_id = d.id;

-- 2. Tính lương trung bình của từng phòng ban
--    Hiển thị: department_name, avg_salary
SELECT
    d.name AS department_name,
    AVG(e.salary) AS avg_salary
FROM Department d
INNER JOIN Employee e
    ON e.department_id = d.id
GROUP BY d.name;

-- 3. Hiển thị các phòng ban có lương trung bình > 10,000,000
SELECT
    d.name AS department_name,
    AVG(e.salary) AS avg_salary
FROM Department d
INNER JOIN Employee e
    ON e.department_id = d.id
GROUP BY d.name
HAVING AVG(e.salary) > 10000000;

-- 4. Liệt kê các phòng ban không có nhân viên nào
SELECT
    d.id,
    d.name AS department_name
FROM Department d
LEFT JOIN Employee e
    ON e.department_id = d.id
WHERE e.id IS NULL;
