alter table employees
add percent numeric;

update employees 
set percent = 12

select *from employees;

create or replace procedure calculatee_bonus(
in p_emp_id int,
in p_percent numeric,
out p_bonus numeric
)
language plpgsql
AS $$
declare
v_salary numeric;
begin

select salary
into v_salary
from employees
where id=p_emp_id;

if not found then
raise exception 'Employee not found';
end if;

if p_percent  <=0 then 
p_bonus =0;
else 
p_bonus := v_salary*p_percent/100;
end if;

update employees
set p_bonus = bouns
where p_emp_id = id;

end;
$$;