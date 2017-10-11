As our project is part of a much bigger project (ÕIS 2), which is also in very early phase and the analysis of ÕIS 2 is still in progress, there is almost impossible to write down all functional requirements yet. But we still created some core requirements as seen below:

As of now, we have only one user role: "Student". There is a possibility that additional roles will be added in the future. 

1. Student should be able to log into our system with their current UT (ÕIS 1) credentials ([UC-1](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-1))
2. Student should be able to search courses from UT database. Search result should contain the following information about every course:
      * Course formal code
      * Name of the course
      * Subject EAP count
      * Lecturer
      * Lecture and practice times
      * Info about maximum number of students and current registered number of students.  
   + Student may add additional filters to make a more detailed search
3. Student should be able to register to courses open for registration. ([UC-2](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-2))
5. Student should be able to change the course group after registration before unregistration deadline.
6. Student should be able to add courses to the draft timetable* ([UC-4](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-4))
7. If course has a predefined timetable, student should easily register for courses intended to be taken this semester.  
8. Student should be able to see registered courses or courses on draft timetable in a visual representation.
9. Student should be able to register to all courses in draft timetable at the same time. ([UC-5](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-5))
10. Student should be able to see, how many EAP-s has he taken.  ([UC-6](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-6))
11. Student should be able to see recommended amount of EAP-s to take.  ([UC-6](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-6))
12. Student should be able to see following information about taken and recommended amount of EAP-s:  ([UC-6](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-6))
      * How many of EAP-s should be covered with compulsory courses
      * How many of EAP-s should be covered with elective courses
      * How many of EAP-s should be covered with optional courses
13. Student should be able to see courses that he has in the draft timetable in a separate container. In container there should be following information about the subject:
      * Name of the course
      * Subject EAP count
      * Number of students registered to the course
      * Students preference of the group he wants to attend
      * Students preference of teacher

14. In container with with selected subjects in draft timetable student should be able to select what group he wants to attend or what teacher practices he wishes to attend.
16. In container with with selected subjects in draft timetable student should be able to remove subjects from draft timetable
17. In container with with selected subjects in draft timetable student should be able to see, how many EAP-s he has selected.
15. Student should be able to see courses that he has registered to in different container. In container there should be following information about the subject:
      * Name of the course
      * Subject EAP count
      * Group he registered to
      * Name of main lecturer
      * Course cancellation deadline

4. In registered subjects container student should be able to unregister from courses in registered courses container([UC-3](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-3))
18. In registered subjects container student should be able to see, how many EAP-s he has taken
19. In virtual draft timetable student should be able to see subjects he has selected to timetable and subjects he already has registered to.
20. In virtual draft timetable student should be able to change subjects time by dragging subject to available slot. Available slot should be shown by software
21. In virtual draft timetable student should be able to see the difference between lectures and practices
22. In virtual draft timetable student should be notified to, if subjects overlap
23. Student should be able to register to all subjects in timetable.
24. Student should be able to use advanced search
25. Student should be able to search only compulsory subjects
26. Student should be able to search only elective courses
27. Student should be able to search courses based on his personal curriculum (In ÕIS 2.0 there should be new feature called personal curriculum, where student plans out all his studying years).
28. In search results student should be able to see more information about the course (main lecturer, email, timetable etc.) by hovering over the course