1. Join EMPLOYEES with DEPARTMENTS to show department names.

cmd:select e.employee_id, e.first_name, e.salary, e.department_id, d.department_name from employees e inner join departments d on e. department_id = d.department_id;

<img width="1706" height="897" alt="image" src="https://github.com/user-attachments/assets/5e8369ce-4d25-46f9-b887-be1788068091" />
<img width="1067" height="1020" alt="image" src="https://github.com/user-attachments/assets/1b133111-27d5-4cfb-bd95-144e76f44b70" />

2. Display employees with their manager’s full name.

cmd: select e.employee_id, e.first_name, e.salary, e.manager_id, e.first_name || ' ' || e.last_name "Manager Name" from employees e inner join employees m on e.manager_id = m.employee_id;

<img width="1892" height="1022" alt="image" src="https://github.com/user-attachments/assets/707ed8e6-a493-4e1e-a094-b8d6815c149c" />

3. Show employee names along with job titles from JOBS table.

cmd: select e.employee_id, e.first_name, e.salary, j.job_id, j.job_title from employees e inner join jobs j on e.job_id= j.job_id;

<img width="1518" height="1025" alt="image" src="https://github.com/user-attachments/assets/cff04273-533b-4c48-b2c7-d7883f40de30" />
<img width="1405" height="1021" alt="image" src="https://github.com/user-attachments/assets/d589f0d8-93f1-4616-89ec-0d9374f53e1f" />

4. List employees along with department name and location.

cmd: select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name,l.location_id, l.city from employees e inner join departments d on e.department_id=d.department_id inner join locations l on d.location_id = l.location_id;

<img width="1669" height="1008" alt="image" src="https://github.com/user-attachments/assets/fca47e84-05a4-4e2b-8e0d-e3f17e233021" />
<img width="1600" height="1017" alt="image" src="https://github.com/user-attachments/assets/fae8c7d1-2a71-4518-b64a-f7a358459fb3" />
<img width="1406" height="1016" alt="image" src="https://github.com/user-attachments/assets/b922c0e2-649a-4f76-a203-a6abf8bdddbe" />

5. Show employees and the names of their managers (self-join).

cmd: select e.employee_id, e.first_name, e.salary, m.manager

<img width="1919" height="1020" alt="image" src="https://github.com/user-attachments/assets/5100a3d5-1d63-40e6-8257-38b158466b87" />

6. Show employees in departments located in 'New York'.

cmd: select e.employee_id, e.first_name, e.salary, d.department_id, d.department_name, l.location_id, l.city from employees e inner join departments d on e.department_id = d.department_id inner join locations l on d.location_id=l.location_id; 

<img width="1602" height="911" alt="image" src="https://github.com/user-attachments/assets/5483584d-b550-4f86-9170-52d1c8b4d85f" />

7. List job title, employee name, and salary.

cmd: select e.employee_id, e.first_name, e.salary, j.job_id, j.job_title from employees e inner join jobs j on e.job_id= j.job_id;

<img width="1683" height="1017" alt="image" src="https://github.com/user-attachments/assets/642a2302-548c-45e2-b941-b85d993bcb8b" />

8. Display departments with no employees.

cmd: select d.department_id, d.department_name, e.employee_id, e.first_name from departments d left join employees e on e.department_id = d.department_id where e.employee_id is null;

<img width="1855" height="501" alt="image" src="https://github.com/user-attachments/assets/c962d36c-5bfc-4d36-8dee-6a3c0bf73560" />

9. List all employees and their managers, including employees without managers.

cmd: select e.first_name, e.employee_id, e.salary, m.first_name, m.salary from employees e left join employees m on e.manager_id = m.employee_id order by employee_id;

<img width="1732" height="1016" alt="image" src="https://github.com/user-attachments/assets/7ece7749-f152-42d5-8bc6-accef5f983d1" />

10. Find the total salary by department and job title.

cmd: 

11. Get employees who work in the same department as 'Steven King'.

cmd: 


12. Find employees who have the same job title as their manager.

cmd:

13. Show employees whose salary is more than their manager's.

cmd: select e.employee_id, e.first_name, e.salary, e.manager_id, m.first_name "Manager_name", m.salary "Manager_Salary" from employees e, employees m where e.manager_id = m.employee_id and e.salary>m.salary;

<img width="1897" height="542" alt="image" src="https://github.com/user-attachments/assets/550b04d0-bbb7-498e-80cb-3822b7d7e594" />

14. List employees who share the same hire date.
15. Show employees who don’t belong to any department.

cmd: select e.employee_id, e.first_name, e.last_name, e.salary, e.department_id, d.department_name from employees e left join departments on e.department_id = d.department_id where e.department_id is null;


<img width="1910" height="187" alt="image" src="https://github.com/user-attachments/assets/edc7fd86-f544-4007-a678-79217f30c0ec" />

16. Get job titles with no employees.

cmd:select j.job_id, j.job_title, e.employee_id, e.first_name, e.salary from jobs j left join employees e on j.job_id = e.job_id where e.employee_id is null;

<img width="1723" height="120" alt="image" src="https://github.com/user-attachments/assets/78130b1a-ff0f-4ae9-9629-58d4c79da61b" />

17. Display a list of departments and their employee count.

cmd:

18. List employees along with department name and job title.
cmd: select d.deaprtment_id, d.department_name 
<img width="1851" height="1014" alt="image" src="https://github.com/user-attachments/assets/f3151a8d-c575-4132-b0f4-70e6d628c79f" />

19. Display the name of the department for each employee.
20. Find employees who earn more than the average salary.
21. Show employee(s) with the second highest salary.
22. List employees in the same department as ‘Neena Kochhar’.

23. Get employees with the same job as employee_id = 101.

cmd:

<img width="1416" height="189" alt="image" src="https://github.com/user-attachments/assets/b7e8d2a1-6af1-4dbd-aa07-1840961ddccf" />
 

24. Show employees whose salary is above average in their department

cmd:

<img width="1895" height="1023" alt="image" src="https://github.com/user-attachments/assets/8e36ef7a-6d5d-4ff6-bf74-3be9e1a0f4d4" />
