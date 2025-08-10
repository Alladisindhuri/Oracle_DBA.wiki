• Select all columns from the EMPLOYEES table.

To see the columns from a table:

cmd: desc Tablename;

eg: desc employees;

<img width="1167" height="523" alt="image" src="https://github.com/user-attachments/assets/7b2b80cf-d58a-41ca-979a-5611ba1b3688" />

• Retrieve the first and last names of all employees.

enter the names of the columns you want to see the data in below command.

cmd: select first_name, last_name from employees;

<img width="747" height="1021" alt="image" src="https://github.com/user-attachments/assets/936a7191-9b1e-4488-9b13-8457da787572" />
<img width="736" height="1028" alt="image" src="https://github.com/user-attachments/assets/eaa5d2f7-fe5f-4816-a64a-4903c15b4e55" />

• Show all employees whose salary greater then 4000 or less then 14000.

cmd: select first_name salary from employees where salary > 4000 and salary < 14000.

<img width="1227" height="1011" alt="image" src="https://github.com/user-attachments/assets/a333cdbf-aff3-4637-a377-fa40f46b9f02" />
<img width="592" height="1013" alt="image" src="https://github.com/user-attachments/assets/7425a2a8-06e4-4522-9fa1-ea85058f2fd3" />


• List employees whose salary is greater than 5000.

cmd: select first_name, salary from employees where salary > 5000;

<img width="977" height="1018" alt="image" src="https://github.com/user-attachments/assets/da4f23a3-9d18-4d79-9875-eae9ac57f7ee" />
<img width="583" height="1025" alt="image" src="https://github.com/user-attachments/assets/4f681c5d-dd95-42eb-a673-86d84bf3f147" />

• Find employees who work in department 90.

cmd: select first_name, deptarment_id from employees where department_id = 90;

<img width="1218" height="241" alt="image" src="https://github.com/user-attachments/assets/7c21739b-df77-40d8-84d8-f213bb167111" />

• Display employees whose job_id is 'MAN'.

cmd: Select first_name, last_name, salary, Department_id, job_id from employees where job_id like '___MAN';

<img width="1653" height="536" alt="image" src="https://github.com/user-attachments/assets/3dc7129b-1792-4ef3-88f1-6f545d53e402" />


• List employees without department .

cmd: select first_name, department_id from employees where department_id is Null;

<img width="1205" height="191" alt="image" src="https://github.com/user-attachments/assets/e49bb491-2f77-48d8-bee7-553b2bf9f892" />
<img width="1306" height="252" alt="image" src="https://github.com/user-attachments/assets/f7ce6fdd-afac-46e1-b618-193d8bba511e" />

• Show employees with a commission percentage.

cmd: select first_name, employee_id, salary, commission_pct from employees where commission_pct is not null;

<img width="1917" height="1026" alt="image" src="https://github.com/user-attachments/assets/d8b4a9d6-f95a-4385-b052-1439ee08e1bb" />

• Get employees without a manager.

cmd: select first_name, employee_id, salary, manager_id frommemployees where manager_id is null;

<img width="1582" height="197" alt="image" src="https://github.com/user-attachments/assets/66d38b87-c4b4-4881-8703-ba73a646efe4" />


• Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total
Salary = Salary +HRA-PF.

<img width="1914" height="1020" alt="image" src="https://github.com/user-attachments/assets/1a010550-c0b3-452e-8512-550adc5d22fd" />

• Select the employees whose last name start with ‘L’.

<img width="1130" height="421" alt="image" src="https://github.com/user-attachments/assets/793af260-f6b3-4370-a55f-584b8833504e" />
<img width="1330" height="505" alt="image" src="https://github.com/user-attachments/assets/cdc4707a-cb50-4819-8548-ff8744a856f6" />


• Select job IDs from employees table.

<img width="538" height="1028" alt="image" src="https://github.com/user-attachments/assets/edbdd79c-28d3-4fdf-bd98-52ffb4e9c5f4" />
<img width="357" height="1015" alt="image" src="https://github.com/user-attachments/assets/aefb16c6-043e-4ecc-a6d5-7ce4d052bf4b" />

• Find the employees in department 50.

<img width="1703" height="1016" alt="image" src="https://github.com/user-attachments/assets/34969525-a0ab-4cca-9fc3-49b6f6012a7c" />

• List employees with first names starting with 'A'.

<img width="1475" height="458" alt="image" src="https://github.com/user-attachments/assets/712c9f12-bd5b-435c-99f0-926679d728a4" />

• Find employees whose names contain the letter 'e'.

cmd: select first_name, Last_name, salary, Department_id, Job_id from employees where lower(first_name) like '%e%' or lower(last_name) like '%e%';

<img width="1913" height="1018" alt="image" src="https://github.com/user-attachments/assets/ff33c05d-a2a4-478f-90bb-3481b1a47d77" />
<img width="1511" height="1006" alt="image" src="https://github.com/user-attachments/assets/7bf98a54-33c6-4bef-88a4-b55f1ce5e741" />


• Display employees having First Name start with ‘P’ and working in department 80.

cmd:  select first_name, last_name, salary,department_id from employees where first_name like 'P%' and department_id = 80;

<img width="1709" height="436" alt="image" src="https://github.com/user-attachments/assets/597b1d30-0122-48ee-a5f0-78b198774667" />

• Show the full name (first + last name) of each employee.

cmd: select first_name, last_name, first_name || ' ' || last_name "Full Name" from employees;

<img width="1465" height="1016" alt="image" src="https://github.com/user-attachments/assets/9012bc6e-ffe6-49e4-b308-87d12364330a" />
<img width="1261" height="1009" alt="image" src="https://github.com/user-attachments/assets/19b94fea-8abc-4526-a9e4-f179c6c7e500" />

• List employees where the salary is between 3000 and 6000.

cmd:  select first_name, last_name, salary from employees where salary > 3000 and salary < 6000;

<img width="1502" height="807" alt="image" src="https://github.com/user-attachments/assets/140e448c-6dc4-43b5-abd5-040dfd2e10c3" />

• Show the employee’s first name who receive a commission.

cmd:  select first_name, commission_pct from employees where commission_pct is not NULL 

<img width="1362" height="1012" alt="image" src="https://github.com/user-attachments/assets/598f454f-a435-4c88-91a5-0c2530707bef" />
<img width="947" height="1022" alt="image" src="https://github.com/user-attachments/assets/e7a64b53-ef0f-4b84-9209-f3863b378440" />


• List employees who don’t receive a commission.

cmd:  select first_name, commission_pct from employees where commission_pct is NULL;

<img width="1500" height="1015" alt="image" src="https://github.com/user-attachments/assets/3773b391-378c-4088-b32e-34d245303ad8" />
<img width="1017" height="1017" alt="image" src="https://github.com/user-attachments/assets/0ffd9c3a-ca66-4f63-bfb7-3b9a1add3761" />