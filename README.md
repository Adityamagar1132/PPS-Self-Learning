<div align="center">

# 📚💻 PPS Self-Learning

### Programming Through Problem Solving · C Programming

Practice the fundamentals of C through small, focused programs—from fixing common mistakes to writing and reading student records.

<br>

![Language](https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Compiler](https://img.shields.io/badge/Compiler-GCC-4EAA25?style=for-the-badge&logo=gnu&logoColor=white)
![Coursework](https://img.shields.io/badge/Type-Self--Learning-7C3AED?style=for-the-badge)

</div>

---

## 📘 About

This repository contains beginner-friendly C programs prepared for the **Programming Through Problem Solving (PPS)** self-learning coursework. The examples cover basic input/output, conditions, loops, and text-file operations.

> **Note:** Each source file is a separate program with its own `main()` function. Compile and run one assignment at a time.

## 🎓 Student Information

| Detail | Information |
|:--|:--|
| **Name** |Aditya Vithal Magar|
| **Roll Number / PRN** | 13 |
| **Course** | Programming Through Problem Solving (PPS) |
| **Department / Year** | DS / First Year |
| **Division** | F |
| **Academic Year** | 2026–2027 |
| **Repository** |  ) |

## 🗂️ Assignments

| Source file | Topic | What you’ll practice |
|:--|:--|:--|
| [`assignment1_a.c`](assignment1_a.c) | Syntax and input | Declare a variable, read input with `scanf`, and fix common syntax mistakes |
| [`assignment1_b.c`](assignment1_b.c) | Conditions | Compare marks to a passing threshold with `>=` |
| [`assignment1_c.c`](assignment1_c.c) | Loops | Use a decrementing `while` loop to finish a countdown |
| [`assignment2.c`](assignment2.c) | File I/O: one record | Write one student’s details to `student.txt`, then read them back |
| [`assignment3.c`](assignment3.c) | File I/O: multiple records | Save and display three student records in `class_records.txt` |
| [`assignment5.c`](assignment5.c) | Commented walkthrough | Follow the multiple-record file program with explanations |

### 📁 Repository Structure

```text
PPS-Self-Learning/
├── README.md
├── assignment1_a.c
├── assignment1_b.c
├── assignment1_c.c
├── assignment2.c
├── assignment3.c
└── assignment5.c
```

## 🚀 Getting Started

### Requirements

- **GCC** C compiler (MinGW-w64 is suitable for Windows)
- A terminal, such as **PowerShell**, **Command Prompt**, or a Linux/macOS shell

### 1. Clone the repository

```bash
git clone https://github.com/durvankbhalekar574-rgb/PPS-Self-Learning.git
cd PPS-Self-Learning
```

### 2. Compile and run

Choose one source file and compile it with GCC.

**Windows PowerShell**

```powershell
gcc .\assignment2.c -o .\assignment2.exe
.\assignment2.exe
```

**Linux / macOS**

```bash
gcc assignment2.c -o assignment2
./assignment2
```

To try another assignment, replace `assignment2` with its filename (without `.c` in the output name). For example:

```powershell
gcc .\assignment1_a.c -o .\assignment1_a.exe
.\assignment1_a.exe
```

## 📝 Generated Files

The file-handling programs create or overwrite their output files in the program’s **current working directory**:

| Program | Output file |
|:--|:--|
| `assignment2.c` | `student.txt` |
| `assignment3.c` and `assignment5.c` | `class_records.txt` |

## 🧠 Concepts Practiced

`printf` · `scanf` · variables · comparisons · conditions · `while` loops · `for` loops · arrays · `FILE` · `fopen` · `fprintf` · `fgets` · `fclose`

---

<div align="center">
  <sub>Programming Through Problem Solving (PPS) · Self-Learning Coursework · Academic Year 2026–2027</sub>
</div>
