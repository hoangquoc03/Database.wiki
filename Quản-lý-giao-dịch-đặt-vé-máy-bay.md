---
begin;
update flights
set available_seats = available_seats -1
where flight_name = 'VN123';
INSERT INTO bookings (flight_id, customer_name)
SELECT flight_id, 'Nguyen Van A'
FROM flights
WHERE flight_name = 'VN123';
commit;
---
SELECT * FROM flights WHERE flight_name = 'VN123';
SELECT * FROM bookings;
ROLLBACK;
---
SELECT flight_name, available_seats
FROM flights
WHERE flight_name = 'VN123';
SELECT * FROM bookings;

---