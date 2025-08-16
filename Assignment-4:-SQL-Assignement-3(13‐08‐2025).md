1. Count the total number of employees.

cmd: select count(employee_id) from employees;

<img width="602" height="345" alt="image" src="https://github.com/user-attachments/assets/f9bd738d-bb1d-4f2d-9587-dc826dbcfbea" />


2. Get the average salary of all employees.

cmd: select avg(salary) from employees;

<img width="427" height="127" alt="image" src="https://github.com/user-attachments/assets/896ccb60-ef69-411f-8db9-c3c005bad9a6" />

3. Find the maximum salary in the company.

cmd: select max(salary) from employees;

<img width="437" height="206" alt="image" src="https://github.com/user-attachments/assets/d3f2166b-cc4a-4162-aabd-daa421b3d113" />

4. Get the minimum salary in department 80.

cmd: select min(salary) from employees where department_id = 80;

<img width="707" height="225" alt="image" src="https://github.com/user-attachments/assets/5c49e34f-c3c4-4a26-a0d4-adbe1a498e3b" />

5. Get total salary paid by each departments.

cmd: select sum(salary), department_id from employees group by department_id;

<img width="845" height="469" alt="image" src="https://github.com/user-attachments/assets/3f3e630a-67be-4547-97a1-6e4f4c080a1b" />

6. Find number of employees per job title.

cmd: select count(employee_id) from employees group by job_id;

<img width="800" height="618" alt="image" src="https://github.com/user-attachments/assets/b9d83787-61b3-4e31-8b42-b75d417921f6" />

7. Get average salary per department.

cmd: select avg(salary), department_id from employees group by department_id;

<img width="847" height="480" alt="image" src="https://github.com/user-attachments/assets/dc1362f5-3277-4871-9c74-4410db76f69b" />

If we round average salary

<img width="940" height="461" alt="image" src="https://github.com/user-attachments/assets/357d2d16-0ce5-4b5d-84c5-e970bd72a033" />

if we round average salary to two decimal points

<img width="985" height="489" alt="image" src="https://github.com/user-attachments/assets/181e2f19-6e13-4a37-9f1e-8fc8a7b621a7" />

8. Show departments with more than 5 employees.

cmd: select count(employee_id, department_id from employees group by employees having count(employee_id) > 5;

<img width="1263" height="219" alt="image" src="https://github.com/user-attachments/assets/4ad1d5d3-7794-4c2f-b5b7-0d7f13f31816" />

9. Count how many managers exist.

cmd: select count(distinct(manager_id) f)rom employees;

<img width="603" height="168" alt="image" src="https://github.com/user-attachments/assets/97955138-ecf9-4475-bef7-d005f2106551" />

10. Get average commission percentage (excluding NULLs).

cmd:

11. Find job ID with highest average salary.

12. Show job IDs with more than 3 employees.

cmd: select count(employee_id), job_id from employees group by job_id having count(employee_id) > 3;

<img width="987" height="352" alt="image" src="https://github.com/user-attachments/assets/d62347ee-3e39-43a3-9862-e1b13ca7ada0" />

13. Display department-wise minimum and maximum salaries.

cmd: select department_id, min(salary), max(salary) from employees group by department_id;

<img width="966" height="479" alt="image" src="https://github.com/user-attachments/assets/e32b1dd2-0ab2-4461-859b-d1d591b01188" />

14. List the total number of departments.

cmd: select count(distinct(department_id)) from employees;

<img width="620" height="152" alt="image" src="https://github.com/user-attachments/assets/f86ad38f-e1ed-47ed-b246-34af0edb6c0d" />

15. Find department with highest total salary paid.

cmd:


16. Get number of employees hired each year.

cmd:

17. List departments where average salary > 5000.

cmd: select department_id, avg(salary) from employees group by department_id having avg(salary) > 5000;

<img width="1058" height="368" alt="image" src="https://github.com/user-attachments/assets/6daeea3b-1f38-44d9-9ea4-20a80710725b" />

18. Count employees with and without managers.
19. Find number of employees hired in each month.
20. Show employee count grouped by first letter of their last name.