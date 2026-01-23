create table products (
id serial primary key,
name varchar(100) not null,
price numeric(10,2),
last_modified date
);
---
INSERT INTO products (name, price, last_modified)
VALUES
('Laptop Dell Inspiron', 1500.00, '2025-01-10'),
('Chuột Logitech', 25.50, '2025-01-12'),
('Bàn phím cơ Keychron', 120.99, '2025-01-15'),
('Màn hình Samsung 24 inch', 220.00, '2025-01-18'),
('Tai nghe Sony', 89.90, '2025-01-20');

---
create or replace function update_late_modified()
returns trigger
language plpgsql
as $$
begin
    NEW.last_modified := CURRENT_DATE;
    RETURN NEW;
end;
$$;
---

CREATE TRIGGER trg_update_last_modified 
BEFORE UPDATE 
ON products
FOR EACH ROW
EXECUTE FUNCTION update_late_modified();
---
UPDATE products
SET price = 1600.00
WHERE id = 1;

SELECT * FROM products WHERE id = 1;

---
