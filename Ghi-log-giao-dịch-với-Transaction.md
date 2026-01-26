BEGIN;

--  Kiểm tra tồn kho
DO $$
DECLARE
    v_stock INT;
BEGIN
    SELECT stock INTO v_stock
    FROM products
    WHERE product_id = 1;

    IF v_stock < 3 THEN
        RAISE EXCEPTION 'Không đủ tồn kho';
    END IF;
END$$;

-- Thêm đơn hàng
INSERT INTO orders (product_id, quantity)
VALUES (1, 3);

--  Giảm tồn kho
UPDATE products
SET stock = stock - 3
WHERE product_id = 1;

--  Ghi log
INSERT INTO order_log (product_id, quantity, log_time)
VALUES (1, 3, NOW());

COMMIT;
