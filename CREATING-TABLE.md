CREATE TABLE medications (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    quantity INT,
    price DECIMAL(5, 2)
);

INSERT INTO medications (id, name, quantity, price) VALUES
(1, 'Nandhana', 100, 5.99),
(2, 'Swetha', 150, 7.49),
(3, 'Abinithi', 200, 4.99),
(4, 'Srinithi', 75, 12.99),
(5, 'Civi', 50, 9.99),
(6, 'Naveen', 80, 11.49),
(7, 'Naveena', 60, 14.99),
(8, 'Ravi', 90, 8.99);

SELECT * FROM medications;

![Screenshot 2024-11-04 152502](https://github.com/user-attachments/assets/1b1b7f3a-7b17-4a95-9bfd-34e8e31e6c10)


SELECT name, price FROM medications;

![Screenshot 2024-11-04 152724](https://github.com/user-attachments/assets/b9e17282-64ed-4580-85c5-6f181e038c97)


SELECT * FROM medications WHERE quantity > 100;

![Screenshot 2024-11-04 152812](https://github.com/user-attachments/assets/dc9fc0a7-1c1d-42dc-883a-3bbf4d3fb43a)


SELECT COUNT(*) AS total_medications FROM medications;

![Screenshot 2024-11-04 152902](https://github.com/user-attachments/assets/a4bf9e28-addb-4e6f-a490-00812cf677d4)


SELECT * FROM medications WHERE quantity BETWEEN 50 AND 100;

![Screenshot 2024-11-04 152902](https://github.com/user-attachments/assets/4761b0a2-9539-4a95-943a-222c9dad59c3)






