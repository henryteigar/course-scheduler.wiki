#### Description
Student should be able to register to all courses in visual draft timetable at the same time.
#### Preconditions
* User is on registration page
* User has selected subjects in draft timetable
#### Primary actor
User (Student)
#### Main scenario
1. User clicks on "Register draft courses" button ([See button](https://i.imgur.com/ShbcQ2H.png))
2. User is registered to selected courses
#### Alternative scenarios
* If User doesn't have any courses in draft timetable "Register draft courses" button is inactive
* If a course has too many students and the User clicks "Register draft courses" button, then he is notified about it and asked whether he wants to be in queue for current subject, if that is available.
* If the registration deadline has passed and the User clicks "Register draft courses" button, then he is notified about it.

tasks: [#25](../issues/25)  
tests: [#80](../issues/80)
