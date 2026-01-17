---
-- 1 --
EXPLAIN ANALYZE
select * from post
where content like 'Hello PostgreSQL!'

CREATE INDEX idx_post_lower_content
ON post (LOWER(content));

EXPLAIN ANALYZE
SELECT *
FROM post
WHERE LOWER(content) LIKE '%postgres%';

-- 2 --
CREATE INDEX idx_post_tags_gin
ON post
USING GIN (tags);

EXPLAIN ANALYZE
SELECT *
FROM post
WHERE tags @> ARRAY['postgres'];

-- 3 --
EXPLAIN ANALYZE
SELECT *
FROM post
WHERE created_at >= NOW() - INTERVAL '7 days';

CREATE INDEX idx_post_recent_7_days
ON post (created_at)
WHERE created_at >= NOW() - INTERVAL '7 days';
-- 4 --
EXPLAIN ANALYZE
SELECT *
FROM post
WHERE user_id IN (2,3,4)
ORDER BY created_at DESC
LIMIT 20;

CREATE INDEX idx_post_user_created_desc
ON post (user_id, created_at DESC);
