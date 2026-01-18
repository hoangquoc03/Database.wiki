
create or replace procedure adjust_salary(
in p_emp_id int,
out p_new_salary numeric
)
language plpgsql
as $$
declare
 v_salary numeric;
 v_level varchar(50);
begin
select salary,job_level
into v_salary,v_level
from employees
where emp_id = p_emp_id;
if v_salary is null then
raise exception 'Nhan vien khong ton tai';
end if;
IF v_level = 'Junior' THEN
        v_salary := v_salary * 1.05;
    ELSIF v_level = 'Mid' THEN
        v_salary := v_salary * 1.10;
    ELSIF v_level IN ('Senior', 'Manager', 'Director') THEN
        v_salary := v_salary * 1.15;
    ELSE
        RAISE EXCEPTION 'Job level không hợp lệ: %', v_level;
    END IF;
	
	UPDATE employees
    SET salary = v_salary
    WHERE emp_id = p_emp_id;

    -- Trả về lương mới
    p_new_salary := v_salary;
end;
$$;

call adjust_salary(3,null);
DO $$
DECLARE
    new_salary NUMERIC;
BEGIN
    CALL adjust_salary(1, new_salary);
    RAISE NOTICE 'Lương mới: %', new_salary;
END;
$$;

