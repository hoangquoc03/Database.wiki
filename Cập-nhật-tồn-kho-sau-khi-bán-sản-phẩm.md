---
CREATE OR REPLACE FUNCTION fn_after_insert_sales()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE products
    SET stock = stock - NEW.quantity
    WHERE product_id = NEW.product_id;

    RETURN NEW;
END;
$$;
---
CREATE TRIGGER trg_after_insert_sales
AFTER INSERT ON sales
FOR EACH ROW
EXECUTE FUNCTION fn_after_insert_sales();
---