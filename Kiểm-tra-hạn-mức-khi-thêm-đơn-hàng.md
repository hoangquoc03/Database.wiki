---
create or replace function check_credit_limit()
returns trigger
language plpgsql
as $$
declare
    v_total_orders numeric;
	v_credit_limit numeric;
begin
    select credit_limit
	into v_credit_limit
	from customers
	where id = new.customer_id;
	
	select coalesce(sum(order_amount),0)
	into v_total_orders
	from orders
	where customer_id = new.customer_id;

	if v_total_orders + new.order_amount > v_credit_limit then
	    raise exception
	    'Vuot han muc tin dung! Tong hien tai:%, Don moi:%, Han muc:%',
	    v_total_orders,new.order_amount,v_credit_limit;
	end if;
	return new;
	
end;
$$;
---
create trigger trg_check_credit 
before insert
on orders
for each row
execute function check_credit_limit();
---