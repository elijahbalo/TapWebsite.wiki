UC1
Title: Register User
Primary Actor: TapAttend User (Professor, TA, Student)
Goal: User of the system wants to register to the Tap Attend system in order to identify himself/herself before accessing its functions
Precondition: Tap Attend is ON
Postcondition: User is registered
Main scenario
1. 	User selects to register
2. 	Tap Attend asks the user to select what type of user (professor, TA or student)
3. 	User selects the user type
4. 	Tap Attend asks for students information
5. 	User enters the information
6. 	Tap Attend displays an acknowledgement message
Alternatives
5a. Incomplete information is provided
5a. 1. Tap Attend displays incomplete information error message
5b. User not found in system
5b. 1 Tap Attend displays invalid user error message.

UC2
Title: User log in
Primary Actor: TapAttend User (Professor, TA, Student)
Goal: User of the system wants to log in to the Tap Attend system in order to identify himself/herself before accessing its functions
Precondition: Tap Attend is ON and user is not logged in
Postcondition: User is logged in, and the operation choice menu is displayed with the right privileges
Main scenario
1. 	User selects to log in
2. 	Tap Attend asks the user to enter log in information
3. 	User enters login information
4. 	Tap Attend checks user authorization status
5. 	Tap Attend displays user’s operation choices
Alternatives
4a. Incorrect information is provided
4a. 1. Tap Attend displays incorrect log in credentials message
 
UC3
Title: User log out
Primary Actor: TapAttend User (Professor, TA, Student)
Goal: User of the system wants to log out of the Tap Attend system
Precondition: Tap Attend is ON and user is logged in
Postcondition: User is logged out
Main scenario
1. 	User selects to log out
2. 	Tap Attend asks user to confirm log out
3. 	Tap Attend displays logout acknowledgement
 
UC4
Title: Activate TapAttend
Primary Actor: TapAttend User (Professor, TA)
Goal: User of the system wants to activate Tap Attend system in order to record attendance
Precondition: Tap Attend is ON and user is logged in
Postcondition: Tap Attend is activated and attendance is being recorded
Main scenario
1. 	User selects for which course to activate Tap Attend
2. 	Tap Attend checks the schedule of selected course with real time
3. 	User select Activate
4. 	Tap Attend initializes and displays a green light to indicate students can tap their card
Alternatives
2a. The scheduled class times for the course doesn’t match, system displays cannot activation error message
4a. 1. Tap Attend displays incorrect log in credentials message

UC5
Title: Deactivate TapAttend
Primary Actor: TapAttend User (Professor, TA)
Goal: User of the system wants to deactivate Tap Attend system in order to stop recording attendance
Precondition: Tap Attend is activated for a particular course, user is logged in
Postcondition: Tap Attend is deactivated and attendance is no longer being recorded
Main scenario
1. 	User selects Deactivate
2. 	Tap Attend asks user to confirm deactivation
3. 	Tap Attend displays deactivation acknowledgement

UC6
Title: Check Attendance List
Primary Actor: Professor
Goal: Professor wants to view the list of students who attended class
Precondition: user is logged in
Postcondition: A list of students who attended class is displayed
Main scenario
1. 	Professor selects for which course he/she wants to see attendance list
2. 	Tap Attend displays a weekly view list of classes in which attendance was taken
3. 	Professor select the week of interest
4. 	A drop down menu of the classes that were held and attendance was recorded
5. 	Professor selects the class of interest
6. 	Tap Attend displays the list of all students whose cards were tapped for that specific class
Alternatives
2a. Tap Attend has not been activated for any classes in that course
4a. 1. Tap Attend displays no attendance record for this course
 
UC7
Title: Check Attendance Record
Primary Actor: User (Professor, Student)
Goal: User wants to see the percentage of classes attended so far based on number of time Tap Attend was activated
Precondition: User is logged in
Postcondition: A list of students and their attendance percentage is displayed
Main scenario
1. 	User selects for which course he/she wants to see attendance percentage
2. 	Tap Attend displays the list of all students and their respective attendance percentage based on the ratio of the number of times their cards were tapped to the number of times Tap Attend was activated