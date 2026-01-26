BEGIN;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT balance FROM accounts WHERE account_id = 1;
UPDATE accounts
SET balance = 2000
WHERE account_id = 1;

COMMIT;
SELECT balance FROM accounts WHERE account_id = 1;
UPDATE accounts SET balance = 1000 WHERE account_id = 1;
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT balance FROM accounts WHERE account_id = 1;
