-- 1--
CREATE OR REPLACE PROCEDURE check_stock(
    IN p_id INT,
    IN p_qty INT
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_quantity INT;
BEGIN
    SELECT quantity
    INTO v_quantity
    FROM inventory
    WHERE product_id = p_id;

    IF v_quantity IS NULL THEN
        RAISE EXCEPTION 'Sản phẩm không tồn tại trong kho';
    ELSIF v_quantity < p_qty THEN
        RAISE EXCEPTION 'Không đủ hàng trong kho';
    ELSE
        RAISE NOTICE 'Đủ hàng. Tồn kho hiện tại: %', v_quantity;
    END IF;
END;
$$;
CALL check_stock(2,250);

CALL check_stock(1,20);