CREATE OR REPLACE FUNCTION fn_after_update_employee()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO employee_log (
        employee_id,
        old_salary,
        new_salary,
        action_time
    )
    VALUES (
        OLD.employee_id,
        OLD.salary,
        NEW.salary,
        NOW()
    );

    RETURN NEW;
END;
$$;
CREATE TRIGGER trg_after_update_employee
AFTER UPDATE ON employees
FOR EACH ROW
EXECUTE FUNCTION fn_after_update_employee();