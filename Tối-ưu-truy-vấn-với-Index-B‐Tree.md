
CREATE TABLE Orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    order_date DATE NOT NULL,
    total_amount DECIMAL(15,2) NOT NULL
);
INSERT INTO Orders (customer_id, order_date, total_amount)
VALUES
(1, '2025-01-01', 150000),
(1, '2025-01-05', 320000),
(2, '2025-01-03', 500000),
(3, '2025-01-10', 120000),
(2, '2025-01-15', 760000),
(1, '2025-02-01', 980000);

create index ind_customer_id
on Orders(customer_id);

select *
from Orders 
where customer_id = 1;