# SQL
                          #                       SQL Final Exam

1.	Each employee with their current manager and department. Show employee number, name, manager number, manager name, and department name. Only include current employees and current managers.

2.	List all departments in descending order based on the difference between the maximum and minimum current salaries of actively working employees. Consider only employees who are currently working in that department and use only their current salaries.

3.	List employees who worked in multiple departments, showing their employee number, name, each job title in separate rows, and the total number of departments.

4.	Show each customer and how much tax they paid in total.

5.	Find the top 5 best-selling products using window functions. Include all products that are tied in total quantity sold.

6.	List all orders along with the titles of the products in each order and the quantity of each product ordered.

7.	Find the largest city by population in each country.

8.	Find the most spoken language in the world.

9.	Find countries with more than one official language.

10.	Show all employees older than 50 who are actively working, along with their current job title.

                                               # Questions

    1.	SELECT 
    de.emp_no,
    CONCAT(e.first_name, ' ', e.last_name) AS employee_name,
    m.emp_no AS manager_no,
    CONCAT(m.first_name, ' ', m.last_name) AS manager_name,
    d.dept_name
FROM employees e
JOIN dept_emp de ON e.emp_no = de.emp_no AND de.to_date = '9999-01-01'
JOIN departments d ON de.dept_no = d.dept_no
JOIN dept_manager dm ON d.dept_no = dm.dept_no AND dm.to_date = '9999-01-01'
JOIN employees m ON dm.emp_no = m.emp_no
WHERE de.to_date = '9999-01-01';

2.	SELECT 
    d.dept_name,
    MAX(s.salary) - MIN(s.salary) AS diff_salary
FROM departments d
JOIN dept_emp de ON d.dept_no = de.dept_no
JOIN salaries s ON de.emp_no = s.emp_no
GROUP BY d.dept_name
ORDER BY diff_salary DESC;

3.	SELECT 
    e.emp_no,
    CONCAT(e.first_name, ' ', e.last_name) AS name,
    t.title
FROM employees e
JOIN dept_emp de ON e.emp_no = de.emp_no
JOIN titles t ON e.emp_no = t.emp_no;

4.	SELECT 
    c.customerid,
    CONCAT(c.firstname, ' ', c.lastname) AS customer_name
FROM customers c
ORDER BY c.customerid;

5.	 SELECT p.product_name, SUM(od.quantity)
FROM products p
JOIN order_details od ON p.product_id = od.product_id
GROUP BY p.product_name;

6.	SELECT 
     o.order_id,
     p.product_name,
     od.quantity
 FROM orders o
 JOIN order_details od ON o.order_id = od.order_id
 JOIN products p ON od.product_id = p.product_id;


7.	SELECT c.country_name, ct.city_name, ct.population
FROM countries c
JOIN cities ct ON c.country_id = ct.country_id;

8.	SELECT 
    language,
    SUM(population) AS total_speakers
FROM country_languages
GROUP BY language
ORDER BY total_speakers DESC
LIMIT 1;


9.   SELECT 
    c.country_name,
    COUNT(*) AS official_lang_count
FROM country_languages cl
JOIN countries c ON cl.country_id = c.country_id
WHERE cl.is_official = 'T'
GROUP BY c.country_name
HAVING COUNT(*) > 1;

10. SELECT 
    e.emp_no,
    CONCAT(e.first_name, ' ', e.last_name) AS name,
    t.title
FROM employees e
JOIN titles t ON e.emp_no = t.emp_no AND t.to_date = '9999-01-01'
WHERE e.to_date = '9999-01-01'
  AND TIMESTAMPDIFF(YEAR, e.birth_date, CURDATE()) > 50;





