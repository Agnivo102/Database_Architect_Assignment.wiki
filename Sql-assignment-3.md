# Display employee full name by concatenating FIRST_NAME and LAST_NAME.

Select concat(first_name, lpad(last_name, length(last_name) +1)) name from employees;
<img width="1124" height="442" alt="image" src="https://github.com/user-attachments/assets/a2cddfac-b627-43b5-93a4-06a68797c962" />


# Show employee FIRST_NAME in uppercase and LAST_NAME in lowercase.

Select upper(first_name), lower(last_name) from employees;
<img width="1054" height="413" alt="image" src="https://github.com/user-attachments/assets/cb7ccd9a-f5a1-42c3-be58-7a2ad9aa8222" />


# Display employee names whose FIRST_NAME length > 6.

Select first_name || ' ' || last_name names from employees where length(first_name) > 6;
<img width="1128" height="419" alt="image" src="https://github.com/user-attachments/assets/ad6bf0e5-9f15-4ab7-833a-9c84b2759dba" />


# 4. Show employee details with annual salary.

Select employee_id, first_name || ' ' || last_name names, salary, department_id, salary *12 "Annual Salary" from employees;
<img width="1801" height="647" alt="image" src="https://github.com/user-attachments/assets/3ebe1d10-2e48-49d4-91f1-aa39153a0f88" />


# 5. Display employees whose commission is NULL.

Select * from employees where commission_pct is null;

<img width="1920" height="725" alt="image" src="https://github.com/user-attachments/assets/7936c1e5-f63c-4e7f-9143-eaebaf31e58f" />


# 6. Show employees with commission amount, replacing NULL with 0.


Select employee_id, first_name || ' ' || last_name names, salary, nvl(commission_pct, 0) from employees;


# 7. Display employee email IDs with @sha-infotech.com appended.


Select concat(email, '@sha-infotech.com') from employees;

# 8. Display employees hired in the year 2005.

Select * from employees where to_char(hire_date, 'yyyy') like '2005';


# 9. Display employees with rounded salary to nearest hundred.

Select employee_id, first_name || ' ' || last_name names, salary,  round(salary, -3) from employees;


# 10. Show employee details along with experience in years.

Select employee_id, first_name || ' ' || last_name names, salary, extract(year from sysdate) - extract(year from hire_date) Experience from employees;


# 11. Find the number of employees in each department

Select department_id, count(*) from employees group by department_id;


# 12. Display department-wise average salary.


Select department_id, avg(salary) from employees group by department_id;

# 13. Show maximum salary in each department.

Select department_id, max(salary) from employees group by department_id;



# 14. Find departments having more than 5 employees.


Select department_id, count(*) from employees group by department_id having count(*) > 5;


# 15. Display department-wise total salary expense.


Select department_id, sum(salary) "Total Salary Expense" from employees group by department_id;


# 16. Find job-wise average salary.


Select job_id, avg(salary) from employees group by job_id;


# 17. Show departments where average salary > 8000.


Select department_id, avg(salary) from employees group by department_id having avg(salary) > 8000;


# 18. Display minimum and maximum salary for each job_id.

Select job_id, max(salary), min(salary) from employees group by job_id;


# 19. Display employees who earn more than the average salary.

Select employee_id, first_name || ' ' || last_name names from employees where salary > avg(salary);




# 20. Find employees earning maximum salary in the company. 

Select employee_id, first_name || ' ' || last_name name from employees where salary = (select max(salary) from employees);




# 21. Display employees who earn more than their department’s average salary.


Select employee_id, first_name || ' ' || last_name names, department_id from employees, (select department_id deptno, avg(salary) from employees group by department_id) where department_id = deptno and salary > sal;


# 22. Find employees working in the same department as Steven King.

Select employee_id, first_name || ' ' || last_name names from employees where department_id = (Select department_id from employees where first_name || ' ' || last_name like 'Steven King');


# 23. Display employees who have the same job as employee 102.


Select employee_id, first_name || ' ' || last_name names from employees where job_id  = (Select job_id from employees where employee_id = 102);

# 24. Find employees whose salary is greater than all employees in department 50.

Select employee_id, first_name || ' ' || last_name names from employees where salary > (select salary from employees where department_id =50);

# 25. Display employees who earn the second highest salary.


Select employee_id, first_name || ' ' || last_name names from employees where salary = (select max(salary) from employees where salary < (select max(salary) from employees));