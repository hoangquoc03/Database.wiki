---
begin;
    select stock from products where product_id = 1 for update;

	select stock from products where product_id = 2 for update;

	update products
	set stock = stock - 2
	where product_id = 1 and stock >=2;

	update products
	set stock = stock -1
	where product_id =2 and stock >=1;

	insert into orders (customer_name,total_amount)
	values ('Nguyen Van A',0)
returning order_id;
--  Thêm chi tiết đơn hàng
INSERT INTO order_items (order_id, product_id, quantity, subtotal)
SELECT 1, product_id, 2, price * 2
FROM products WHERE product_id = 1;

INSERT INTO order_items (order_id, product_id, quantity, subtotal)
SELECT 1, product_id, 1, price * 1
FROM products WHERE product_id = 2;

--  Cập nhật tổng tiền
UPDATE orders
SET total_amount = (
    SELECT SUM(subtotal)
    FROM order_items
    WHERE order_id = 1
)
WHERE order_id = 1;

--  Hoàn tất giao dịch
COMMIT;
SELECT product_id, stock FROM products;
SELECT * FROM orders;
SELECT * FROM order_items;
