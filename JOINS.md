# INNER JOIN
SELECT * FROM Pharmacies;
SELECT 
    p.PharmacistID, 
    p.Name AS PharmacistName, 
    ph.PharmacyName, 
    ph.Location
FROM 
    Pharmacists p
INNER JOIN 
    Pharmacies ph ON p.PharmacyID = ph.PharmacyID;

![Screenshot 2024-11-04 185328](https://github.com/user-attachments/assets/7221824b-326d-4e10-8072-58c74446bc96)

## LEFT JOIN
SELECT 
    p.PharmacistID, 
    p.Name AS PharmacistName, 
    ph.PharmacyName, 
    ph.Location
FROM 
    Pharmacists p
LEFT JOIN 
    Pharmacies ph ON p.PharmacyID = ph.PharmacyID;

![Screenshot 2024-11-04 185244](https://github.com/user-attachments/assets/4e911406-20c8-41a0-b09f-18a57f71f58f)


### CROSS JOIN
SELECT 
    p.PharmacistID, 
    p.Name AS PharmacistName, 
    ph.PharmacyName, 
    ph.Location
FROM 
    Pharmacists p
CROSS JOIN 
    Pharmacies ph;

![Screenshot 2024-11-04 185448](https://github.com/user-attachments/assets/d8a5d609-48bf-4940-8979-4016d81877b0)

