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
<img width="1131" height="587" alt="image" src="https://github.com/user-attachments/assets/45d1bfd6-53ae-4ac7-859d-8f6ec0ceda1c" />


# 7. Display employee email IDs with @sha-infotech.com appended.

Select concat(email, '@sha-infotech.com') from employees;
<img width="1045" height="495" alt="image" src="https://github.com/user-attachments/assets/1741705a-8b61-49b5-aed8-0247de813db4" />


# 8. Display employees hired in the year 2005.

Select * from employees where to_char(hire_date, 'yyyy') like '2005';
<img width="1920" height="864" alt="image" src="https://github.com/user-attachments/assets/4ceb2e36-9bee-4362-b1d0-ca1895945e84" />


# 9. Display employees with rounded salary to nearest hundred.

Select employee_id, first_name || ' ' || last_name names, salary,  round(salary, -2) from employees;
<img width="1631" height="809" alt="image" src="https://github.com/user-attachments/assets/6ffee453-3848-4911-af4e-b597be860c47" />


# 10. Show employee details along with experience in years.

Select employee_id, first_name || ' ' || last_name names, salary, extract(year from sysdate) - extract(year from hire_date) Experience from employees;
<img width="1899" height="764" alt="image" src="https://github.com/user-attachments/assets/9b49d63b-bc52-442e-9a39-6ffb5e200305" />


# 11. Find the number of employees in each department

Select department_id, count(*) from employees group by department_id;
<img width="1208" height="548" alt="image" src="https://github.com/user-attachments/assets/4f883644-d14b-4e72-8e64-d656300b05dc" />


# 12. Display department-wise average salary.


Select department_id, avg(salary) from employees group by department_id;

<img width="1249" height="566" alt="image" src="https://github.com/user-attachments/assets/9f10b557-709a-4e81-b282-970bca2ad296" />

# 13. Show maximum salary in each department.

Select department_id, max(salary) from employees group by department_id;
<img width="1250" height="532" alt="image" src="https://github.com/user-attachments/assets/7e0e73db-116b-421c-b11f-63e7f967e053" />



# 14. Find departments having more than 5 employees.


Select department_id, count(*) from employees group by department_id having count(*) > 5;
<img width="1492" height="229" alt="image" src="https://github.com/user-attachments/assets/bbd47d8f-fd4a-4aa2-a1b3-e3296453a371" />


# 15. Display department-wise total salary expense.


Select department_id, sum(salary) "Total Salary Expense" from employees group by department_id;
<img width="1566" height="551" alt="image" src="https://github.com/user-attachments/assets/dbf2b449-af0b-4abf-964d-ecb8afa9012d" />


# 16. Find job-wise average salary.


Select job_id, avg(salary) from employees group by job_id;
<img width="1048" height="725" alt="image" src="https://github.com/user-attachments/assets/e5d1693c-9bd1-4d9b-a358-7f9bd894085b" />


# 17. Show departments where average salary > 8000.


Select department_id, avg(salary) from employees group by department_id having avg(salary) > 8000;
<img width="1610" height="327" alt="image" src="https://github.com/user-attachments/assets/35d16825-83d3-4f8a-870e-f0da3a597873" />


# 18. Display minimum and maximum salary for each job_id.

Select job_id, max(salary), min(salary) from employees group by job_id;
<img width="1229" height="724" alt="image" src="https://github.com/user-attachments/assets/6b6edcf6-717c-48a1-ad93-10dadd5ae24f" />


# 19. Display employees who earn more than the average salary.

Select employee_id, first_name || ' ' || last_name names from employees where salary > (select avg(salary) from employees);

<img width="1897" height="778" alt="image" src="https://github.com/user-attachments/assets/808a8d67-ffca-4b5b-8f9b-975b0de5e8b1" />



# 20. Find employees earning maximum salary in the company. 

Select employee_id, first_name || ' ' || last_name name from employees where salary = (select max(salary) from employees);

<img width="1913" height="194" alt="image" src="https://github.com/user-attachments/assets/4097832f-14b4-4153-bc68-0497a0adbe3c" />



# 21. Display employees who earn more than their department’s average salary.


Select employee_id, first_name || ' ' || last_name names, department_id from employees, (select department_id deptno, avg(salary) sal from employees group by department_id) where department_id = deptno and salary > sal;
<img width="1901" height="819" alt="image" src="https://github.com/user-attachments/assets/7bbcee75-0a6e-4613-a39a-29021fd7b161" />


# 22. Find employees working in the same department as Steven King.

Select employee_id, first_name || ' ' || last_name names from employees where department_id = (Select department_id from employees where first_name || ' ' || last_name like 'Steven King');
<img width="1898" height="231" alt="image" src="https://github.com/user-attachments/assets/91bd0aa6-fc6e-4a60-9046-43b6ff8399a5" />
### How to remove steven king

# 23. Display employees who have the same job as employee 102.


Select employee_id, first_name || ' ' || last_name names from employees where job_id  = (Select job_id from employees where employee_id = 102);
<img width="1905" height="211" alt="image" src="https://github.com/user-attachments/assets/265f353b-9720-4acd-bfb1-438db5a160e7" />

# 24. Find employees whose salary is greater than all employees in department 50.

Select employee_id, first_name || ' ' || last_name names from employees where salary > (select max(salary) from employees where department_id =50);
<img width="1897" height="704" alt="image" src="https://github.com/user-attachments/assets/4274a3e6-4889-48d6-a567-889ab20c52e2" />

# 25. Display employees who earn the second highest salary.


Select employee_id, first_name || ' ' || last_name names, salary from employees where salary = (select max(salary) from employees where salary < (select max(salary) from employees));
<img width="1902" height="229" alt="image" src="https://github.com/user-attachments/assets/09bd7af1-5bc7-4033-97fc-ab6d11c36942" />
