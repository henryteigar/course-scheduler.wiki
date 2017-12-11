#### Description
In visual draft timetable student should be able to change subjects time by dragging subject to available slots. Available slot should be shown by software.
#### Preconditions
* Student is logged in
* Student has some subjects added to draft timetable
#### Primary actor
User (Student)
#### Main scenario
1. Student clicks and holds on subject (represented as box in visual timetable) he wants to change time of. ([See visual timetable](https://i.imgur.com/vBP5l2r.png))
2. Software shows available slots where student can put his subject
3. Student drags subject into available slot.
4. Subjects time is changed
#### Alternative scenarios
If subject has only one available time (the one that student has at the moment), software doesn't show any available slots and time cannot be changed.

tasks: [#21](../issues/21), [#107](../issues/107)   
tests: [#82](../issues/82)  
