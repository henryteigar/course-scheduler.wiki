## 3rd iteration
**Live demo:** http://course-scheduler.me:3000

**New features:**
* **Detail search**
    * adsad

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