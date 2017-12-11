## 4rd iteration
**Live demo:** http://course-scheduler.me:3000
**Basic information:**
As OIS1 and OIS2 teams had delays in development pace, we didn't yet get the necessary API access for real data. So we instead generated again thousands of lines of demo data and all functional requirements that mention about using real data, will use demo data instead.
  
**Also as ÕIS 2 development is far from ending, then also we are going to continue developing our application in tight collaboration with ÕIS2 team. So all the bugs/inconveniences will be fixed during the following months.**

**Demo users**
* John Doe - Studies computer science - (username: john; password: john)
* Jane Doe - Studies economics - (username: jane; password: jane)
* 3rd testing user - Studies computer science - (username: test; password: test)

**Background**
* The application is fast-forwarded into spring registration period.
* For demo data limitations, you can only search courses that are opened for registration in spring.

**What has been added:**
* Huge dataset of real ÕIS1 data clone. We added over 7000 lines of data to our database.
* Login system
  * Logging out is done via clicking the profile picture in the upper right and then click sign out.
  * There is also a settings button, but this is just for placeholder and doesn't do anything.
  * In the login dialog, the field validation system has also been added.
* Timetable week selection mode in timetable header.
* Info about conflicting weeks in timetable header.
* Possibility to lock groups in drafts table.
  * There is a lock icon in drafts table in rows where there is a course wit multiple groups.
  * To be clear: if user select locked group, then the "put automatically to timetable" button will choose groups based on the locked courses.
* Possibility to automatically add fit draft courses to timetable
  * The "Put automatically to timetable" button acts like shuffle button at the moment. It doesn't find just the occurrences with no conflicts at the moment. It takes into account the locked groups preference. When one is pleased with current conflicts/no conflicts, then he should proceed to register to all courses.
  * Courses with no group selection will be put to timetable itself without the need to click this button.
* Possibility to register to all draft courses at once via the "Register draft courses" button under timetable.

**Things to consider:**
* Not all filters in detailed search have all the same values as in real ÕIS. 
* Registrated persons count under courses does not change because we are using demo data. As we will anyways start using real ÕIS api that handles these kinds of state updates itself, then there was no point in doing this ourselves.
* As we created so much demo data, there is always a chance that some of the data can be accidentally corrupted, which can result in errors in application. Mind that, this is just because of the missing/corrupt data. It is very very hard to self recreate a huge database, so I hope in case of such errors, it is reasonable.

