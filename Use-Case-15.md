#### Description
Student should be able to see registered courses or courses on draft timetable in a visual representation of timetable.
#### Preconditions
* Student is logged in
#### Primary actor
User (Student)
#### Main scenario
1. Student scrolls down to proper place
2. Visual timetable shows following information: ([See visual timetable](https://i.imgur.com/vBP5l2r.png))
    * Name of subjects
    * Group you are registered to
    * Time and place of lectures and practices (Lectures and practices are made in different color for better User interface)
    * Whether student has already registered for subject (If student hasn't yet registered to the subject, it is marked as draft meaning student has selected this subject to his draft timetables) 
    * If subjects time overlaps, software notifies student by coloring subjects boxes into red color and adds additional exclamation mark.
#### Alternative scenarios
If student isn’t registered to any courses and doesn't have any courses in draft timetable, no courses are shown in timetable.

tasks: [#18](../issues/18), [#21](../issues/21), [#23](../issues/23)  
tests: [#82](../issues/82)