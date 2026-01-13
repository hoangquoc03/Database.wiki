INSERT INTO Product (name, category, price, stock) VALUES
('Laptop Dell', 'Điện tử', 15000000, 10),
('Điện thoại Samsung', 'Điện tử', 9000000, 25),
('Tai nghe Bluetooth', 'Điện tử', 1200000, 50),
('Bàn học', 'Nội thất', 2000000, 15),
('Chuột không dây', 'Điện tử', 500000, 100);
---
SELECT * FROM Product;
---
SELECT *
FROM Product
ORDER BY price DESC
LIMIT 3;
---
SELECT *
FROM Product
WHERE category = 'Điện tử'
  AND price < 10000000;
---
SELECT *
FROM Product
ORDER BY stock ASC;
