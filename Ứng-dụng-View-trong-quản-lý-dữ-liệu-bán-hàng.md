
create view v_order_summary as
select 
c.full_name,
o.total_amount,
o.order_date
from customer c
join orders o 
on c.customer_id = o.customer_id;

select * from v_monthly_sales;

update v_order_summary
set total_amount = 90
where order_id=3;

create view  v_monthly_sales as
SELECT
    DATE_TRUNC('month', order_date) AS sales_month,
    SUM(total_amount) AS total_revenue
FROM orders
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY sales_month;
DROP VIEW v_order_summary;
DROP VIEW v_monthly_sales;

/*
DROP VIEW chỉ xóa định nghĩa View và không ảnh hưởng đến dữ liệu trong các bảng gốc.
DROP MATERIALIZED VIEW xóa cả định nghĩa và dữ liệu đã được lưu vật lý của View.
View thông thường luôn truy vấn dữ liệu mới nhất từ bảng gốc mỗi lần SELECT.
Materialized View lưu sẵn kết quả nên truy vấn nhanh hơn nhưng cần REFRESH để cập nhật dữ liệu.
Hai lệnh DROP VIEW và DROP MATERIALIZED VIEW không thể dùng thay thế cho nhau trong PostgreSQL.
*/