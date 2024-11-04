CREATE TABLE pharmacy_employee(
    emp_id INT PRIMARY KEY,
    ename VARCHAR(30) NOT NULL,
    role VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    license_number VARCHAR(15) UNIQUE
);
INSERT INTO pharmacy_employee (emp_id, ename, role, salary, license_number) VALUES
(1, 'Aney', 'Pharmacist', 120000, 'PHARM123456'),
(2, 'Gayu', 'Pharmacy Technician', 80000, 'TECH987654'),
(3, 'Ram', 'Pharmacy Manager', 150000, 'MANAGER654321');

SELECT * FROM pharmacy_employee;
![Screenshot 2024-11-04 150416](https://github.com/user-attachments/assets/a4e44352-6618-4fa6-bcb3-40feb35af888)
