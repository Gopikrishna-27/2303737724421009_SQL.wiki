1)CREATE TABLE student(
reg_no INT PRIMARY KEY,
    name VARCHAR(30),
    cgpa DECIMAL(2,1)
  );
![Screenshot 2024-11-04 135421](https://github.com/user-attachments/assets/7887f587-325b-4c9b-8fb0-e1cf2f33fe9f)

2)ALTER TABLE student ADD department VARCHAR(5);
![Screenshot 2024-11-04 135655](https://github.com/user-attachments/assets/be9f14ec-f4c5-44e7-a80e-03d50f982ceb)

3)ALTER TABLE student ADD age INT;
![Screenshot 2024-11-04 135820](https://github.com/user-attachments/assets/8e576b46-830b-4a03-8ff3-cf2749f31bb2)

4)INSERT INTO student VALUES
(1,"Gopi",8.4,'csbs',17),
(2,"Prathap",8.7,'aids',18),
(3,"Gowtham",7.1,'ece',17),
(4,"Jeron",8.6,'aids',17),
(5,"Mathee",9.8,'csbs',19),
(6,"Akil",7.1,'cse',18)
![Screenshot 2024-11-04 140152](https://github.com/user-attachments/assets/47430bec-b863-461a-9ce2-61cbad483f51)

5)SELECT * FROM student;
SELECT name,department FROM student;
![Screenshot 2024-11-04 144109](https://github.com/user-attachments/assets/527ebabf-c36a-4f45-8824-9be0a58731f7)

6)SELECT cgpa
FROM student
WHERE cgpa>8.0;
![Screenshot 2024-11-04 144353](https://github.com/user-attachments/assets/a7284682-4b31-4756-a9b9-a54d91d1e4d7)

7)SELECT reg_no,name,cgpa FROM  student
WHERE cgpa<8.0 AND department = 'csbs';
![Screenshot 2024-11-04 144531](https://github.com/user-attachments/assets/b689072d-b1d0-4309-a43f-166732118902)

8) SELECT * FROM student 
WHERE department='csbs' OR department='aids'
![Screenshot 2024-11-04 144847](https://github.com/user-attachments/assets/99add15f-b56a-4d1a-8de8-5c761f2a5194)

9)SELECT * FROM student
WHERE department NOT IN ('aids','cse');
![Screenshot 2024-11-04 145040](https://github.com/user-attachments/assets/e6015c64-5145-4052-a83a-24b9f69f2b69)

10)SELECT * FROM student
WHERE age BETWEEN 18 AND 19
![Screenshot 2024-11-04 145232](https://github.com/user-attachments/assets/5fbdbc41-6d12-4b1e-9863-c6dca0d3583e)

11)SELECT * FROM student
WHERE age BETWEEN 18 AND 23
LIMIT 2;
![Screenshot 2024-11-04 145401](https://github.com/user-attachments/assets/e4d9ffef-c179-43ce-827a-95fef4a85bc7)

12)SELECT * FROM student
WHERE name LIKE 'J%';
![Screenshot 2024-11-04 145637](https://github.com/user-attachments/assets/5a09032c-eb28-43be-999b-197f93063594)

13)UPDATE student
SET department= "ece"
WHERE department = "csbs";
![Screenshot 2024-11-04 152226](https://github.com/user-attachments/assets/d2ab688a-6ffb-4b63-a309-015643d922da)

14)DELETE from student
WHERE reg_no = 6;
![Screenshot 2024-11-04 152416](https://github.com/user-attachments/assets/5ceb0916-410c-46e9-bb0a-28ae95dfa729)

15)SELECT DISTINCT department
FROM student;
![Screenshot 2024-11-04 152537](https://github.com/user-attachments/assets/357c4071-ff8e-4790-ba75-b73232bfb1cb)

16)SELECT * FROM student
ORDER BY cgpa;
![Screenshot 2024-11-04 152745](https://github.com/user-attachments/assets/879a0f24-60c3-4eea-843a-a720a390f63d)

17)SELECT * FROM student
ORDER BY age DESC;
![Screenshot 2024-11-04 152924](https://github.com/user-attachments/assets/2f2516e4-36fd-486a-8b4e-2b408dd7d64a)

18)SELECT * FROM student
WHERE department="ece"
ORDER BY age;
![Screenshot 2024-11-04 153218](https://github.com/user-attachments/assets/1acb7724-b2dc-48ac-a0fc-189d5cb7bf7b)

19)SELECT * FROM student
ORDER BY (CASE department
WHEN 'ece' THEN 1
WHEN 'csbs' THEN 2
WHEN 'aids' THEN 3
ELSE 100 END);
![Screenshot 2024-11-04 153403](https://github.com/user-attachments/assets/6330c6df-e7ea-4015-a702-14d0a4d84ab8)

20)SELECT COUNT(*) FROM student;
![Screenshot 2024-11-04 153542](https://github.com/user-attachments/assets/ae1bdf2e-9d61-4012-8621-c3826cb35646)

21)SELECT AVG(cgpa) 
FROM student;
![Screenshot 2024-11-04 153726](https://github.com/user-attachments/assets/633a7cc3-583c-47ec-8e8f-faa8692731d8)

22)SELECT SUM(cgpa)
FROM student
![Screenshot 2024-11-04 154012](https://github.com/user-attachments/assets/8bfdc763-2b58-4169-ac51-53f203d909b7)

23)SELECT MIN(age) FROM student;
![Screenshot 2024-11-04 154736](https://github.com/user-attachments/assets/cfd3cff9-b8a2-4a13-bd74-22288d245acb)

24)SELECT MAX(age) FROM student;
![Screenshot 2024-11-04 154829](https://github.com/user-attachments/assets/f07197b7-572a-466b-8153-7df0d3298ae0)

25)SELECT name,CONCAT(cgpa,"%")
FROM student;
![Screenshot 2024-11-04 155003](https://github.com/user-attachments/assets/99c62fb8-87c1-4739-94a4-325f1ca933a7)

26)ALTER TABLE student ADD COLUMN address;
![Screenshot 2024-11-04 155135](https://github.com/user-attachments/assets/6a279035-a3e4-456e-8567-eb6922ab8c37)

27)UPDATE  student 
SET address="thiruchengode"
WHERE reg_no= 1;
UPDATE  student 
SET address="trichy"
WHERE reg_no= 2;
UPDATE  student 
SET address="thiruchengode"
WHERE reg_no= 3;
UPDATE  student 
SET address="madurai"
WHERE reg_no= 4;
UPDATE  student 
SET address="salem"
WHERE reg_no= 5;
![Screenshot 2024-11-04 155435](https://github.com/user-attachments/assets/c22e4911-1511-4e92-bfe8-c41e77876cc2)

28)SELECT department,FORMAT(AVG(cgpa),0) AVG_CGPA
FROM student 
GROUP BY department;
![Screenshot 2024-11-04 155643](https://github.com/user-attachments/assets/e5106ac4-8fc7-4c3b-8a31-46e07371cacc)

29)SELECT department,COUNT(reg_no) count
FROM student 
GROUP BY department;
![Screenshot 2024-11-04 160107](https://github.com/user-attachments/assets/a5b2e1a2-7b6a-4786-8704-4b7f8c5a09c6)


30)SELECT department,COUNT(r_no) AS count
FROM student 
WHERE age<18
GROUP BY department 
HAVING COUNT(r_no)>1
ORDER BY COUNT(r_no) DESC;
![Screenshot (294)](https://github.com/user-attachments/assets/2d32e77e-1c1a-43f2-8d4f-cb4eebdf4071)

31)CREATE TABLE branch (
branch_id INT PRIMARY KEY ,
br_name VARCHAR(30) NOT NULL,
adrs VARCHAR(200) );
![Screenshot (295)](https://github.com/user-attachments/assets/a65949bf-ed40-4c22-995a-165772fd508c)

32)INSERT INTO branch VALUES(1,"Chennai","ABC Road");
INSERT INTO branch VALUES(2,"Coimbatore","5th Block");
INSERT INTO branch VALUES(3,"Mumbai","XYZ Road");
INSERT INTO branch VALUES(4,"Hydrabad","south Street");
![Screenshot (296)](https://github.com/user-attachments/assets/8c62ad6d-0397-477a-bc55-9951ab5afb08)

33)CREATE TABLE employee (
e_no INT PRIMARY KEY,
name VARCHAR(30),
department VARCHAR(5),
age INT,
branch_id INT,
CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch(branch_id));
![Screenshot (297)](https://github.com/user-attachments/assets/a1c3572a-3f84-41e5-8ba3-54f0c3160bc6)

34)INSERT INTO employee VALUES(1,'Ram','ADMIN',1000000,2);
INSERT INTO employee VALUES(2,'Harini','MANAGER',2500000,2);
INSERT INTO employee VALUES(3,'George','SALES',2000000,1);
INSERT INTO employee VALUES(4,'Ramya','SALES',1300000,2);
INSERT INTO employee VALUES(5,'Meena','HR',2000000,3);
INSERT INTO employee VALUES(6,'Ashok','MANAGER',3000000,1);
INSERT INTO employee VALUES(7,'Abdul','HR',2000000,1);
![Screenshot (298)](https://github.com/user-attachments/assets/0883bd6a-3051-4ea3-94dc-e2adf1d3704a)

35)SELECT * FROM student
![Screenshot (299)](https://github.com/user-attachments/assets/999c1601-2e32-467d-b907-4345dc7d9575)

36)SELECT * FROM branch;
![Screenshot (300)](https://github.com/user-attachments/assets/d7062112-541d-43e7-996b-375769f8a436)

37)SELECT employee.e_no, Employee.name, Employee.department,branch.br_name
FROM Employee
INNER JOIN branch
ON Employee.branch_id=branch.branch_id
ORDER BY e_no;
![Screenshot (301)](https://github.com/user-attachments/assets/8f61b2fe-fe36-4924-acf9-87b6037cc175)

38)SELECT student.r_no, student.name, student.department,branch.br_name
FROM student
RIGHT JOIN branch
ON student.branch_id=branch.branch_id
ORDER BY r_no;
![Screenshot (302)](https://github.com/user-attachments/assets/904bf820-df70-4d09-a6b9-ac0a614465ed)

39)SELECT Employee .e_no, Employee .name, Employee .department,branch.br_name
FROM Employee 
LEFT JOIN branch
ON Employee .branch_id=branch.branch_id
ORDER BY e_no;
![Screenshot (303)](https://github.com/user-attachments/assets/a5c93e6c-ed35-4e87-ac16-94891c78f6d7)

40)SELECT Employee .e_no, Employee .name, Employee .department,branch.br_name
FROM Employee 
CROSS JOIN branch
![Screenshot (304)](https://github.com/user-attachments/assets/eec1ded0-e77f-4534-9e58-7aee7213974c)
![Screenshot (305)](https://github.com/user-attachments/assets/63c47746-217a-411a-aba4-1c3b0218a6d2)
![Screenshot (306)](https://github.com/user-attachments/assets/388d446d-005b-410f-93c4-f6407e893cff)

41)SELECT * FROM branch
UNION 
SELECT * FROM employee;
![Screenshot (307)](https://github.com/user-attachments/assets/629ea178-c018-4f5a-8edf-147c788240f7)

42)SELECT branch_id,br_name
FROM branch
WHERE EXISTS 
( SELECT * FROM employee
WHERE department="ADMIN" AND branch.branch_id = employee.branch_id);
![Screenshot (308)](https://github.com/user-attachments/assets/e80d4ef1-ba3d-4c6d-ba14-3e76d4a0fbad)

43)SELECT * FROM employee 
WHERE branch_id <> ALL ( SELECT branch_id FROM branch
WHERE br_name IN ("Coimbatore"));
![Screenshot (309)](https://github.com/user-attachments/assets/fef0879f-663d-4ea3-84d3-2e9d06570e28)

44)CREATE VIEW emp_branch
AS
SELECT employee.emp_id,employee.ename,employee.job_desc,branch.br_name
FROM employee
INNER JOIN branch
ON employee.branch_id=branch.branch_id
ORDER BY emp_id;
![Screenshot (310)](https://github.com/user-attachments/assets/a6327b4a-636b-4a5c-992a-cddf035cf18b)

45)DROP VIEW emp_branch
![Screenshot (311)](https://github.com/user-attachments/assets/8f9c652a-36fb-4f8b-af17-bdd6c7ebe81d)

46)CREATE OR replACE VIEW emp_branch
AS 
SELECT employee.emp_id,employee.ename,employee.departmentr_name
FROM employee
INNER JOIN branch
ON employee.branch_id=branch.branch_id;
![Screenshot (312)](https://github.com/user-attachments/assets/5e4bd8b1-1954-4a25-a73c-1d907837db6a)




