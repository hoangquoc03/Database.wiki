/* =====================================================
1. Tính tổng doanh thu từng sản phẩm
   Hiển thị: product_name, total_sales
   total_sales = SUM(price * quantity)
===================================================== */
SELECT
    p.name AS product_name,
    SUM(p.price * od.quantity) AS total_sales
FROM Product p
INNER JOIN OrderDetail od
    ON p.id = od.product_id
GROUP BY p.name;


/* =====================================================
2. Tính doanh thu trung bình theo từng loại sản phẩm
===================================================== */
SELECT
    p.category,
    AVG(p.price * od.quantity) AS avg_revenue
FROM Product p
INNER JOIN OrderDetail od
    ON p.id = od.product_id
GROUP BY p.category;


/* =====================================================
3. Chỉ hiển thị các loại sản phẩm
   có doanh thu trung bình > 20,000,000
===================================================== */
SELECT
    p.category,
    AVG(p.price * od.quantity) AS avg_revenue
FROM Product p
INNER JOIN OrderDetail od
    ON p.id = od.product_id
GROUP BY p.category
HAVING AVG(p.price * od.quantity) > 20000000;


/* =====================================================
4. Hiển thị tên sản phẩm có doanh thu
   cao hơn doanh thu trung bình toàn bộ sản phẩm
   (Subquery)
===================================================== */
SELECT
    p.name AS product_name,
    SUM(p.price * od.quantity) AS total_sales
FROM Product p
INNER JOIN OrderDetail od
    ON p.id = od.product_id
GROUP BY p.name
HAVING SUM(p.price * od.quantity) > (
    SELECT AVG(product_revenue)
    FROM (
        SELECT SUM(p2.price * od2.quantity) AS product_revenue
        FROM Product p2
        INNER JOIN OrderDetail od2
            ON p2.id = od2.product_id
        GROUP BY p2.id
    ) sub
);


/* =====================================================
5. Liệt kê toàn bộ sản phẩm và số lượng bán được
   (kể cả sản phẩm chưa có đơn hàng)
===================================================== */
SELECT
    p.name AS product_name,
    COALESCE(SUM(od.quantity), 0) AS total_quantity_sold
FROM Product p
LEFT JOIN OrderDetail od
    ON p.id = od.product_id
GROUP BY p.name
ORDER BY p.name;
