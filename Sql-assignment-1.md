# • Select all columns from the EMPLOYEES table.

<img width="1903" height="822" alt="image" src="https://github.com/user-attachments/assets/e4a3c2bb-0bd8-429c-b692-15da7b9e0f15" />


# • Retrieve the first and last names of all employees.

<img width="911" height="534" alt="image" src="https://github.com/user-attachments/assets/ba9ed4f5-9ed1-4dad-aef5-b88f5d4cca4b" />


# • Show all employees whose salary greater then 4000 or less then 14000.

<img width="1496" height="549" alt="image" src="https://github.com/user-attachments/assets/f63a5285-a5a9-400e-8335-a584d05c4378" />


Select * from employees where salary > 5000;

• Find employees who work in department 90.

Select * from employees where department_id = 90;


• Display employees whose job_id is 'MAN'.

Select * from employees where job_id like 'MAN';


• List employees without department .


Select * from employees where department_id is null;

• Show employees with a commission percentage.

Select * from employees where commission_pct is not null;


• Get employees without a manager.

Select * from employees where manager_id is null;


• Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total 
Salary = Salary +HRA-PF.


Select first_name, last_name, salary, salary *0.1 PF, salary *0.12 "HRA", salary + (salary *0.12) - (salary * 0.1) "Total Salary" from employees;


• Select the employees whose last name start with ‘L’.

Select * from employees where last_name like 'L%';


• Select job IDs from employees table.

Select job_id from employees;


• Find the employees in department 50.


Select * from employees where department_id = 50;

• List employees with first names starting with 'A'

Select * from employees where first_name like 'A%';


• Find employees whose names contain the letter 'e'.

Select * from employees where last_name like '%e%' or first_name like '%e%';

• Display employees having First Name start with ‘P’ and working in department 80.
• Show the full name (first + last name) of each employee.
• List employees where the salary is between 3000 and 6000.
• Show the employee’s first name who receive a commission.
• List employees who don’t receive a commission.