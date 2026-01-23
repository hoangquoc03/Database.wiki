---
create or replace function update_stock()
returns trigger 
language plpgsql
as $$

begin
    if TG_OP = 'INSERT' then
	update products
	set stock = stock- new.quantity
	where id = new.product_id;

	elseif TG_OP = 'UPDATE' then
	update products
	set stock = stock +old.quantity - new.quantity
	where id = new.prodcut_id;

	elseif TG_OP ='DELETE' then
	update products
	set stock = stock + old.quantity
	where id = old.product_id;
	end if;

	return null;
	 
end;
$$;
---
create trigger trg_update_stock
after insert or update or delete
on orders
for each row
execute function update_stock();