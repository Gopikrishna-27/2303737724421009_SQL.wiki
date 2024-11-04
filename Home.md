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




