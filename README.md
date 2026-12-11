<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e5c50f06-dbc9-49da-832b-c68cf6dc996f" /># CausalShield-AI
CausalShield AI– Evidence-Driven Software Incident Detection, AI-Agent Security and Automated Recovery Platform




-- 1. Customer Dimension
CREATE TABLE Dim_Customer (
    Customer_ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Age INT,
    Gender VARCHAR(10),
    Income NUMERIC(10,2),
    City VARCHAR(50)
);

-- 2. Product Dimension
CREATE TABLE Dim_Product (
    Product_ID INT PRIMARY KEY,
    Product_Name VARCHAR(50),
    Category VARCHAR(50)
);

-- 3. Time Dimension
CREATE TABLE Dim_Time (
    Time_ID INT PRIMARY KEY,
    Sale_Date DATE,
    Day INT,
    Month INT,
    Year INT
);

-- 4. Fact Sales Table
CREATE TABLE Fact_Sales (
    Sale_ID INT PRIMARY KEY,
    Customer_ID INT REFERENCES Dim_Customer(Customer_ID),
    Product_ID INT REFERENCES Dim_Product(Product_ID),
    Time_ID INT REFERENCES Dim_Time(Time_ID),
    Quantity INT,
    Amount NUMERIC(10,2)
);





-- Copy customers from original table
INSERT INTO Dim_Customer
SELECT Customer_ID, Name, Age, Gender, Income, City
FROM Customer;

-- Insert products
INSERT INTO Dim_Product VALUES
(1, 'Laptop', 'Electronics'),
(2, 'Mobile', 'Electronics'),
(3, 'Shoes', 'Fashion'),
(4, 'Watch', 'Accessories'),
(5, 'Headphones', 'Electronics');

-- Insert dates
INSERT INTO Dim_Time VALUES
(1, '2026-01-10', 10, 1, 2026),
(2, '2026-02-15', 15, 2, 2026),
(3, '2026-03-20', 20, 3, 2026);







INSERT INTO Fact_Sales VALUES
(1,1,1,1,1,45000),
(2,2,2,1,2,30000),
(3,3,3,2,1,5000),
(4,4,4,2,1,3000),
(5,5,1,3,1,55000),
(6,6,5,3,2,4000),
(7,7,2,1,1,18000),
(8,8,3,2,2,10000),
(9,9,4,3,1,3500),
(10,10,5,1,1,2500);




SELECT * FROM Dim_Customer;
SELECT * FROM Dim_Product;
SELECT * FROM Dim_Time;
SELECT * FROM Fact_Sales;
