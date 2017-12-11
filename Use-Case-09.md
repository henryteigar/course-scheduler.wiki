#### Description
Student should have additional search
#### Preconditions
* User is logged in to Course Scheduler and on registration page.
#### Primary actor
User (Student)
#### Main scenario
1. Student has 4 possible options (can click on 4 buttons) ([See additional search options](https://i.imgur.com/pY771Ns.png))
* Student clicks regular search over all courses (is clicked by default)
* Student clicks personal search (personal search contains subjects, that student has chosen in his curricula)
* Student clicks on compulsory search (compulsory search contains only subjects that are compulsory for student)
* Student clicks on elective search (elective search contains only elective subjects)
2. Student types name of Subject he wants to register
3. Search results are shown
#### Alternative scenarios
* If there is no such course, software tells: “No courses found”
* If student makes typo, software wont find course.

tasks: [#54](../issues/54)  
tests: [#74](../issues/74)  