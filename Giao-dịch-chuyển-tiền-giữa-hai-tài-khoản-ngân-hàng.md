begin;

update accounts
set balance = balance-100.00
where owner_name = 'A';

update accounts
set balance = balance+100.00
where owner_name = 'B';

commit;
---
begin;

update accounts
set balance = balance-100.00
where owner_name = 'A';

update accounts
set balance = balance+100.00
where owner_name = 'C';

rollback;
---
SELECT owner_name, balance
FROM accounts
WHERE owner_name IN ('A', 'Z');
---