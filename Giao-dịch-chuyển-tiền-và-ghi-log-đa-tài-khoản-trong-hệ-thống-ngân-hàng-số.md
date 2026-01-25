BEGIN;

--------------------------------------------------
-- 1. Khóa tài khoản gửi (A)
--------------------------------------------------
SELECT balance, status
FROM accounts
WHERE account_id = 1
FOR UPDATE;

--------------------------------------------------
-- 2. Khóa tài khoản nhận (B)
--------------------------------------------------
SELECT balance, status
FROM accounts
WHERE account_id = 2
FOR UPDATE;

--------------------------------------------------
-- 3. Kiểm tra điều kiện hợp lệ
--------------------------------------------------
-- (kiểm tra thủ công bằng logic SQL)
-- Tài khoản gửi ACTIVE & đủ tiền
-- Tài khoản nhận ACTIVE

-- Trừ tiền tài khoản gửi
UPDATE accounts
SET balance = balance - 500.00
WHERE account_id = 1
  AND status = 'active'
  AND balance >= 500.00;

-- Nếu không có dòng nào bị update → lỗi
-- (thực tế backend sẽ kiểm tra ROW_COUNT)

--------------------------------------------------
-- 4. Cộng tiền tài khoản nhận
--------------------------------------------------
UPDATE accounts
SET balance = balance + 500.00
WHERE account_id = 2
  AND status = 'active';

--------------------------------------------------
-- 5. Ghi log giao dịch
--------------------------------------------------
INSERT INTO transactions (from_account, to_account, amount, status)
VALUES (1, 2, 500.00, 'COMPLETED');

--------------------------------------------------
-- 6. Hoàn tất giao dịch
--------------------------------------------------
COMMIT;
