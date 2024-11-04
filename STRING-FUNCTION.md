# LENGTH
SELECT patient_name, LENGTH(patient_name) AS name_length FROM PrescriptionRecords;

![Screenshot 2024-11-04 155655](https://github.com/user-attachments/assets/cb0df903-377f-4d03-91cd-0f51570e78d5)


# UPPERCASE
SELECT medication_name, UPPER(medication_name) AS medication_upper 
FROM PrescriptionRecords;

![Screenshot 2024-11-04 181631](https://github.com/user-attachments/assets/040e40e0-880c-4380-b0a6-a5942cf8554e)

# LOWERCASE
SELECT patient_name, LOWER(patient_name) AS patient_lower
FROM PrescriptionRecords;

![Screenshot 2024-11-04 181727](https://github.com/user-attachments/assets/1e7dd5ff-d857-42db-865c-5a1b37bbef1f)

# SUBSTRING
SELECT dosage, SUBSTRING(dosage, 1, LENGTH(dosage) - 3) AS numeric_dosage
FROM PrescriptionRecords;

![Screenshot 2024-11-04 181912](https://github.com/user-attachments/assets/a4079db4-c1df-41a7-b75f-543d1a50b538)

# TRIM
SELECT patient_name, TRIM(patient_name) AS trimmed_patient_name
FROM PrescriptionRecords;

![Screenshot 2024-11-04 182004](https://github.com/user-attachments/assets/959cd004-3d31-4638-a002-78c839ce2c95)



