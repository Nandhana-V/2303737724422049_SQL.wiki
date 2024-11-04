# CREATE VIEW
CREATE VIEW PharmacistDetails AS
SELECT p.PharmacistID, p.Name, ph.PharmacyName, ph.Location
FROM Pharmacists p
LEFT JOIN Pharmacies ph ON p.PharmacyID = ph.PharmacyID;

SELECT * FROM PharmacistDetails
WHERE PharmacyName = 'City Pharmacy';
![Screenshot 2024-11-04 205904](https://github.com/user-attachments/assets/84e5a26a-e70f-498c-a9e3-79aa203a85a8)
