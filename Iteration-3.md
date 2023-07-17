# Iteration 3 Information

## Goal:
App will implement user stories for student use. Student stories include viewing and editing personal data and registrations. Database will be updated as necessary to allow these records to be used (related tables and relationships). Visual consistency will be updated as well, along with updates for minor bug fixes as needed.

[cs6920_g1_UserStoriesVersion1_Iteration3.pdf](https://github.com/jp00213/Gradebook/files/11939610/cs6920_g1_UserStoriesVersion1_Iteration3.pdf)

* Alyssa will work on student self-viewing and editing profile information.
* Chiaosy will work on viewing history of student's classes and grades.
* Jen will work on student self-registration and viewing instructor contact info.
* All will work on bug fixes. Jen will also work on visual consistency with assistance from group as needed.

## Executable for Iteration 3 
[Gradebook-Iteration3a.zip](https://github.com/jp00213/Gradebook/files/12074099/Gradebook-Iteration3a.zip)

* To test Gradebook, please unzip files and run (double-click) on setup.exe
* All files in zip folder are currently required for testing, but the setup.exe is sets everything up!

Administrator login info: username is "username" and password is "password".

Teacher login info: username is either "tjones1" or "tsmith1" and password is "password"

Student login info: username is either "sjones1" or "ssmith1" and password is "password"

Note: Courses pre-entered are for all 3 semesters in the year 2023. Students are named "Student Jones" and "Student Smith" and Teachers are named "Teacher Jones" and "Teacher Smith". StudentID of 2 is valid for testing registration. Various courses have assignments pre-entered, generally the furthest down on the lists.

## Completed Items - COMING SOON

[COMPLETED_cs6920_g1_UserStoriesVersion1_Iteration3.pdf](https://github.com/jp00213/Gradebook/files/12065236/COMPLETED_cs6920_g1_UserStoriesVersion1_Iteration3.pdf)

All expected user stories were completed. Students can now view and edit their own profile (with a few intentional limitations, like Active/Disabled account status), view their current and historic grades, register themselves, and view teacher contact information. Corrections based on customer feedback were completed as well. Minor modifications to the database were made to add required features in this iteration.

In addition to planned user stories, overall aesthetics were improved. Forms with similar uses were made more uniform (though more work could be done here), and font sizes were matched where practical for content and space available.

Note: Accounts with matching information (SSN, for example) are possible, as there is not currently the ability to add user types (student/teacher/administrator) to the same Person record. In other words, one person could have three People records to be a student, a teacher, and an administrator. Further development will implement that functionality.

## Future Features

[cs6920_g1_UserStoriesVersion1_FutureIteration.pdf](https://github.com/jp00213/Gradebook/files/12065237/cs6920_g1_UserStoriesVersion1_FutureIteration.pdf)

Our next three major features are planned to be (as noted in pdf above): 

1. Teacher - Take and view attendance
2. Teacher - View grade report (such as average or passing percentage) for each class
3. Administration - Generate reports, like class enrollment reports by class type

In addition to the three major features mentioned above, a bug fix mentioned below would also be developed. Further uniformity of function will be applied in the form of minor enhancements, including a password change feature for teachers/administrators.

## Known Bugs

* In TeacherDashboard designer, a non-critical bug has not yet been fixed. Running the application works correctly, but opening the form file causes display errors. A future iteration will likely require a rebuild of some of the user controls to remove the error completely.

## Test Report

As with previous iterations, all logic-related items were tested using NUnit in Visual Studio. These tests included checking model creation and validation components. The forms were tested visually (as in Iteration 1 and 2), primarily by running the application and interacting with menus, tabs, text boxes, and buttons. Functionality of the database was tested by using these forms as intended (also as in Iteration 1 and 2), and then checking the database both externally (through LocalDB options in Visual Studio and a parallel database in MS SQL Server) as well as through any available form displays (such as data grids with related search options). Additionally, stored procedures, functions, and several math-related queries (using COUNT, for example) were tested in a parallel implementation of our database in SQL Server Management Studio.