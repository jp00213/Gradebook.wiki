# Iteration 1 Information

## Goal: 
App will implement user stories for logging in students, teachers, and administrators with related database tables. App will also implement user stories for administrator to - add/update/search/view student and teacher records, and create/edit new classes and register students for them. Database will be implemented to allow these records to be used (related tables and relationships)

[Iteration 1 User Stories](https://github.com/jp00213/Gradebook/files/11647438/cs6920_g1_UserStories_iteration1.pdf)

* All student-related user stories (add, new, search, edit) are assigned to Chioasy
* All teacher-related user stories (add, new, search, edit) are assigned to Alyssa
* Creating the database, the login functions, creating classes and registering a student for them is assigned to Jen

## Executable for Iteration 1
[Gradebook-Iteration1.zip](https://github.com/jp00213/Gradebook/files/11793430/Gradebook-Iteration1.zip)
* To test Gradebook, please unzip files and run (double-click) on setup.exe
* All files in zip folder are currently required for testing, but the setup.exe is sets everything up!

Note: Administrator login info: username is "username" and password is "password".

Note: Courses pre-entered are for all 3 semesters in the year 2023. Students are named "Student Jones" and "Student Smith" and Teachers are named "Teacher Jones" and "Teacher Smith". StudentID of 2 is valid for testing registration.

## Completed Items
All intended user stories described above were completed, though some functionality is not uniformly implemented yet. Database use issues across some computers delayed some development, so aesthetics were postponed. The database was created, executable generation was tested, and a basic form was rolled out to all group members. Each member worked through their part, while troubleshooting database usage issues that resulted in using SQL Server for development and LocalDB instance for publishing the final project for 2 users. Testing was done as needed.

## Test Report
All logic-related items were tested using NUnit in Visual Studio. These tests included checking reproducibility of hashing passwords, as well as methods used for validation of data entry. The forms were tested visually, primarily by running the application and interacting with menus, tabs, text boxes, and buttons. Functionality of the database was tested by using these forms as intended, and then checking the database both externally (through LocalDB options in Visual Studio) as well as through any available form displays (such as data grids with related search options).