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


30)



