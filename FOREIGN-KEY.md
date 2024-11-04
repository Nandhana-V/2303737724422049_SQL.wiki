CREATE TABLE Pharmacies (
    PharmacyID INT PRIMARY KEY,
    PharmacyName VARCHAR(50),
    Location VARCHAR(100)
);

CREATE TABLE Pharmacists (
    PharmacistID INT PRIMARY KEY,
    Name VARCHAR(50),
    PharmacyID INT,
    FOREIGN KEY (PharmacyID) REFERENCES Pharmacies(PharmacyID)
);

INSERT INTO Pharmacies (PharmacyID, PharmacyName, Location) VALUES 
(1, 'City Pharmacy', '123 Main St, Springfield'), 
(2, 'Health Plus Pharmacy', '456 Elm St, Springfield'), 
(3, 'Wellness Pharmacy', '789 Oak St, Springfield');

INSERT INTO Pharmacists (PharmacistID, Name, PharmacyID) VALUES 
(1, 'Alice Johnson', 1), 
(2, 'Bob Smith', 2), 
(3, 'Charlie Brown', NULL),  -- Charlie is not assigned to any pharmacy
(4, 'David Wilson', 1), 
(5, 'Eve Davis', 3);

SELECT * FROM Pharmacists;

![Screenshot 2024-11-04 155439](https://github.com/user-attachments/assets/92a3fb9e-04f5-4460-899e-cd04b3cf85b8)

