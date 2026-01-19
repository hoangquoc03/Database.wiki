create table employees (
id serial primary key,
name varchar(100) not null,
department varchar(50),
salary numeric(10,2),
bonus numeric(10,2) default 0
);
insert into employees (name,department,salary) values
('Nguyen Van A', 'HR',4000),
('Nguyen Van B', 'IT',6000),
('Nguyen Van C', 'Financce',10500),
('Nguyen Van D', 'HR',8000),
('Nguyen Van E', 'IT',12000),
('Nguyen Van F', 'MK',10000),
('Nguyen Van G', 'Create',500000);


alter table employees
add status varchar(50);
select * from employees;
UPDATE employees
SET status = 'Active';


CREATE OR REPLACE PROCEDURE update_employee_status(
    IN  p_emp_id INT,
    OUT p_status TEXT
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_salary NUMERIC(10,2);
BEGIN
    -- Lấy lương nhân viên
    SELECT salary
    INTO v_salary
    FROM employees
    WHERE id = p_emp_id;

    -- Nếu không tìm thấy nhân viên
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Employee not found';
    END IF;

    -- Xác định status
    IF v_salary < 5000 THEN
        p_status := 'Junior';
    ELSIF v_salary BETWEEN 5000 AND 10000 THEN
        p_status := 'Mid-level';
    ELSE
        p_status := 'Senior';
    END IF;

    -- Cập nhật status
    UPDATE employees
    SET status = p_status
    WHERE id = p_emp_id;

END;
$$;

CALL update_employee_status(1, NULL);
