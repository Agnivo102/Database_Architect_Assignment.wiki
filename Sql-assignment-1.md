# • Select all columns from the EMPLOYEES table.

<img width="1903" height="822" alt="image" src="https://github.com/user-attachments/assets/e4a3c2bb-0bd8-429c-b692-15da7b9e0f15" />


# • Retrieve the first and last names of all employees.

<img width="911" height="534" alt="image" src="https://github.com/user-attachments/assets/ba9ed4f5-9ed1-4dad-aef5-b88f5d4cca4b" />


# • Show all employees whose salary greater then 4000 or less then 14000.

<img width="1496" height="549" alt="image" src="https://github.com/user-attachments/assets/f63a5285-a5a9-400e-8335-a584d05c4378" />


# • Show all employees whose salary greater then 5000.

Select * from employees where salary > 5000;

<img width="1897" height="621" alt="image" src="https://github.com/user-attachments/assets/7481cbc5-336e-4777-bd68-189d2542f770" />



# • Find employees who work in department 90.

Select * from employees where department_id = 90;

<img width="1897" height="338" alt="image" src="https://github.com/user-attachments/assets/ec4540cc-961c-4eb5-8ae6-32e509fff0ed" />



# • Display employees whose job_id is 'MAN'.

Select * from employees where job_id like 'MAN';


<img width="1915" height="943" alt="image" src="https://github.com/user-attachments/assets/3e646b7d-c072-482b-a0ec-434fe0b5ca74" />


# • List employees without department .


Select * from employees where department_id is null;

<img width="1914" height="221" alt="image" src="https://github.com/user-attachments/assets/f56b825c-51b5-4b72-af4b-76be84c728a9" />


# • Show employees with a commission percentage.

Select * from employees where commission_pct is not null;

<img width="1920" height="652" alt="image" src="https://github.com/user-attachments/assets/b2b2f8b0-4b80-4893-8995-d3bf66c0f1e8" />



# • Get employees without a manager.

Select * from employees where manager_id is null;

<img width="1920" height="221" alt="image" src="https://github.com/user-attachments/assets/612f3acd-708a-4fd9-a455-062e7cc8ece1" />



# • Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total Salary = Salary +HRA-PF.


Select first_name, last_name, salary, salary *0.1 PF, salary *0.12 "HRA", salary + (salary *0.12) - (salary * 0.1) "Total Salary" from employees;

<img width="1920" height="670" alt="image" src="https://github.com/user-attachments/assets/af75836d-d97d-43c3-8502-c59e575610f9" />


# • Select the employees whose last name start with ‘L’.

Select * from employees where last_name like 'L%';


<img width="1920" height="426" alt="image" src="https://github.com/user-attachments/assets/5cd02c6b-3561-4a5c-8197-4e2fb2018320" />



# • Select job IDs from employees table.

Select job_id from employees;

<img width="686" height="577" alt="image" src="https://github.com/user-attachments/assets/8ae299a9-d464-443c-82f8-053cb2ef7833" />



# • Find the employees in department 50.


Select * from employees where department_id = 50;


<img width="1920" height="686" alt="image" src="https://github.com/user-attachments/assets/70a71085-f66c-4797-8c24-040b23e3c3ca" />


# • List employees with first names starting with 'A'

Select * from employees where first_name like 'A%';


<img width="1920" height="749" alt="image" src="https://github.com/user-attachments/assets/f2d21cf8-29ca-429c-bc7d-8f102d35994a" />


# • Find employees whose names contain the letter 'e'.

Select * from employees where last_name like '%e%' or first_name like '%e%';

<img width="1920" height="825" alt="image" src="https://github.com/user-attachments/assets/d9342f7c-1102-4b44-858e-040223c16221" />


# • Display employees having First Name start with ‘P’ and working in department 80.

<img width="1920" height="346" alt="image" src="https://github.com/user-attachments/assets/366e0875-daa2-4dc5-b759-90d67cb89941" />


# • Show the full name (first + last name) of each employee.

 select first_name || ' ' || last_name "Full Name" from employees;

<img width="1181" height="645" alt="image" src="https://github.com/user-attachments/assets/51bb9f4a-1787-40d5-bdc0-445e16f4671b" />


# • List employees where the salary is between 3000 and 6000.

<img width="1919" height="501" alt="image" src="https://github.com/user-attachments/assets/61d43a4b-a593-4ab7-8d3e-fa1b10d0daa5" />



# • Show the employee’s first name who receive a commission.


<img width="1191" height="748" alt="image" src="https://github.com/user-attachments/assets/22b46767-32b2-4564-a2a3-40f11ff78552" />


# • List employees who don’t receive a commission.


<img width="1128" height="586" alt="image" src="https://github.com/user-attachments/assets/4d9f1375-1fe4-4ad8-b808-95c166ddb996" />

