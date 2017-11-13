To test our API endpoints we used [Postman](https://www.getpostman.com/) and [Mocha](https://mochajs.org/). Tests can be seen in [tests.js](https://github.com/henryteigar/course-scheduler/blob/master/test/tests.js) file. 
For the third iteration we wrote tests for three core cases: 
* Searching for courses
* adding courses to draft timetable 
* registration for courses. 

Corresponding endpoints are: 
* courses
* drafts
* registered-courses.

For courses endpoint main goal was to test whether our software can access the data. Since data for this table comes from ÕIS database we don't need to test adding and removing items from it.

For drafts and registered-courses endpoints we tested adding and removing courses from database and also checking whether we can access it.

Test results can be visible in [travis](https://travis-ci.com/henryteigar/course-scheduler/builds/59109687) (in Job Logs lines 3450-3470)

![](https://i.imgur.com/Jsm0cB9.png)