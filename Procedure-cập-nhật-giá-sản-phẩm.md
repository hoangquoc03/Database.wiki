CREATE OR REPLACE PROCEDURE update_product_price(
    IN p_category_id INT,
    IN p_increase_percent NUMERIC
)
LANGUAGE plpgsql
AS $$
DECLARE
    rec RECORD;
    v_new_price NUMERIC(10,2);
BEGIN
    -- kiểm tra phần trăm hợp lệ
    IF p_increase_percent <= 0 THEN
        RAISE EXCEPTION 'Increase percent must be greater than 0';
    END IF;

    -- vòng lặp từng sản phẩm trong category
    FOR rec IN
        SELECT product_id, price
        FROM Products
        WHERE category_id = p_category_id
    LOOP
        -- tính giá mới
        v_new_price := rec.price + (rec.price * p_increase_percent / 100);

        -- cập nhật giá
        UPDATE Products
        SET price = v_new_price
        WHERE product_id = rec.product_id;
    END LOOP;
END;
$$;
