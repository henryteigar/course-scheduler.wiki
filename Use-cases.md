## Table of contents
[UC-1 Logging into system using UT credentials](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-1)  
[UC-2 Register to courses open for registration](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-2)  
[UC-3 Unregister from courses](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-3)  
[UC-4 Adding courses to draft timetable](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-4)  
[UC-5 Register to all courses in draft timetable](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-5)  
[UC-6 See number of EAP-s student has selected](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-6)  
[UC-7 Search courses](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-7)  
[UC-8 Advanced search](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-8)  
[UC-9 Additional search](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-9)  
[UC-10 Course information on hovering](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-10)  
[UC-11 See courses in draft table](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-11)  
[UC-12 Adding course directly to timetable](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-12)  
[UC-13 Select group student wants to attend](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-13)  
[UC-14 Select teacher, whose practises student wants to atted](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-14)  
[UC-15 Remove subjects from draft timetable](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-15)  
[UC-16 See registered courses](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-16)  
[UC-17 See courses in visual timetable](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-17)  
[UC-18 Change subjects time in visual timetable](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-18)  

## Use Case 1
#### Description
Student should be able to log into our system with their current UT (ÕIS) credentials (although connection with ÕIS 1/2 may be delayed due to client side legal restrictions)
#### Preconditions
* User is on log in page ([See login page](https://i.imgur.com/DFXtVQZ.png))
#### Primary actor
User (Student)
#### Main scenario
1. User inserts his UT Username and Password in given fields
2. User clicks on log in button
3. User is logged in
#### Alternative scenarios
* If inserted Username or Password is incorrect, then the system will notify that the Username or Password is incorrect.
* If the Username or Password field is left empty, then the system will notify that the Username or Password field is empty.

tasks: [#12](../issues/12)

## Use Case 2
#### Description
Student should be able to register to courses open for registration
#### Preconditions
* User is logged in to course scheduler and is on registration page with available courses.
* Course is available for registration
#### Primary actor
User (Student)
#### Main scenario
1. User selects a course he wants to register from a courses list by clicking on a corresponding checkbox. ([See search window](https://i.imgur.com/JSRfBce.png))
2. User clicks on "register to selected courses" button ([See button](https://i.imgur.com/LrTpWOR.png))
3. User is registered to subject.
#### Alternative scenarios
* User can also add subject to draft timetable by clicking "add course to draft table" button. ([UC-4](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-4)) ([See add course to draft table button]( https://i.imgur.com/Ocb85NF.png))

tasks: [#25](../issues/25)

## Use Case 3
#### Description
Student should be able to unregister from courses

#### Preconditions
* User has courses registration window opened.
* User is registered for course he wants to unregister
#### Primary actor
User (Student)
#### Main scenario
1. User clicks on subject in registered subjects window ([See registered subjects window](https://i.imgur.com/9FQLIAl.png))
2. Additional window is opened
3. User clicks on "Unregister from course" button
4. Confirmation window with text "Are you sure you want to unregister from this course?" pops out
5. User clicks on "yes" button
6. User is removed from registered course.
#### Alternative scenarios
* If user clicks "no" in confirmation window, confirmation window is closed and he is redirected back to subjects list menu

tasks: [#25](../issues/25)

## Use Case 4
#### Description
Student should be able to add courses to the draft timetable
#### Preconditions
* User is logged in to Course Scheduler and on registration page with available subjects.
* Subject is available for registration
#### Primary actor
User (Student)
#### Main scenario
1. User selects subject that he wants to register from subject list by clicking on corresponding checkbox. ([See search window](https://i.imgur.com/JSRfBce.png))
2. User clicks on "add course to draft table" button ([See button](https://i.imgur.com/Ocb85NF.png))
3. Selected course is added to drafttable.

#### Alternative scenarios
If user doesn't select any subjects, "add course to draft table" is inactive

tasks: [#22](../issues/22)

## Use Case 5
#### Description
Student should be able to register to all courses in visual draft timetable at the same time.
#### Preconditions
* User is on registration page
* User has selected subjects in draft timetable
#### Primary actor
User (Student)
#### Main scenario
1. User clicks on "Register to courses" button ([See button](https://i.imgur.com/22GqV1T.png))
2. User is registered to selected courses
#### Alternative scenarios
* If User doesn't have any courses in draft timetable "Register to courses" button is inactive
* If a course has too many students and the User clicks "Register to courses" button, then he is notified about it and asked whether he wants to be in queue for current subject, if that is available.
* If the registration deadline has passed and the User clicks "Register to courses" button, then he is notified about it.

tasks: [#25](../issues/25)

## Use Case 6
#### Description
Student should be able to see, how many EAP-s he has selected and recommendation of number of EAP-s he can select.
#### Preconditions
* User is logged in ÕIS 2 and on registration page.
#### Primary actor
User (Student)
#### Main scenario
1. There are 3 columns on top of the screen where student can see how many EAP-s he has selected as compulsory, elective and optional courses. Recommended number of EAP-s is also shown. ([See EAP data window](https://i.imgur.com/HIARm4r.png))

tasks: [#2](../issues/2)

#### Alternative scenarios
no alternative scenarios

## Use Case 7
#### Description
Student should be able to search courses
#### Preconditions
* User is logged in.
#### Primary actor
User (Student)
#### Main scenario
1. Student clicks on search bar ([See search window](https://i.imgur.com/JSRfBce.png))
2. Student types name of Subject he wants to register
3. Search results are shown. Search results contain:
      * Name of the course
      * Subject EAP count
      * Lecturer
      * Lecture and practice times
      * Info about maximum number of students and current registered number of students.
      * Course cancellation deadline
#### Alternative scenarios
* If student makes typo, software wont find course.

tasks: [#10](../issues/10), [#19](../issues/19)

## Use Case 8
#### Description
Student should be able to use advanced search
#### Preconditions
* User is logged in to Course Scheduler and on registration page.
#### Primary actor
User (Student)
#### Main scenario
1. Student clicks on advanced search ([See advanced search button](https://i.imgur.com/JrAxMXg.png))
2. Advanced search window opens

#### Alternative scenarios
no alternative scenarios

tasks: [#2](../issues/2)

## Use Case 9
#### Description
Student should have additional search
#### Preconditions
* User is logged in to Course Scheduler and on registration page.
#### Primary actor
User (Student)
#### Main scenario
1. Student has 4 possible options (can click on 4 buttons) ([See additional search options](https://i.imgur.com/pNyPnce.png))
* Student clicks regular search (is clicked by default)
* Student clicks personal search (personal search contains subjects, that student has chosen in his curricula)
* Student clicks on compulsory search (compulsory search contains only subjects that are compulsory for student)
* Student clicks on elective search (elective search contains only elective subjects)
2. Student types name of Subject he wants to register
3. Search results are shown
#### Alternative scenarios
* If there is no such course, software tells: “No courses found”
* If student makes typo, software wont find course.

## Use Case 10
#### Description
in search window student should be able to see more information about the course by hovering over it. ([See search window](https://i.imgur.com/JSRfBce.png))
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

tasks: [#19](../issues/19)

## Use Case 11
#### Description
Student should be able to see courses that he has in the draft timetable
#### Preconditions
* Student is logged in
#### Primary actor
User (Student)
#### Main scenario
1. Student scrolls down to see draft table courses list, where he can see name of course, subject EAP count, number of students registered to course  and his preferences about group or teacher (by default there are no preferences). He can also see, how many EAP-s total he has selected for current semester. ([See draft timetable](https://i.imgur.com/Nsbxiiu.png))
#### Alternative scenarios
If no subjects are selected, container shows no courses and number of EAP-s is 0

tasks: [#20](../issues/20)

## Use Case 12
#### Description
in draft timetable student should be able to add subject directly to visual timetable ([See draft timetable](https://i.imgur.com/Nsbxiiu.png))
#### Preconditions
* Student has added courses to draft table
#### Primary actor
User (Student)
#### Main scenario
1. User clicks on "Place subjects to timetable" button ([See button](https://i.imgur.com/zLvGxU1.png))
2. Software places automatically subjects to timetable taking account users preferences about group and teacher
#### Alternative scenarios
If there is no possible combination to put subjects to timetable, user is notified about it.

tasks: [#23](../issues/23)

## Use Case 13
#### Description
in draft timetable student should be able to select what group he wants to attend ([See draft timetable](https://i.imgur.com/Nsbxiiu.png))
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

tasks: [#22](../issues/22)

## Use Case 14
#### Description
in draft timetable student should be able to select which teacher practices he wishes to attend ([See draft timetable](https://i.imgur.com/Nsbxiiu.png))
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

tasks: [#22](../issues/22)

## Use Case 15
#### Description
student should be able to remove subjects from draft timetable
#### Preconditions
* Student has added courses to draft table
#### Primary actor
User (Student)
#### Main scenario
1. Student marks course he wants to remove by clicking on corresponding checkbox (Student can select more than one subject)
2. Student clicks on “Remove from timetable” button ([see Remove button](https://i.imgur.com/N5OfpIJ.png))
#### Alternative scenarios
If no courses are selected, button “Remove from timetable”  is inactive

## Use Case 16
#### Description
Student should be able to see courses that he has registered to
#### Preconditions
* Student is logged in
#### Primary actor
User (Student)
#### Main scenario
1. Student scrolls down to proper place
2. Information about all subjects student has registered to is shown (Name, EAP count, Group, Teacher, Date of cancellation). Also student can see number of EAP-s total ([See registered subjects window](https://i.imgur.com/9FQLIAl.png))
#### Alternative scenarios
If student isn’t registered to any courses, no courses are shown and total EAP is 0.

tasks: [#25](../issues/25), [#24](../issues/24)

## Use Case 17
#### Description
Student should be able to see registered courses or courses on draft timetable in a visual representation of timetable.
#### Preconditions
* Student is logged in
#### Primary actor
User (Student)
#### Main scenario
1. Student scrolls down to proper place
2. Visual timetable shows following information: ([See visual timetable](https://i.imgur.com/js7VUT2.png))
    * Name of subjects
    * Group you are registered to
    * Time and place of lectures and practices (Lectures and practices are made in different color for better User interface)
    * Whether student has already registered for subject (If student hasn't yet registered to the subject, it is marked as draft meaning student has selected this subject to his draft timetables) 
    * If subjects time overlaps, software notifies student by coloring subjects boxes into red color and adds additional exclamation mark.
#### Alternative scenarios
If student isn’t registered to any courses and doesn't have any courses in draft timetable, no courses are shown in timetable.

tasks: [#18](../issues/18), [#21](../issues/21), [#23](../issues/23)

## Use Case 18
#### Description
In visual draft timetable student should be able to change subjects time by dragging subject to available slots. Available slot should be shown by software.
#### Preconditions
* Student is logged in
* Student has some subjects added to draft timetable
#### Primary actor
User (Student)
#### Main scenario
1. Student clicks and holds on subject (represented as box in visual timetable) he wants to change time of. ([See visual timetable](https://i.imgur.com/js7VUT2.png))
2. Software shows available slots where student can put his subject
3. Student drags subject into available slot.
4. Subjects time is changed
#### Alternative scenarios
If subject has only one available time (the one that student has at the moment), software doesn't show any available slots and time cannot be changed.

tasks: [#21](../issues/21)
