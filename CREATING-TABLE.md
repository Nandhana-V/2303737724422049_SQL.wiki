CREATE TABLE pharmacy_staff (
    staff_id INT PRIMARY KEY,
    name VARCHAR(30) NOT NULL,
    role VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    license_number VARCHAR(15) UNIQUE
);

INSERT INTO pharmacy_staff (staff_id, name, role, salary, license_number) VALUES
(1, 'Nandhana', 'Pharmacist', 120000, 'PHARM123456'),
(2, 'Swetha', 'Pharmacy Technician', 80000, 'TECH987654'),
(3, 'Abinithi', 'Pharmacy Manager', 150000, 'MANAGER654321');

SELECT * FROM pharmacy_staff;

![Screenshot 2024-11-04 151419](https://github.com/user-attachments/assets/0b49f372-3431-406b-928f-4644db9a4e07)



