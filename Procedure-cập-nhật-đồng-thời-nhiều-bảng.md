CREATE OR REPLACE PROCEDURE add_order_and_update_customer(
    IN p_customer_id INT,
    IN p_amount NUMERIC
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_exists INT;
BEGIN
    -- kiểm tra khách hàng tồn tại
    SELECT COUNT(*)
    INTO v_exists
    FROM Customers
    WHERE customer_id = p_customer_id;

    IF v_exists = 0 THEN
        RAISE EXCEPTION 'Customer % does not exist', p_customer_id;
    END IF;

    -- thêm đơn hàng
    INSERT INTO Orders (customer_id, total_amount, order_date)
    VALUES (p_customer_id, p_amount, CURRENT_DATE);

    -- cập nhật tổng tiền khách hàng
    UPDATE Customers
    SET total_spent = total_spent + p_amount
    WHERE customer_id = p_customer_id;

EXCEPTION
    WHEN OTHERS THEN
        RAISE EXCEPTION 'Failed to add order: %', SQLERRM;
END;
$$;
