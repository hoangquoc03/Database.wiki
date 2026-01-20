create index idx_hash_email
on Users
using hash (email);
EXPLAIN
SELECT *
FROM Users
WHERE email = 'example@example.com';