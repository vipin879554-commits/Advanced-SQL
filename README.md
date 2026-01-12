Products(ProductID, ProductName, Category, Price)
Sales(SaleID, ProductID, Quantity, SaleDate)
# Question 6: Write a CTE to calculate total revenue for each product and return only products where revenue > 3000.
sql
Copy code
WITH RevenueCTE AS (
    SELECT p.ProductID,
           p.ProductName,
           SUM(p.Price * s.Quantity) AS Revenue
    FROM Products p
    JOIN Sales s
    ON p.ProductID = s.ProductID
    GROUP BY p.ProductID, p.ProductName
)
SELECT *
FROM RevenueCTE
WHERE Revenue > 3000;
# Question 7: Create a view named vw_CategorySummary showing Category, TotalProducts, AveragePrice.
sql
Copy code
CREATE VIEW vw_CategorySummary AS
SELECT Category,
       COUNT(*) AS TotalProducts,
       AVG(Price) AS AveragePrice
FROM Products
GROUP BY Category;
# Question 8: Create an updatable view and update the price of ProductID = 1 using the view.
sql
Copy code
CREATE VIEW vw_ProductBasic AS
SELECT ProductID, ProductName, Price
FROM Products;
sql
Copy code
UPDATE vw_ProductBasic
SET Price = 1500
WHERE ProductID = 1;
# Question 9: Create a stored procedure that accepts a category name and returns all products of that category.
sql
Copy code
DELIMITER $$

CREATE PROCEDURE GetProductsByCategory(IN cat_name VARCHAR(50))
BEGIN
    SELECT *
    FROM Products
    WHERE Category = cat_name;
END $$

DELIMITER ;
# Question 10: Create an AFTER DELETE trigger that archives deleted product rows.
sql
Copy code
CREATE TABLE ProductArchive (
    ProductID INT,
    ProductName VARCHAR(100),
    Category VARCHAR(50),
    Price DECIMAL(10,2),
    DeletedAt TIMESTAMP
);
sql
Copy code
DELIMITER $$

CREATE TRIGGER trg_after_delete_products
AFTER DELETE ON Products
FOR EACH ROW
BEGIN
    INSERT INTO ProductArchive
    VALUES (
        OLD.ProductID,
        OLD.ProductName,
        OLD.Category,
        OLD.Price,
        NOW()
    );
END $$

DELIMITER ;
