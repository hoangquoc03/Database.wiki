---
CREATE OR REPLACE FUNCTION fn_before_insert_sales()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    current_stock INT;
BEGIN
    -- Lấy tồn kho hiện tại của sản phẩm
    SELECT stock
    INTO current_stock
    FROM products
    WHERE product_id = NEW.product_id;

    -- Nếu không đủ hàng → chặn INSERT
    IF current_stock < NEW.quantity THEN
        RAISE EXCEPTION 'Không đủ tồn kho. Hiện có %, yêu cầu %',
        current_stock, NEW.quantity;
    END IF;

    -- Nếu đủ → trừ tồn kho
    UPDATE products
    SET stock = stock - NEW.quantity
    WHERE product_id = NEW.product_id;

    RETURN NEW;
END;
$$;
---
CREATE TRIGGER trg_before_insert_sales
BEFORE INSERT ON sales
FOR EACH ROW
EXECUTE FUNCTION fn_before_insert_sales();
---