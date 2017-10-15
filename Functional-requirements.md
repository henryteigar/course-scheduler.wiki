As our project is part of a much bigger project (ÕIS 2), which is also in very early phase and the analysis of ÕIS 2 is still in progress, there is almost impossible to write down all functional requirements yet. But we still created some core requirements as seen below:

As of now, we have only one user role: "Student". There is a possibility that additional roles will be added in the future. 

1. Student should be able to log into system with their current UT (ÕIS 1) credentials ([UC-1](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-1))

2. Student should be able to search courses from UT database. Search result should contain the following information about every course: ([UC-7](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-7))
      * Name of the course
      * Subject EAP count
      * Lecturer
      * Lecture and practice times
      * Info about maximum number of students and current registered number of students.
      * Course cancellation deadline
3. Student should be able to use advanced search ([UC-8](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-8))
4. Student should be able to search only compulsory subjects ([UC-9](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-9))
5. Student should be able to search only elective courses ([UC-9](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-9))
6. Student should be able to search courses based on his personal curriculum (In ÕIS 2.0 there should be new feature called personal curriculum, where student plans out all his studying years). ([UC-9](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-9))
7. In search results student should be able to see more information about the course (main lecturer, email, timetable etc.) by hovering over the course ([UC-10](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-10))
8. Student should be able to register to courses open for registration. ([UC-2](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-2))
5. Student should be able to change the course group after registration and before unregistration deadline.
9. Student should be able to add courses to the draft timetable ([UC-4](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-4))
10. Student should be able to register to all courses in draft timetable at the same time. ([UC-5](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-5))
11. Student should be able to see, how many EAP-s has he taken.  ([UC-6](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-6))
12. Student should be able to see recommended amount of EAP-s to take.  ([UC-6](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-6))
13. Student should be able to see following information about taken and recommended amount of EAP-s:  ([UC-6](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-6))
      * How many of EAP-s should be covered with compulsory courses
      * How many of EAP-s should be covered with elective courses
      * How many of EAP-s should be covered with optional courses
14. Student should be able to see courses that he has in the draft timetable in a separate container. In container there should be following information about the subject: ([UC-11](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-11))
      * Name of the course
      * Subject EAP count
      * Number of students registered to the course
      * Students preference of the group he wants to attend
      * Students preference of teacher
15. In container with selected subjects in draft timetable student should be able to select what group he wants to attend ([UC-13](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-13))
16. In container with selected subjects in draft timetable student should be able to select which teacher practices he wishes to attend. ([UC-14](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-14))
17. In container with selected subjects in draft timetable student should be able to remove subjects from draft timetable ([UC-15](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-15))
18. In container with selected subjects in draft timetable student should be able to see how many EAP-s he has selected. ([UC-11](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-11))
19. In container with selected subjects in draft timetable student should be able directly add subjects to visual timetable ([UC-12](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-12))
20. Student should be able to remove subjects from draft. ([UC-15](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-15))
21. Student should be able to see courses that he has registered to in different container. In container there should be following information about the subject: ([UC-16](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-16))
      * Name of the course
      * Subject EAP count
      * Group he registered to
      * Name of main lecturer
      * Course cancellation deadline

22. In registered subjects container student should be able to unregister from courses ([UC-3](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-3))
23. In registered subjects container student should be able to see, how many EAP-s he has taken ([UC-16](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-16))
24. Student should be able to see registered courses or courses on draft timetable in a visual representation of timetable. ([UC-17](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-17))
25. In visual draft timetable student should be able to change subjects time by dragging subject to available slots. Available slot should be shown by software. ([UC-18](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-18))
26. In visual draft timetable student should be able to see the difference between lectures and practices. ([UC-17](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-17))
27. In visual draft timetable student should be notified if subjects overlap. ([UC-17](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-17))
28. Student should be able to register to all subjects at the same time in visual timetable. ([UC-19](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-19))