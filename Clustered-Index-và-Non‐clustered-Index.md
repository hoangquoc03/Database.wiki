CREATE CLUSTERED INDEX idx_products_category
ON Products(category_id);

CREATE NONCLUSTERED INDEX idx_products_price
ON Products(price);

SELECT *
FROM Products
WHERE category_id = X
ORDER BY price;
