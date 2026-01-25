---
BEGIN;

-- 1. Khóa tài khoản và kiểm tra số dư
SELECT balance
FROM accounts
WHERE account_id = 1
FOR UPDATE;

-- 2. Trừ tiền (chỉ khi đủ tiền)
UPDATE accounts
SET balance = balance - 200.00
WHERE account_id = 1
  AND balance >= 200.00;

-- 3. Ghi log giao dịch
INSERT INTO transactions (account_id, amount, trans_type)
VALUES (1, -200.00, 'WITHDRAW');

-- 4. Hoàn tất giao dịch
COMMIT;
---
SELECT * FROM accounts WHERE account_id = 1;
SELECT * FROM transactions WHERE account_id = 1;
---
BEGIN;

-- 1. Khóa và kiểm tra số dư
SELECT balance
FROM accounts
WHERE account_id = 1
FOR UPDATE;

-- 2. Trừ tiền
UPDATE accounts
SET balance = balance - 200.00
WHERE account_id = 1
  AND balance >= 200.00;

-- 3. Ghi log BỊ LỖI (sai account_id)
INSERT INTO transactions (account_id, amount, trans_type)
VALUES (999, -200.00, 'WITHDRAW');

-- ❌ LỖI xảy ra → rollback
ROLLBACK;
---