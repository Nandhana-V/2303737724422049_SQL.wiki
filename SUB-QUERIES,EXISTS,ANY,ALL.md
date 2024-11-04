
SELECT Name 
FROM Pharmacists 
WHERE PharmacyID = (SELECT PharmacyID FROM Pharmacies WHERE PharmacyName = 'City Pharmacy');


![Screenshot 2024-11-04 190255](https://github.com/user-attachments/assets/4853279a-04bf-4a31-8209-cdbe58bd0f7b)

# EXISTS
SELECT 
    CASE 
        WHEN EXISTS (SELECT * FROM Pharmacists WHERE PharmacyID = (SELECT PharmacyID FROM Pharmacies WHERE PharmacyName = 'Health Plus Pharmacy')) 
        THEN 'Yes' 
        ELSE 'No' 
    END AS PharmacistsAtHealthPlus;

![Screenshot 2024-11-04 190352](https://github.com/user-attachments/assets/f7519d75-10cc-4828-8f20-65df00947654)







