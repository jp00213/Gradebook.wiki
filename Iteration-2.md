# Iteration 2 Information
## Goal
App will implement user stories for teacher use, as well as extending administrator use. Administrator stories include allowing access to other dashboards, updating courses, and viewing registration details. Teacher stories include viewing past and present courses, creating assignments, and entering grades for those assignments. Database will be implemented to allow these records to be used (related tables and relationships)

[cs6920_g1_UserStoriesVersion1_Iteration2.pdf](https://github.com/jp00213/Gradebook/files/11793538/cs6920_g1_UserStoriesVersion1_Iteration2.pdf)

* Teacher related user stories are assigned to Chiaosy and Alyssa together
* Remaining administrator user stories and database modifications are assigned to Jen

## Executable for Iteration 2
[Gradebook-Iteration2a.zip](https://github.com/jp00213/Gradebook/files/11943340/Gradebook-Iteration2a.zip)

* To test Gradebook, please unzip files and run (double-click) on setup.exe
* All files in zip folder are currently required for testing, but the setup.exe is sets everything up!

Administrator login info: username is "username" and password is "password".

Teacher login info: username is either "tjones1" or "tsmith1" and password is "password"

Note: Courses pre-entered are for all 3 semesters in the year 2023. Students are named "Student Jones" and "Student Smith" and Teachers are named "Teacher Jones" and "Teacher Smith". StudentID of 2 is valid for testing registration. Various courses have assignments pre-entered, generally the furthest down on the lists.

## Completed Items
All intended user stories described above were completed, though some functionality is not uniformly implemented yet. Aesthetics are postponed until Iteration 3. Corrections based on customer feedback were completed as well. The database was modified to add required features in this iteration. Each member worked through their stories, with collaboration as needed to troubleshoot both the database and form features. Testing was done as needed. An error in displaying the designer for the TeacherDashboard exists. This error does not affect app function, and therefore a fix will be developed in Iteration 3.


## Test Report
All logic-related items were tested using NUnit in Visual Studio. These tests included checking model creation and more validation components. The forms were tested visually (as in Iteration 1), primarily by running the application and interacting with menus, tabs, text boxes, and buttons. Functionality of the database was tested by using these forms as intended (also as in Iteration 1), and then checking the database both externally (through LocalDB options in Visual Studio) as well as through any available form displays (such as data grids with related search options). Additionally, a stored procedure and several math-related queries (using COUNT, for example) were tested in a parallel implementation of our database in SQL Server Management Studio.
