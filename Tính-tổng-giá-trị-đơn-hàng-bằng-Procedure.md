-- 1 --
create or replace procedure calculate_order_total(
in order_id_input int,
out total numeric
)
language plpgsql
AS $$
BEGIN
select coalesce(sum(unit_price*quantity),0)
into total
from order_items ;
END;
$$;
CALL calculate_order_total(1, NULL);