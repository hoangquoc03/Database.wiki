create or replace procedure calculate_total_sales(
in start_date date,
in end_date date,
out total numeric
)
language plpgsql
as $$
begin

select coalesce(sum(amount),0)
into total
from Sales
where sale_date between start_date and end_date;
end
$$