## Use Case 1
#### Description
Student should be able to log into our system with their current UT (ÕIS 1) credentials.
#### Preconditions
* User is on log in page
#### Primary actor
User (Student)
#### Main scenario
1. User inserts his UT Username and Password in given fields
2. User clicks on log in button
3. User is logged in
#### Alternative scenarios
* If inserted Username or Password is incorrect, then the system will notify that the Username or Password is incorrect.
* If the Username or Password field is left empty, then the system will notify that the Username or Password field is empty.

## Use Case 2
#### Description
Student should be able to register to courses open for registration
#### Preconditions
* User is logged in ÕIS 2 and is on registration page with available courses.
* Course is available for registration
#### Primary actor
User (Student)
#### Main scenario
1. User selects a course he wants to register to from a courses list by clicking on a corresponding checkbox.
2. User clicks on "register to selected courses" button
3. User is registered to subject.
#### Alternative scenarios
* User can also add subject to draft timetable by clicking "add course to draft table" button. ([UC-4](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-4))


## Use Case 3
#### Description
Student should be able to unregister from courses

#### Preconditions
* User has courses registration window opened.
* User is registered for course he wants to unregister
#### Primary actor
User (Student)
#### Main scenario
1. User clicks on "manage registered courses" button
2. Additional window is opened
3. User clicks on "remove subjects" button
4. List of subjects is shown
5. User selects subject he wants to unregister by marking it in checkbox
6. User clicks on "Unregister from selected course" button
7. Confirmation window with text "Are you sure you want to unregister from this course?" pops out
8. User clicks on "yes" button
9. User is removed from registered course.
#### Alternative scenarios
* If user clicks "no" in confirmation window, confirmation window is closed and he is redirected back to subjects list menu
* If user doesn't select any course from unregistration window, "Unregister from selected course" button is not active

## Use Case 4
#### Description
Student should be able to add courses to the draft timetable
#### Preconditions
* User is logged in ÕIS 2 and on registration page with available subjects.
* Subject is available for registration
#### Primary actor
User (Student)
#### Main scenario
1. User selects subject that he wants to register from subject list by clicking on corresponding checkbox.
2. User clicks on "add course to draft table" button
3. Selected course is added to drafttable.

#### Alternative scenarios
no alternative scenarios

## Use Case 5
#### Description
Student should be able to register to all courses in draft timetable at the same time.
#### Preconditions
* User is on registration page
* User has selected subjects he wants to register for
* User has selected subjects in draft timetable
#### Primary actor
User (Student)
#### Main scenario
1. User clicks on "Register to courses" button
2. User is registered to selected courses
#### Alternative scenarios
* If User doesn't have any courses in draft timetable he is notified about it after he clicks the "Register to courses" button
* If a course has too many students and the User clicks "Register to courses" butten, then he is notified about it and asked whether he wants to be in queue for current subject, if that is available.
* If the registration deadline has passed and the User clicks "Register to courses" butten, then he is notified about it.

