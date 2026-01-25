BEGIN;

--------------------------------------------------
-- 1. Khóa khách hàng
--------------------------------------------------
SELECT balance
FROM customers
WHERE name = 'Tran Thi B'
FOR UPDATE;

--------------------------------------------------
-- 2. Tạo đơn hàng
--------------------------------------------------
INSERT INTO orders (customer_id, total_amount, status)
VALUES (
    (SELECT customer_id FROM customers WHERE name = 'Tran Thi B'),
    0,
    'PENDING'
)
RETURNING order_id;
-- giả sử order_id = 10
--------------------------------------------------
-- 3. Xử lý sản phẩm 1 (quantity = 1)
--------------------------------------------------
SAVEPOINT sp_product_1;

UPDATE products
SET stock = stock - 1
WHERE product_id = 1
  AND stock >= 1;

-- nếu hết hàng → UPDATE không ảnh hưởng dòng nào
INSERT INTO order_items (order_id, product_id, quantity, subtotal)
SELECT
    10,
    product_id,
    1,
    price
FROM products
WHERE product_id = 1
  AND stock >= 0;

-- nếu INSERT không thêm được → rollback riêng
-- (giáo viên có thể kiểm tra bằng ROW COUNT)
-- ROLLBACK TO SAVEPOINT sp_product_1;

--------------------------------------------------
-- 4. Xử lý sản phẩm 3 (quantity = 2)
--------------------------------------------------
SAVEPOINT sp_product_3;

UPDATE products
SET stock = stock - 2
WHERE product_id = 3
  AND stock >= 2;

INSERT INTO order_items (order_id, product_id, quantity, subtotal)
SELECT
    10,
    product_id,
    2,
    price * 2
FROM products
WHERE product_id = 3
  AND stock >= 0;

-- nếu không đủ hàng
ROLLBACK TO SAVEPOINT sp_product_3;

--------------------------------------------------
-- 5. Tính tổng tiền
--------------------------------------------------
UPDATE orders
SET total_amount = (
    SELECT COALESCE(SUM(subtotal), 0)
    FROM order_items
    WHERE order_id = 10
)
WHERE order_id = 10;

--------------------------------------------------
-- 6. Trừ tiền khách
--------------------------------------------------
UPDATE customers
SET balance = balance - (
    SELECT total_amount FROM orders WHERE order_id = 10
)
WHERE customer_id = (
    SELECT customer_id FROM orders WHERE order_id = 10
)
AND balance >= (
    SELECT total_amount FROM orders WHERE order_id = 10
);

--------------------------------------------------
-- 7. Hoàn tất đơn hàng
--------------------------------------------------
UPDATE orders
SET status = 'COMPLETED'
WHERE order_id = 10;

COMMIT;
