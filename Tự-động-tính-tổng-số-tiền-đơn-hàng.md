---
create or replace function fn_total_amount()
returns trigger
language plpgsql
as $$
declare
     v_price int;
begin
	 select price
	 into v_price
	 from products
	 where product_id = new.product_id;

	 new.total_amount := v_price* new.quantity;
	 return new;
	
end;
$$;
---
create trigger trg_total_amount
before insert on orders
for each row
execute function fn_total_amount();
---