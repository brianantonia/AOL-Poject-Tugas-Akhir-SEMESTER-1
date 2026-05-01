Restaurant Data Management System (C)

📌 Project Overview

This project is a simple command-line-based Restaurant Data Management System developed in C. It allows users to load restaurant data from a CSV file and perform basic data operations such as displaying, searching, sorting, and exporting data.

The system demonstrates fundamental concepts of programming in C, including file handling, structures, string manipulation, and sorting algorithms.

🎯 Features

1. Load Data from CSV

Reads restaurant dataset from `dataset.csv`
Stores data into structured format using `struct`

2. Display Data
Shows a formatted table of restaurant data
User can choose number of rows to display

3. Search Data

Supports searching by multiple columns:
    Restaurant Name
    City
    Cost for two
    Currency
    Price Range
    Rating
    Rating Text
    Votes
Exact match search functionality

4. Sort Data
Sort dataset in ascending or descending order
Supported columns:
    Restaurant Name
    City
    Rating
    Cost for two
    Votes
5. Export Data
Export processed data into a new CSV file
User-defined filename

🛠️ Technologies Used

C Programming Language
Standard Libraries:
    stdio.h
    stdlib.h
    string.h
File Handling (CSV processing)

📂 Project Structure

```
.
├── main.c
├── dataset.csv
└── output.csv (generated after export)
```

---

🚀 How to Run
1. Compile the program
```bash
gcc main.c -o app
```
2. Run the program

```bash
./app
```

### 3. Ensure dataset file exists

Make sure `dataset.csv` is in the same directory as the executable.

---

## 🧠 What I Learned

  Working with structures in C
  File input/output handling
  String parsing using `strtok`
  Sorting algorithms implementation
  Building menu-driven CLI applications

---

📌 Future Improvements

  Add partial search (not only exact match)
  Improve input validation and error handling
  Add case-insensitive search
  Improve UI formatting
  Support dynamic memory allocation instead of fixed array size

---

👨‍💻 Author

Semester 1 Computer Science Student

---

📄 License

This project is created for academic purposes.