## Use Case 6
#### Description
Student should be able to see, how many EAP-s he has selected and recommendation of number of EAP-s he can select.
#### Preconditions
* User is logged in ÕIS 2 and on registration page.
#### Primary actor
User (Student)
#### Main scenario
1. There are 3 columns on top of the screen where student can see how many EAP-s he has selected as compulsory, elective and optional courses. Recommended number of EAP-s is also shown. ([See prototype](https://github.com/henryteigar/course-scheduler/wiki/Initial-design-and-layout))

#### Alternative scenarios
no alternative scenarios



## Use Case 7
#### Description
Student should be able to search courses from UT database
#### Preconditions
* User is logged in ÕIS 2 and on registration page.
#### Primary actor
User (Student)
#### Main scenario
1. Student clicks on search bar
2. Student types name of Subject he wants to register
3. Search results are shown. Search results contain:
•	Course formal code
•	Name of the course
•	Subject EAP count
•	Lecturer
•	Lecture and practice times

#### Alternative scenarios
* If there is no such course, software tells: “No courses found”
* If student makes typo, software wont find course.


## Use Case 8
#### Description
Student should be able to search courses from UT database
#### Preconditions
* User is logged in ÕIS 2 and on registration page.
#### Primary actor
User (Student)
#### Main scenario
1. Student clicks on search bar
2. Student types name of Subject he wants to register
3. Search results are shown

#### Alternative scenarios
* If there is no such course, software tells: “No courses found”
* If student makes typo, software wont find course.

## Use Case 9
#### Description
Student should be able to use advanced search
#### Preconditions
* User is logged in ÕIS 2 and on registration page.
#### Primary actor
User (Student)
#### Main scenario
1. Student clicks on advanced search
2. Advanced search window opens

#### Alternative scenarios
no alternative scenarios


## Use Case 10
#### Description
Student should have additional search
#### Preconditions
* User is logged in ÕIS 2 and on registration page.
#### Primary actor
User (Student)
#### Main scenario
1. Student has 4 possible options (can click on 4 buttons)
•	Student clicks regular search (is clicked by default)
•	Student clicks personal search (personal search contains subjects, that student has chosen in his curricula)
•	Student clicks on compulsory search (compulsory search contains only subjects that are compulsory for student)
•	Student clicks on elective search (elective search contains only elective subjects)
2. Student types name of Subject he wants to register
3. Search results are shown
#### Alternative scenarios
* If there is no such course, software tells: “No courses found”
* If student makes typo, software wont find course.



## Use Case 11
#### Description
student should be able to see more information about the course
#### Preconditions
* Student has typed in course name into search tab
* There are some results shown in window
#### Primary actor
User (Student)
#### Main scenario
1. Student hovers over some course in search menu
2. Additional information about course is shown (Name of main lecturer, his/her email, time schedule etc)
#### Alternative scenarios
no alternative scenarios

## Use Case 12
#### Description
student should be able to see more information about the course
#### Preconditions
* Student has typed in course name into search tab
* There are some results shown in window
#### Primary actor
User (Student)
#### Main scenario
1. Student hovers over some course in search menu
2. Additional information about course is shown (Name of main lecturer, his/her email, time schedule etc)
#### Alternative scenarios
no alternative scenarios

## Use Case 13
#### Description
Student should be able to see courses that he has in the draft timetable
#### Preconditions
* Student is logged in
#### Primary actor
User (Student)
#### Main scenario
1. Student scrolls down to see draft table courses list, where he can see name of course, subject EAP count, number of students registered to course  and his preferences about group or teacher (by default there are no preferences). He can also see, how many EAP-s total he has selected for current semester.
#### Alternative scenarios
If no subjects are selected, container shows no courses and number of EAP-s is 0


## Use Case 14
#### Description
student should be able to select what group he wants to attend or which teacher practices he wishes to attend
#### Preconditions
* Student has added courses to draft table
#### Primary actor
User (Student)
#### Main scenario
1. Student clicks on Lock symbol 
2. Additional window is opened 
3. Student clicks on drop down list with all possibilities
4. Student selects what group he wants to attend.
5. Student presses OK
6. Group has been changed
#### Alternative scenarios
If no groups are available or group is predefined by lecturer, lock button is inactive.

## Use Case 15
#### Description
student should be able to select which teacher practices he wishes to attend
#### Preconditions
* Student has added courses to draft table
#### Primary actor
User (Student)
#### Main scenario
1. Student clicks on corresponding Lock symbol 
2. Additional window is opened 
3. Student clicks on drop down list with all teachers
4. Student selects what group he wants to attend.
5. Student presses OK
6. Group has been changed
#### Alternative scenarios
If teacher is predefined or only one teacher is available, lock button is inactive.


## Use Case 16
#### Description
student should be able to remove subjects from draft timetable
#### Preconditions
* Student has added courses to draft table
#### Primary actor
User (Student)
#### Main scenario
1. Student marks course he wants to remove by clicking on corresponding checkbox (Student can select more than one subject)
2. Student clicks on “Remove from timetable” button
#### Alternative scenarios
If no courses are selected, button “Remove from timetable”  is inactive

## Use Case 17
#### Description
Student should be able to see courses that he has registered to
#### Preconditions
* Student is logged in
#### Primary actor
User (Student)
#### Main scenario
1. Student scrolls down to proper place
2. Information about all subjects student has registered to is shown (Name, EAP count, Group, Teacher, Date of cancellation). Also student can see number of EAP-s total
#### Alternative scenarios
If student isn’t registered to any courses, no courses are shown and total EAP is 0.

## Use Case 18
#### Description
Student should be able to see courses that he has registered to
#### Preconditions
* Student is logged in
#### Primary actor
User (Student)
#### Main scenario
1. Student scrolls down to proper place
2. Information about all subjects student has registered to is shown (Name, EAP count, Group, Teacher, Date of cancellation). Also student can see number of EAP-s total
#### Alternative scenarios
If student isn’t registered to any courses, no courses are shown and total EAP is 0.


