As our project is part of a much bigger project (ÕIS 2), which is also in very early phase and the analysis of ÕIS 2 is still in progress, there is almost impossible to write down all functional requirements yet. But we still created some core requirements as seen below:

As of now, we have only one user role: "Student". There is a possibility that additional roles will be added in the future. 

1. Student should be able to log into our system with their current UT (ÕIS 1) credentials. ([Use Case 1]https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-1)
2. Student should be able to search courses from UT database  
   + Search result should contain the following information about every course:
      * Course formal code
      * Name of the course
      * Subject EAP count
      * Lecturer
      * Lecture and practice times
      * Info about maximum number of students and current registered number of students.  
   + Student may add additional filters to make a more detailed search
3. Student should be able to register to courses open for registration. [Use Case 2 ](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-2) 
4. Student should be able to unregister from courses [Use Case 3](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-3)
5. Student should be able to change the course group after registration before unregistration deadline.
6. Student should be able to add courses to the draft timetable* [Use Case 4](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-4) 
7. If course has a predefined timetable, student should easily register for courses intended to be taken this semester.  
8. Student should be able to see registered courses or courses on draft timetable in a visual representation.
9. Student should be able to register to all courses in draft timetable at the same time. [Use Case 5](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-5)

