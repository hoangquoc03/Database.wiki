CREATE OR REPLACE PROCEDURE calculate_discount(
    IN p_id INT,
    OUT p_final_price NUMERIC
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_price NUMERIC;
    v_discount_percent INT;
BEGIN
    -- Lấy giá và phần trăm giảm
    SELECT price, discount_percent
    INTO v_price, v_discount_percent
    FROM products
    WHERE id = p_id;

    -- Kiểm tra sản phẩm tồn tại
    IF v_price IS NULL THEN 
        RAISE EXCEPTION 'Sản phẩm không tồn tại';
    END IF;

    -- Giới hạn giảm giá tối đa 50%
    IF v_discount_percent > 50 THEN
        v_discount_percent := 50;
    END IF;

    -- Tính giá sau giảm
    v_price := v_price - (v_price * v_discount_percent / 100);

    -- Cập nhật lại bảng products
    UPDATE products
    SET price = v_price
    WHERE id = p_id;

    -- Trả về giá cuối cùng
    p_final_price := v_price;
END;
$$;

CALL calculate_discount(1, NULL);