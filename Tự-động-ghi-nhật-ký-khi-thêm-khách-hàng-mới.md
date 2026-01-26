---
CREATE OR REPLACE FUNCTION fn_after_insert_customers()
RETURNS TRIGGER 
language plpgsql
AS $$
BEGIN
    INSERT INTO customer_log (customer_name, action_time)
    VALUES (NEW.customer_name, NOW());
    RETURN NEW;
END;
$$;
---
CREATE TRIGGER trg_after_customers
AFTER INSERT ON customers
FOR EACH ROW
EXECUTE FUNCTION fn_after_insert_customers();
---