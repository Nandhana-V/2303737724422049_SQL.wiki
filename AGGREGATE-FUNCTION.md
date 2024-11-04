# COUNT
SELECT COUNT(*) AS total_prescriptions FROM PrescriptionRecords;

![Screenshot 2024-11-04 154447](https://github.com/user-attachments/assets/02f44190-7233-40cc-9fba-b014844753ef)

# SUM
SELECT SUM(CAST(SUBSTRING(dosage, 1, LENGTH(dosage) - 3) AS INT)) AS total_dosage 
FROM PrescriptionRecords;

![Screenshot 2024-11-04 154635](https://github.com/user-attachments/assets/fad08dce-d2fc-4159-95f0-2125e0ca2041)

# AVERAGE

SELECT AVG(CAST(SUBSTRING(dosage, 1, LENGTH(dosage) - 3) AS INT)) AS average_dosage
FROM PrescriptionRecords;

![Screenshot 2024-11-04 154723](https://github.com/user-attachments/assets/cbe2e286-54ad-492e-8af0-416bd0704b9c)

# MAXIMUM
SELECT 
    MAX(CAST(SUBSTRING(dosage, 1, LENGTH(dosage) - 3) AS INT)) AS max_dosage
FROM PrescriptionRecords;

![Screenshot 2024-11-04 154851](https://github.com/user-attachments/assets/d7ee81dc-e92b-4ef8-8f0c-ed35e3b67d2f)

# MINIMUM
SELECT 
    MIN(CAST(SUBSTRING(dosage, 1, LENGTH(dosage) - 3) AS INT)) AS min_dosage
FROM PrescriptionRecords;

![Screenshot 2024-11-04 155239](https://github.com/user-attachments/assets/aff02ba0-4477-4c2c-9610-c8667c716857)

