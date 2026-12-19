# DQL-proj
1- SELECT * FROM Customer;

2-SELECT product_name, category 
  FROM Product 
  WHERE Price BETWEEN 5000 AND 10000; 

3- SELECT * FROM Product ORDER BY Price DESC;

4- SELECT 
    COUNT(*) AS total_orders, 
    AVG(total_amount) AS average_amount, 
    MAX(total_amount) AS highest_amount, 
    MIN(total_amount) AS lowest_amount 
   FROM Orders;

5-SELECT Product_id, COUNT(*) AS number_of_orders 
   FROM Orders 
   GROUP BY Product_id;

6-SELECT Customer_id 
   FROM Orders 
   GROUP BY Customer_id 
   HAVING COUNT(*) > 2;

7-SELECT MONTH(OrderDate) AS month, 
    COUNT(*) AS number_of_orders 
    FROM Orders WHERE YEAR(OrderDate) = 2020 
	GROUP BY MONTH(OrderDate);

8-SELECT P.product_name, C.customer_Name, O.OrderDate FROM Orders O
  JOIN Product P ON O.Product_id = P.Product_id
  JOIN Customer C ON O.Customer_id = C.Customer_id;

9-SELECT * FROM Orders 
  WHERE OrderDate = DATE_SUB(CURDATE(), INTERVAL 3 MONTH);

10-SELECT Customer_id FROM Customer 
   WHERE Customer_id NOT IN (
     SELECT DISTINCT Customer_id FROM Orders
   );


    
  
