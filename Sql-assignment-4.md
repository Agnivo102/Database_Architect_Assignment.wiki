# Write a query to display employee names and their department names.

Select e.first_name || ' ' || e.last_name name, d.department_name from employees e inner join departments d on e.department_id = d.department_id;
<img width="1899" height="622" alt="image" src="https://github.com/user-attachments/assets/64d8959b-5b16-40ac-beb3-0e3b9f501640" />


# 2. Display employee name, job title, and department name for all employees.

Select e.first_name || ' ' || e.last_name name,  e.job_id, d.department_name from employees e inner join departments d on e.department_id = d.department_id;
<img width="1896" height="598" alt="image" src="https://github.com/user-attachments/assets/78e6d9d4-adc7-4bbe-b728-ccf4598e131c" />


# 3. List all employees who do not belong to any department.

Select first_name || ' ' || last_name name from employees where department_id is null;
<img width="1467" height="153" alt="image" src="https://github.com/user-attachments/assets/f851a1a0-af23-4852-82db-ede2044e8f5a" />


4. Write a query to show department names along with the city they are located in.


Select d.department_name, l.city from departments d, locations l where d.location_id = l.location_id;
<img width="1659" height="570" alt="image" src="https://github.com/user-attachments/assets/42b8f130-5cbd-4da7-b7ae-4ada519364dc" />



# 5. Display employee name, manager name, and department name.

Select e.first_name || ' ' || e.last_name name, m.first_name || ' ' || m.last_name manager, d.department_name from employees e, employees m, departments d where m.employee_id = e.manager_id and e.department_id = d.department_id;
<img width="1893" height="671" alt="image" src="https://github.com/user-attachments/assets/9ae4664e-335d-4941-acf6-4205828f8253" />


# 6. List all employees who work in the same department as their manager.

Select e.first_name || ' ' || e.last_name "Same department as Manager" from employees e, employees m where m.employee_id = e.manager_id and m.department_id = e.department_id;
<img width="1897" height="956" alt="image" src="https://github.com/user-attachments/assets/29a35dba-3f22-48f9-bb5b-36f46a320222" />


# 7. Show employees whose salary is greater than their manager’s salary.

Select e.first_name || ' ' || e.last_name employee, e.salary "Employee Salary", m.first_name || ' ' || m.last_name manager, m.salary "Manager Salary" from employees e inner join employees m on e.manager_id = m.employee_id and e.salary > m.salary;
<img width="1900" height="261" alt="image" src="https://github.com/user-attachments/assets/24c43987-d6cf-4191-a55f-95473e912aef" />


# 8. Display department name and the number of employees in each department.

Select d.department_name, count(e.employee_id) number from departments d inner join employees e on d.department_id = e.department_id group by d.department_name order by count(e.employee_id);

# 9. Write a query to show employees and their job grades based on salary range 
(assume job grades table exists or simulate using CASE). 

?



# 10. List all departments, including those with no employees.


Select d.department_name, count(e.employee_id) number from employees e right outer join departments d on e.department_id = d.department_id;


# 11. Display employees hired after their manager was hired.

Select e.first_name || ' ' || e.last_name "Hired after Manager" from employees e, employees m where m.employee_id = e.manager_id and m.hire_date < e.hire_date;

# 12. Show employee name, department name, country name, and region name.


Select e.first_name || ' ' || e.last_name name, d.department_name, l.city, l.region from employees e, departments d, location l where e.department_id = d.department_id and d.location_id = l.location_id;

# 13. Write a query to find employees working in the ‘Sales’ department along with their 
location.

Select e.first_name || ' ' || e.last_name names, l.city, l.region from employees e inner join departments d on e.department_id = d.department_id inner join location l on l.location_id = d.location_id where d.department_name like 'Sales';

# 14. List employees whose department is located in the same city as their manager’s 
department.


Select emp.first_name || ' ' || emp.last_name "Same city as manager department", emp.city_emp "Employee City", man.first_name || ' ' || man.last_name "Same city as subbordinate", man.city_man "Manager city" from (select e.employee_id id_emp, l.city city_emp, e.manager_id man_id from employees e, departments d, location l where e.department_id = d.department_id and d.location_id = l.location_id) emp inner join (select e.employee_id id_man, l.city city_man from employees e, departments d, location l where e.department_id = d.department_id and d.location_id = l.location_id) on emp.man_id = id_man where emp.city_emp = man.city_man;


# 15. Display department name, average salary, and maximum salary in each 
department.

Select d.department_name, avg(e.salary), max(e.salary) from employees e inner join departments d on e.department_id = d.department_id group by d.department_name;


# 16. Write a query to show employees who do not have a manager.

Select first_name || ' ' || last_name name from employees where manager_id is null;

17. Display job title and total salary paid for each job role.

Select job_id, sum(salary) from employees group by job_id;


# 18. List employees working in departments located in the United States.

Select e.first_name || ' ' || e.last_name "United states working: from employees e, departments d, location l where e.department_id = d.department_id and d.location_id = l.location_id and l.region like 'United states';


# 19. Write a query to display employees and their previous job history (use JOB_HISTORY
table).

Select e.employee_id, e.first_name || ' ' || e.last_name name, j.history from employees e inner join job_history j on e.employee_id = j.employee_id;


# 20. Display employees who changed jobs within the same department.



