
CREATE OR REPLACE FUNCTION trg_manage_stock()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    current_stock INT;
BEGIN
    -- INSERT: tạo đơn hàng mới
    IF TG_OP = 'INSERT' THEN
        SELECT stock INTO current_stock
        FROM products
        WHERE id = NEW.product_id;

        IF NEW.quantity > current_stock THEN
            RAISE EXCEPTION 'Không đủ tồn kho. Hiện có: %, yêu cầu: %',
                current_stock, NEW.quantity;
        END IF;

        UPDATE products
        SET stock = stock - NEW.quantity
        WHERE id = NEW.product_id;

        RETURN NEW;

    -- UPDATE: chỉnh sửa đơn hàng
    ELSIF TG_OP = 'UPDATE' THEN
        SELECT stock INTO current_stock
        FROM products
        WHERE id = NEW.product_id;

        IF (NEW.quantity - OLD.quantity) > current_stock THEN
            RAISE EXCEPTION 'Không đủ tồn kho để cập nhật đơn hàng';
        END IF;

        UPDATE products
        SET stock = stock + OLD.quantity - NEW.quantity
        WHERE id = NEW.product_id;

        RETURN NEW;

    -- DELETE: hủy đơn hàng
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE products
        SET stock = stock + OLD.quantity
        WHERE id = OLD.product_id;

        RETURN OLD;
    END IF;
END;
$$;
CREATE TRIGGER trg_orders_manage_stock
BEFORE INSERT OR UPDATE OR DELETE
ON orders
FOR EACH ROW
EXECUTE FUNCTION trg_manage_stock();
