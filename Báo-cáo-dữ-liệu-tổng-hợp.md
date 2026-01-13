/* =====================================================
1. Lấy danh sách tất cả khách hàng (cũ + mới)
   KHÔNG trùng lặp (UNION)
===================================================== */
SELECT name, city
FROM OldCustomers
UNION
SELECT name, city
FROM NewCustomers;


/* =====================================================
2. Tìm khách hàng vừa thuộc OldCustomers
   vừa thuộc NewCustomers (INTERSECT)
===================================================== */
SELECT name, city
FROM OldCustomers
INTERSECT
SELECT name, city
FROM NewCustomers;


/* =====================================================
3. Tính số lượng khách hàng ở từng thành phố
   (gộp cả khách hàng cũ + mới)
===================================================== */
SELECT
    city,
    COUNT(*) AS total_customers
FROM (
    SELECT city FROM OldCustomers
    UNION ALL
    SELECT city FROM NewCustomers
) all_customers
GROUP BY city;


/* =====================================================
4. Tìm thành phố có nhiều khách hàng nhất
   (Subquery + MAX)
===================================================== */
SELECT city, total_customers
FROM (
    SELECT
        city,
        COUNT(*) AS total_customers
    FROM (
        SELECT city FROM OldCustomers
        UNION ALL
        SELECT city FROM NewCustomers
    ) all_customers
    GROUP BY city
) city_counts
WHERE total_customers = (
    SELECT MAX(total_customers)
    FROM (
        SELECT
            city,
            COUNT(*) AS total_customers
        FROM (
            SELECT city FROM OldCustomers
            UNION ALL
            SELECT city FROM NewCustomers
        ) all_customers
        GROUP BY city
    ) t
);
