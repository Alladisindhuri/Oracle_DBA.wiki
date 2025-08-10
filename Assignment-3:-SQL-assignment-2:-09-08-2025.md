1. Display the first name in uppercase for all employees.

cmd: select first_name, upper(first_name) from employees;

<img width="879" height="1013" alt="image" src="https://github.com/user-attachments/assets/0a693bca-b1b0-485a-95a9-7f53d970dd5a" />


2. Show the last name in lowercase for all employees whose salary is greater than
10000.

cmd: select last_name, lower(last_name), salary from employees where salary >10000.

<img width="1269" height="672" alt="image" src="https://github.com/user-attachments/assets/c3cde303-452d-4e20-9551-0fa568dfdd3c" />

3. Display employee full names in the format LAST_NAME, First_Name.

cmd: select last_name || ' ' || first_name "Full_name" from employees

<img width="1085" height="1017" alt="image" src="https://github.com/user-attachments/assets/59f4c4cf-8c7e-45d1-993e-5defa8982010" />

4. Extract the first 4 characters of each employee's first name.

cmd: select first_name, substr(first_name,1,4) from employees;

<img width="913" height="1014" alt="image" src="https://github.com/user-attachments/assets/88a23d81-4911-4fc5-81d8-ea87d409bfa4" />
<img width="673" height="1025" alt="image" src="https://github.com/user-attachments/assets/2b2e5a36-9adc-407c-ad39-abbf6027bcdc" />

5. Show the length of each employee's email address.

cmd: select first_name, email, length(email) "email length" from employees;

<img width="1057" height="1018" alt="image" src="https://github.com/user-attachments/assets/183ebe2a-cb4f-4303-8c61-44633c1de30e" />
<img width="919" height="1021" alt="image" src="https://github.com/user-attachments/assets/4936f517-5950-488b-a82d-6ecbbf2c67f5" />

6. Find employees whose first name ends with ‘n’.

cmd: select first_name from employees where first_name like '%n';

<img width="964" height="717" alt="image" src="https://github.com/user-attachments/assets/7719f2f2-22d4-48a5-8257-4c18b7018bfd" />

7. Find the total number of employees in the Employee Table.

cmd: select count(employee_id) from employees;

<img width="695" height="180" alt="image" src="https://github.com/user-attachments/assets/d6e59d9c-0c42-4a06-bf43-e9ebf7dc4a52" />

8. Find the highest salary in the Employee Table.

cmd: select max(salary) from employees;

<img width="607" height="194" alt="image" src="https://github.com/user-attachments/assets/65811520-af9e-46a3-8e68-4ba13bf41b84" />

9. Find the lowest salary in the Employee Table.

cmd: select min(salary) from employees;

<img width="658" height="188" alt="image" src="https://github.com/user-attachments/assets/b8e40386-f367-49ba-b21d-eb3cae1e8cd1" />

10. Display the total salary paid to all employees.

cmd: select sum(salary) from employees;

<img width="559" height="212" alt="image" src="https://github.com/user-attachments/assets/6e0aef72-c747-43c7-9c34-76eac5c2a520" />

11. Find the average salary in theEmployees table

cmd: select avg(salary) from employees;

<img width="583" height="150" alt="image" src="https://github.com/user-attachments/assets/4a575be6-e6f3-4051-80b0-e54cf81dea37" />

Avd salary with of avg fn: cmd: select sum(salary)/count(employee_id) from employees;

<img width="845" height="362" alt="image" src="https://github.com/user-attachments/assets/a654c29a-8962-4af6-b07d-22d044029ef5" />

12. Count how many employees have commission percentages recorded.

cmd: select count(commission_pct) from employees;

<img width="851" height="193" alt="image" src="https://github.com/user-attachments/assets/e2e494f0-e1f4-4236-bd3a-6a17ad18da8c" />

13. Find the number of distinct job IDs in the Employees table.

cmd: select count(distint(job_id)) from employees;

<img width="755" height="219" alt="image" src="https://github.com/user-attachments/assets/a44d309a-1629-4aac-9ddc-db378f5217fa" />

14. Display the total number of departments in the Departments table.

cmd: select count(distinct(department_id)) from employees;

<img width="915" height="201" alt="image" src="https://github.com/user-attachments/assets/870965b8-9510-4079-b7ec-8494ad0b8a70" />


15. Find the sum of all salaries for department 50.

cmd: select salary from employees where department_id = 50;

<img width="1415" height="1016" alt="image" src="https://github.com/user-attachments/assets/cf8b7963-d11f-41f0-b825-814d0ff3aee5" />
<img width="1097" height="1012" alt="image" src="https://github.com/user-attachments/assets/5f2322e2-c26c-4458-ad39-a9f8edaa4504" />
