# So sánh thời gian truy vấn trước và sau khi tạo Index (dùng EXPLAIN ANALYZE)

EXPLAIN ANALYZE
SELECT * FROM book
WHERE genre = 'Thiếu nhi';
Planning Time: 0.203 ms
Execution Time: 0.098 ms


CREATE INDEX idx_book_genre
ON book (genre); 
Planning Time: 2.786 ms
Execution Time: 0.076 ms
 CREATE INDEX idx_book_fts
ON book
USING GIN (to_tsvector('english', title || ' ' || description));


CLUSTER book USING idx_book_genre;

EXPLAIN ANALYZE
SELECT * FROM book
WHERE genre = 'Fantasy';
 B-tree index là lựa chọn hiệu quả nhất cho các truy vấn lọc dữ liệu theo cột genre bằng phép so sánh bằng hoặc phạm vi.
GIN index cho hiệu năng vượt trội trong các truy vấn tìm kiếm toàn văn trên title và description, đặc biệt với dữ liệu lớn.
Clustered index giúp tăng tốc các truy vấn đọc nhiều bản ghi liên tiếp có cùng genre nhờ tối ưu thứ tự lưu trữ vật lý.
Tuy nhiên, CLUSTER không được tự động duy trì và cần thực hiện lại sau nhiều thao tác INSERT hoặc UPDATE.
Hash index trong PostgreSQL không được khuyến khích vì chỉ hỗ trợ toán tử “=”, không dùng cho range query, ORDER BY và có ít lợi thế hơn B-tree trong hầu hết các trường hợp.
