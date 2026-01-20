CREATE OR REPLACE PROCEDURE add_order(
    IN p_customer_id INT,
    IN p_amount NUMERIC
)
LANGUAGE plpgsql
AS $$
BEGIN
    -- kiểm tra khách hàng tồn tại
    IF NOT EXISTS (
        SELECT 1
        FROM Customers
        WHERE customer_id = p_customer_id
    ) THEN
        RAISE EXCEPTION 'Customer % not found', p_customer_id;
    END IF;

    -- thêm đơn hàng
    INSERT INTO Orders (customer_id, amount, order_date)
    VALUES (p_customer_id, p_amount, CURRENT_DATE);
END;
$$;
