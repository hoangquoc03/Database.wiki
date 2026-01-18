---
INSERT INTO patients (patient_id, full_name, phone, city, symptoms) VALUES
(1, 'Nguyen Van An', '0901234567', 'Ha Noi', 'Headache, fever'),
(2, 'Tran Thi Binh', '0912345678', 'Da Nang', 'Stomach pain'),
(3, 'Le Minh Chau', '0923456789', 'Ho Chi Minh', 'Cough, sore throat'),
(4, 'Pham Quoc Dung', '0934567890', 'Can Tho', 'Back pain'),
(5, 'Vo Thi Hoa', '0945678901', 'Hai Phong', 'High blood pressure');

INSERT INTO doctors (doctor_id, full_name, department) VALUES
(1, 'Dr. Nguyen Minh', 'Internal Medicine'),
(2, 'Dr. Tran Hoang', 'Gastroenterology'),
(3, 'Dr. Le Thu', 'ENT'),
(4, 'Dr. Pham Long', 'Orthopedics'),
(5, 'Dr. Vo Lan', 'Cardiology');

INSERT INTO appointments (appointment_id, patient_id, doctor_id, appointment_date, diagnosis, fee) VALUES
(1, 1, 1, '2025-01-02', 'Flu', 300000),
(2, 2, 2, '2025-01-03', 'Gastritis', 400000),
(3, 3, 3, '2025-01-04', 'Throat infection', 350000),
(4, 4, 4, '2025-01-05', 'Muscle strain', 500000),
(5, 5, 5, '2025-01-06', 'Hypertension', 600000),
(6, 1, 3, '2025-01-07', 'Cold', 250000),
(7, 2, 1, '2025-01-08', 'Food poisoning', 450000),
(8, 3, 2, '2025-01-09', 'Stomach ulcer', 550000),
(9, 4, 5, '2025-01-10', 'Heart checkup', 700000),
(10, 5, 4, '2025-01-11', 'Joint pain', 480000);
---
-- 2 --
CREATE INDEX idx_patients_phone
ON patients USING BTREE (phone);

CREATE INDEX idx_patients_city
ON patients USING HASH (city);

CREATE INDEX idx_patients_symptoms
ON patients USING GIN (symptoms);

CREATE INDEX idx_appointments_fee
ON appointments USING GIST (fee);
---
-- 3 --
CREATE INDEX idx_appointments_date
ON appointments (appointment_date);

CLUSTER appointments USING idx_appointments_date;
---
-- 4 --
CREATE VIEW top_3_patients_by_fee AS
SELECT
    p.patient_id,
    p.full_name,
    SUM(a.fee) AS total_fee
FROM patients p
JOIN appointments a ON p.patient_id = a.patient_id
GROUP BY p.patient_id, p.full_name
ORDER BY total_fee DESC
LIMIT 3;

CREATE VIEW doctor_appointment_count AS
SELECT
    d.doctor_id,
    d.full_name,
    COUNT(a.appointment_id) AS total_appointments
FROM doctors d
LEFT JOIN appointments a ON d.doctor_id = a.doctor_id
GROUP BY d.doctor_id, d.full_name;
---
-- 5 --
CREATE VIEW patient_city_view AS
SELECT patient_id, full_name, city
FROM patients;
select * from patient_city_view;
UPDATE patient_city_view
SET city = 'Hue'
WHERE patient_id = 1;

