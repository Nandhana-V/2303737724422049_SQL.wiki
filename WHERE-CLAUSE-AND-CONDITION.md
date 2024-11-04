# WHERE
SELECT * 
FROM Pharmacists 
WHERE Name = 'Alice Johnson';
![Screenshot 2024-11-04 203349](https://github.com/user-attachments/assets/5ffb96cc-1572-487c-8bb9-5f205c1369e3)


# AND
SELECT * FROM Pharmacists
WHERE PharmacyID = 1 AND Name = 'Alice Johnson';
![Screenshot 2024-11-04 203349](https://github.com/user-attachments/assets/eebc3b51-fa78-45c8-8a92-57d2031e3e76)

# OR
SELECT * FROM Pharmacists
WHERE PharmacyID = 1 OR Name = 'Charlie Brown';
![Screenshot 2024-11-04 203900](https://github.com/user-attachments/assets/b05e4792-b42c-48ca-9e25-9e869ce70ed6)

# NOT IN
SELECT * FROM Pharmacies
WHERE PharmacyID NOT IN (1, 2);
![Screenshot 2024-11-04 204019](https://github.com/user-attachments/assets/6e7f8b6c-0d79-4a2d-b743-cc16ce4d4fed)

# IN
SELECT * FROM Pharmacies
WHERE PharmacyID IN (1, 3);
![Screenshot 2024-11-04 204124](https://github.com/user-attachments/assets/a04a3724-5576-4dce-bede-95ada3159a94)

# LIKE
SELECT * FROM Pharmacies
WHERE PharmacyName LIKE 'Health%';
![Screenshot 2024-11-04 204233](https://github.com/user-attachments/assets/f9786770-9e39-441d-972b-192a48e0ecc8)

