-- 1 --
select c.full_name,c.region, sum(total_amount)
from customer c
join orders o
on o.customer_id = c.customer_id
group by c.full_name,c.region

---

-- 2--
CREATE VIEW v_order_updatable AS
SELECT
    order_id,
    customer_id,
    total_amount,
    order_date,
    status
FROM orders
WHERE status IN ('Pending', 'Completed')
WITH CHECK OPTION;

select * from v_order_updatable;

update v_order_updatable
set status = 'Completed'
where order_id =2;

---

-- 3 --
create view v_revenue_by_region as 
select c.region, sum(total_amount) as total
from customer c
join orders o
on o.customer_id = c.customer_id
group by c.region

select * from v_revenue_by_region;

CREATE VIEW v_revenue_above_avg AS
select * from v_revenue_by_region
where sum > (
select avg(sum)
from v_revenue_by_region
)

