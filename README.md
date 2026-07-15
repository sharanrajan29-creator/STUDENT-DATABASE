# student Record
Features

Add New Student Record

Delete Student Record

Display All Student Records

Modify Existing Student Details

Save Records into `student.dat`

Load Records Automatically

Sort by Name

Sort by Percentage

Automatic Roll Number Generation.

## Technologies Used

- C Programming
- GCC Compiler
- Linux Operating System
- Singly Linked List
- Dynamic Memory Allocation
- File Handling
- Modular Programming

---

## Project Structure
Student_Record_Management_System
│
├── main.c
├── student.h
├── stud_add.c
├── stud_del.c
├── stud_show.c
├── stud_mod.c
├── stud_save.c
├── stud_sort.c
├── student.dat
└── README.md
``

## Data Structure

Each student record contains:

- Roll Number
- Student Name
- Percentage

These records are stored using a Singly Linked List.

---

## Main Menu

```
**** STUDENT RECORD MENU ****

A/a : Add New Record
D/d : Delete Record
S/s : Show Records
M/m : Modify Record
V/v : Save Records
T/t : Sort Records
E/e : Exit

Enter Your Choice:
```

---

## Functional Modules

### ➤ Add Record
- Creates a new student node.
- Assigns the smallest available roll number automatically.
- Stores Name and Percentage.

### ➤ Delete Record
- Delete using Roll Number.
- Delete using Student Name.

### ➤ Show Record
Displays all student records in a formatted table.

### ➤ Modify Record
Search by:
- Roll Number
- Name
- Percentage

Modify:
- Name
- Percentage

### Save Record
Stores all records into `student.dat`.

### Load Record
Automatically loads records from `student.dat` when the program starts.

### Sort Record
- Sort by Name
- Sort by Percentage

---

## Sample Output

```
----------------------------------------
Roll No    Name        Percentage
----------------------------------------
1          Arun         86.50
2          Priya        91.00
3          Rahul        79.25
------------------------
