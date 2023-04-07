**Welcome to the EECS3311_Group_Project_Workspace wiki!**

On this repository you will find our project that we decided to implement for our EECS 3311 Group Project.
Our Project is called the **Hotel Property Management System (HPMS)**
The Intent of this project is to provide hotel staff an application where they can manage hotel operations such as creating, modifying and searching for reservations. These features will be our focus for iteration 1. In future iterations we will be implementing additional features such as authenticating and authorizing users, room management, process house keeping requests, and room service orders. In the last iteration we will implement additional features such as providing guests with an invoice for their stay, and applying discounts and promotions where applicable, as well as maintain records for employee profiles and payroll information. Below you can find links to our source code, system architecture,
Class UML diagrams, UML diagram report, log file, and old planning document.

Iteration 2 - Update (2023-03-09)
In Iteration 1, a user was able to create, find, and update a reservation using the HPMS. For Iteration 2, the major changes/additions made to the software were (1) a user login screen, (2) implementation of a real database, and (3) a credit card hide/show feature requested by the client team. The system architecture has remained the same and the structure of our source code has been better organized. Bugs from the previous iteration have also been addressed. 
The user login feature is now the first screen that appears once the application is launched. Once the user's credentials are verified, it allows access to the reservation screen, for the time being. This will change and will be dependent on the position of the user logging in to the system. Depending on which department they work in (e.g., Reservations, Front Desk, Housekeeping), the appropriate screen will appear after logging in. These additional screens/functionalities are to be implemented in the next iteration. 
The HPMS is now functional with the use of a real mySQL database as opposed to stubs used in the previous iteration. All data that is collected and saved now uses the database to store and retrieve the data (e.g., user login, reservation details). The transition from stubs to the real database was more challenging than initially thought.
The additional user story from the client team was a simple but essential feature of the application. Sensitive information such as customer credit card details should have limited access/viewability by application users. 
Overall, although the team wishes to have delivered more on additional user stories, the team worked diligently and cohesively to deliver on Iteration 2.

Iteration 3 - Update (2023-04-07)
For this iteration, the team completed functionalities for all three major users of the application. These were (1) a multi-tiered access to the hotel system based an employee's role/department; (2) front desk check-in, check-out, and billing; (3) housekeeping room status management; (4) and the employee management feature. 
Beginning with the login screen, users are only able to access the features that pertains to their department (e.g., front desk, housekeeping, manager). This is an important feature from the organization's perspective to limit access, prevent mishaps, and maintain security. 
For front desk, the user is able to search for all arrivals due-in for the present day, or search a specific arrival based off the reservation number. The front desk user is then able to select the reservation, assign a room based off the room type reserved, and check in the reservation. On the same interface, the user can search for all departures due-out or a specific departure based off the room number. During the check-out process, the billing screen populates to settle the charges incurred for the reservation. Following the bill settlement, the front desk user is then able to check-out the reservation. 
For the housekeeping department, the user sees the room status {dirty, clean, inspected} and reservation status {occupied, available} for all 50 rooms in the hotel. The user can filter the search for a specific range or room numbers, room status, or reservation status. Since they manage the cleaning of the rooms and need to communicate to front desk that a room is inspected and is able to use, the user is able to update the room status with two clicks of a button. 
For the employee management feature, a manager can add employee information (e.g., name, address, contact info, wage) and can search for existing employees who have been registered. An employee can access this information for viewing. 
All in all, the team is satisfied with the current release of the application as it covers all of the major user stories that were originally planned and have an MVP. Due to the time constraint, the team could not deliver on certain aspects of the user stories such as accounting for the extra add-ons for a reservation (e.g., parking, wifi) as well as possibly other products and services. Approaching the deadline, the main focus was on being able to complete a full cycle of a reservation with the application. In this regard, the team feels they accomplished this.  

Source Code: https://github.com/Miguel-Graham/EECS3311_Group_Project_Workspace/tree/main/Hotel%20Property%20Management%20System/src/application

System Architecture: https://github.com/Miguel-Graham/EECS3311_Group_Project_Workspace/blob/main/ARCHITECTURE%20SKETCH.pdf

Class UML Diagrams: https://github.com/Miguel-Graham/EECS3311_Group_Project_Workspace/blob/main/class_diagrams.drawio.png

Class UML Diagram Report: https://github.com/Miguel-Graham/EECS3311_Group_Project_Workspace/blob/main/class_diagram_report.pdf

Log File: https://github.com/Miguel-Graham/EECS3311_Group_Project_Workspace/blob/main/Log.txt

Old Planning Document: https://github.com/Miguel-Graham/EECS3311_Group_Project_Workspace/blob/main/Planning%20Document.pdf

Updated Planning Document: https://github.com/Miguel-Graham/EECS3311_Group_Project_Workspace/blob/main/Updated%20Planning%20Document.pdf
