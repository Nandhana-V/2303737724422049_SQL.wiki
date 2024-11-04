CREATE TABLE PrescriptionRecords (
    prescription_id INT PRIMARY KEY,
    patient_name VARCHAR(100),
    medication_name VARCHAR(50),
    prescription_date DATE DEFAULT CURRENT_DATE,
    dosage VARCHAR(20)
);

INSERT INTO PrescriptionRecords (prescription_id, patient_name, medication_name, dosage) VALUES
(1, 'John Doe', 'Aspirin', '500 mg'),
(2, 'Jane Smith', 'Ibuprofen', '200 mg'),
(3, 'Emily Johnson', 'Paracetamol', '650 mg'),
(4, 'Michael Brown', 'Amoxicillin', '250 mg'),
(5, 'Sarah Davis', 'Metformin', '500 mg');

SELECT * FROM PrescriptionRecords;

![Screenshot 2024-11-04 153437](https://github.com/user-attachments/assets/22a086e1-fd18-4b31-9b74-a4d0cc976634)


# DISTINCT
SELECT DISTINCT patient_name, medication_name FROM PrescriptionRecords

![Screenshot 2024-11-04 153532](https://github.com/user-attachments/assets/def7b90b-946e-4e5a-a9ab-db62451c2174)


SELECT DISTINCT dosage FROM PrescriptionRecords

![Screenshot 2024-11-04 153626](https://github.com/user-attachments/assets/5a79d5be-0609-4479-9223-fe2a5443af68)


# ORDER BY
SELECT *FROM PrescriptionRecords ORDER BY prescription_date;

![Screenshot 2024-11-04 153719](https://github.com/user-attachments/assets/c5a12fdd-5fab-4f04-b9b7-c5b76d47be9e)


SELECT *FROM PrescriptionRecords ORDER BY prescription_date DESC;

![Screenshot 2024-11-04 153843](https://github.com/user-attachments/assets/bef0dc27-a405-47f5-b86f-867ec6221a6c)


SELECT *FROM PrescriptionRecords ORDER BY 
    CASE medication_name
        WHEN 'Aspirin' THEN 1
        WHEN 'Ibuprofen' THEN 2
        WHEN 'Paracetamol' THEN 3
        WHEN 'Amoxicillin' THEN 4
        WHEN 'Metformin' THEN 5
        ELSE 6
    END;

![Screenshot 2024-11-04 154014](https://github.com/user-attachments/assets/03e417a9-855c-4169-b672-1306c2db6f71)