**Explanations and inconsistencies with functional requirements**
[Functional-requirements](https://github.com/henryteigar/course-scheduler/wiki/Functional-requirements)
* Functional requirement nr 7: As creating descriptive etc. information for each course manually is almost impossible, so currently as we are using demo data, we disabled the functionality to be able to see more information about the course by hovering over the course
* Functional requirement nr 9: Just to be clear, that user is able to change group after registration by cancelling the registration and reregister to course. In the future, this will become more convenient.
* Functional requirement nr 15: We decided to remove the option to lock draft also by lecturer because, lecturer will be seen anyway under the course.
* Functional requirement nr 25: As the dragging function is also considered extra feature, we didn't put our time at this moment into this feature. This will be completed in the feature.

**Known bugs that will be fixed during the later development**
* If user clicks certain buttons too fast, data may get corrupted or misdisplayed. For example if clicking filters to fast, wrong results may be shown in certain cases.
* In timetable courses occurrences that overlap, are upon of each other. This is a visual problem and not part of core functionality.
* There are tiny visual bugs in different browsers, but this doesn't affect core functionality.

## 3rd iteration
**Live demo:** http://course-scheduler.me:3000  
**Just for information:** If the data will not be visible in our application, please contact us. Most probably there has been some runtime error in our server. This however will hopefully be very unlikely to happen. 

**Little explanation, how the program should work in the final iteration (not yet in this iteration) So it would be more easy to understand what we did for this iteration.**
One of the key differences in the registration process is the newly introduced concept "drafts". Drafts should help to solve the process of choosing the right groups and timings for the registered courses. 
For example: if a user wants register to specific course, he/she can first add it to the drafts table. In the drafts table user should be able to select between different groups and if satisfied, then finally register. In the drafts table, user will be able to also auto select courses to find optimal times.
Of course user can still directly register/unregister to courses as before. 

**NB!** As the software is still in very early beta, then we currently fully support only chrome browser. In other browsers there can be some visual problems.

**New visible features:**

* **Primary search filters**
    * One of the biggest advantages in new ÕIS course registration system will also be the much more simplifies search capabilities. So in this release there is now a possibility to choose between three major filters: "All" - all courses over the university, "Obligatory courses" - Courses which are in your curricula and which are compulsory to take, "Elective" - List of all of your elective courses. ![primary](https://i.imgur.com/wLxaYC0.png)
* **Detail search**
    * Detail search has been added to the search options. 
    * Detailed search can be opened from the button under the main search button: ![detail](https://i.imgur.com/vCQh2q7.png?1)
* **"Add to draft" and "Register to chosen courses" options have been added to the search area.** 
    * To register or add a course to the drafts, you need to select the checkbox before the course name.
    * If course is already in drafts or registered tables, one can still see the course from search results, but cannot add it again (this is intended to be like that).
    * If user registers directly to the course (by clicking "Register to chosen courses" the there will be additional popup window where user has to choose the desired group.
* **Draft table**
    * A new table called "Courses in draft" has been added.
    * Currently there is still missing the option to select desired groups in the draft table, but one can successfully still remove the course from the drafts table by selecting one or more of the courses and hitting the button "Remove from draft"
    * In this point of development the button "Put courses to timetable" has been disabled and the draft courses will be put instantly to the visual timetable.
* **Registered courses table**
    * A new table called "Registered courses" has been added.
    * There is a option to cancel the registration by clicking the red cross beside the course row. 
* **Timetable**
    * One of the most challenging feature is definitely the timetable addition. In this version we managed to develop the version of timetable which is capable of programatically display all the courses (including course name, time, group name, type, location etc.) in the registered and drafts table. 
    * At this point the button "Register draft courses" below the timetable is disabled and waits for future developments.
* **Login screen**
    * Login functionality is implemented but currently switched off due to data shortage from OIS development teams.
    * However the login screen can be accessed from http://course-scheduler.me:3000/login and "Sign in" button will simply redirect the user to main page (without logging in) 

**New behind the scenes development:**
Definitely the biggest challenge was to mimic ÕIS data endpoints (as the development teams from ÕIS have not yet implemented these). For this we created a huge data structure and setup a mock server to mock ÕIS potential api endpoints. We created a conversion methods to integrate more easily different data structures (eg ÕIS1 and ÕIS2) with out internal API. 
Some visual representation of the dataset we created:
![](https://i.imgur.com/sHxwoJi.png)
All these tiny squares are individual tables in our relational database and we created a ton of testdata (which is not 1:1 with real data - eg lecturers are matched with random courses etc). I can safely say that the dataset creation alone took several days and lots of sleepless nights to build. 

Also an initial documentation for our API endpoints is accessible from here: https://docs.google.com/document/d/14MRqb4is_x1VUNfQe8Kk2YmJyJNppF8o3-Pp62UPPzQ/edit#heading=h.tn6awjdf7deh

**Changes in scope and wiki in this iteration**
We did complete most of the tasks we hoped to complete. During the development we created very many new tasks as new problems and bugs arised constantly . There were many unforeseen drawbacks we didn't count for.
We moved some drafts preference and auto group finding possibilities to the next iteration. 

**Known bugs**
[Bug issues](https://github.com/henryteigar/course-scheduler/issues?q=is%3Aopen+is%3Aissue+label%3Abug)
Also not considered bugs, but as mentioned before, we still can't select preferred groups for drafts. We still can't register draft courses (we can however directly register from the search panel). Also some data (eg registered people count eg do not yet update. 

**Conclusion**
It is now possible to complete a full circle: 
1) Register to course or add to drafts
2) During registering you can select groups
3) You can unregister or remove course from drafts

## 2nd iteration
**Live demo:** http://course-scheduler.me:3000

**New features:**  
* Users can now search courses from the database ([Core Use Case 7](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-7)) Mind that as there are loyal restrictions at University of Tartu, we are using test database, not the real data. 
    * To test the new functionality simply write some subject title into the search bar and hit 'enter' or click the 'Otsi' button. As demo data is very limited, we added a functionality to type '*' into the search field to fetch all data. You can also search only by part of the whole title.
* Users can see statistical info about themselves. ([Use Case 6](https://github.com/henryteigar/course-scheduler/wiki/Use-cases#use-case-6)). Also due to the restrictions at university side, this is currently only testing data.
* Brand new layout and design initial implementation.

**Behind the scenes improvements:**
* Total integration with Travis CI - from build to deploy
* Systemwide advanced communication pattern implementation - Flux
* Complete structure boilerplate of all the ReactJs components
* Restful API implementation - API is running on http://course-scheduler.me:3000/api Example: http://course-scheduler.me:3000/api/courses

**Known bugs**
* There shouldn't be any direct bugs, but as the baseURL in out application is currently fixed to course-scheduler.me, then with some operations there can be connection errors in local development environments (not in LIVE demo). This will be fixed as soon as possible.