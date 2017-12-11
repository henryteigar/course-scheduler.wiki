## Introduction

For acceptance testing we used [Selenium IDE](https://addons.mozilla.org/en-US/firefox/addon/selenium-ide/). Since Selenium IDE can only be used in in Mozilla Firefox version 54 or lower and a lot of methods are deprecated.

## Method 1

To use Selenium test we had make recordings of typical user actions in our applications. Actions that we recorded were:  

test1:  
    * Log in the system using test credidentials  
    * Select Obligatory courses  
    * Select course with groups from there  
    * Click on "Register to chosen courses" button   
    * Select random group by clicking on drop down list  
    * Click register button   

test2:  
    * Log in the system using test credidentials  
    * Type in Finants  
    * Select course with groups from there  
    * Click on "Register to chosen courses" button   
    * Select random group by clicking on drop down list  
    * Click register button   

test3:  
    * Log in the system using test credidentials  
    * Select random course from registered courses  
    * Click on red cross to unregister   

After that we used Selenium to test whether subject appeared or dissapeared in visual timetable

Screenshots of tests created:
![](https://i.imgur.com/O8OYdBu.png)
![](https://i.imgur.com/RYuDYjI.png)
![](https://i.imgur.com/52ilOyG.png)

## Results

Since Selenium IDE does not work on latest Firefox version, we had to adjust some recordings to make tests more reproducible.
After all tests were done we made machine to repeat them. All tests passed.

Since we are using real ÕIS data, there is a lot of incomplete data, so there were some minor issues

Some issues found:
    * Some courses don't have groups and after registering it messes up interface

## Method 2

For the second method we used manual testing. 

Test1:  
    * Log in the system using test credidentials  
    * Type "prog" in the search bar  
    * Click on "Search" button  
    * Add a tick to course "Programming in C++"  
    * Click on "Register to chosen courses" button   
    * Select group "1. rühm"  
    * Click "Register" button  
    * Course "Programming in C++" appeared in "Registered courses" table  
    * Course "Programming in C++" occurrences appeared in the Timetable  
    * Click the red cross after the course "Programming in C++" in the "Registered courses" table  
    * Course "Programming in C++" disappeared from the "Registered courses" table  
    * Course "Programming in C++" occurrences disappeared from the Timetable  
    * Click on the Boy icon in the top right corner  
    * Click "Sign out"  

Test2:  
    * Log in the system using test credidentials  
    * Type "prog" in the search bar  
    * Click on "Search" button  
    * Add a tick to course "Programming in C++"  
    * Click on "Add to draft" button   
    * Course "Programming in C++" appeared in "Courses in draft" table  
    * Click on the black unlocked lock sign after the course "Programming in C++" in "Courses in draft" table  
    * Add a tick before group "1. rühm"  
    * Click "Lock groups" button  
    * Black unlocked lock sign changed to a green locked lock sign  
    * Click "Put automatically to timetable" button  
    * Course "Programming in C++" occurrences appeared in the Timetable  
    * Click "Register draft courses" button  
    * Course "Programming in C++" appeared in "Registered courses" table  
    * Course "Programming in C++" disappeared from the "Courses in draft" table  
    * Click the red cross after the course "Programming in C++" in the "Registered courses" table  
    * Course "Programming in C++" disappeared from the "Registered courses" table  
    * Course "Programming in C++" occurrences disappeared from the Timetable  
    * Click on the Boy icon in the top right corner  
    * Click "Sign out"  

Test3:  
    * Log in the system using test credidentials  
    * Type "prog" in the search bar  
    * Click on "Search" button  
    * Add a tick to course "Programming in C++"  
    * Click on "Add to draft" button   
    * Course "Programming in C++" appeared in "Courses in draft" table    
    * Click "Put automatically to timetable" button  
    * Course "Programming in C++" occurrences appeared in the Timetable, but with a lighter background color  
    * Click "Register draft courses" button  
    * Course "Programming in C++" appeared in "Registered courses" table  
    * Course "Programming in C++" disappeared from the "Courses in draft" table  
    * Click the red cross after the course "Programming in C++" in the "Registered courses" table  
    * Course "Programming in C++" disappeared from the "Registered courses" table  
    * Course "Programming in C++" occurrences disappeared from the Timetable  
    * Click on the Boy icon in the top right corner  
    * Click "Sign out"  

Test4:  
    * Log in the system using test credidentials  
    * Type "prog" in the search bar  
    * Click on "Search" button  
    * Add a tick to course "Programming in C++"  
    * Click on "Add to draft" button   
    * Course "Programming in C++" appeared in "Courses in draft" table  
    * Add a tick to course "Programming in C++" in "Courses in draft" table  
    * Click "Remove from draft" button  
    * Course "Programming in C++" disappeared from the "Courses in draft" table  
    * Click on the Boy icon in the top right corner  
    * Click "Sign out"  