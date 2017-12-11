## Performance testing  
To test performance requirements of our application we used [Jmeter](http://jmeter.apache.org/) and [BlazeMeter](https://www.blazemeter.com/). The only non-functional requirement we tested using these tools was "Search function must not take more than 5 seconds", since it was only requirement, that acquired stress-testing (testing application under load similar to it's real-life conditions).

### Method description
To test the non-functional requirement we recorded steps, that user would do in order to search for subjects. After that we run recorded script on thread group of 100 users (similar number of users per minute that ÕIS has during registration time).

Test plan configuration is shown on the following screenshot.
![](https://i.imgur.com/Rk4Q42e.png)

### Results
Summary report is shown on the following screenshot
![](https://i.imgur.com/aaK58W5.png)

Here you can see, that searching functionality works really well. API average response time for searching was 352 milliseconds (0.4 seconds), which is very good. Worst time was about 3 seconds.

The most time was spent on actually getting to the main page (http://course-scheduler.me:3000). That however is not a problem, since our application will be part of bigger system and not self standing web app.

Summary graph is shown on the following screenshot. Y-scale is response time in milliseconds. Searching courses is marked as yellow line.
![](https://i.imgur.com/xkq0TN2.png)
[Link to full size image](https://imgur.com/a/7DJLI)

## CSS Validation:
According to jigsaw.w3.org we have 0 CSS mistakes.
![](https://jigsaw.w3.org/css-validator/images/vcss)
[Link to verification](https://jigsaw.w3.org/css-validator/validator?uri=course-scheduler.me%3A3000&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)

## Usability testing

For usability testing we had 6 users, 3 students currently studying in University and 3 non-students. The goal of testing was to see whether students, who already have experience in registering for subjects and using ÕIS 1 in general will find new registration approach easier and more comfortable than previous. Also we wanted to see whether users, who have not yet used ÕIS 1 and don't know about registration for courses will be able to figure out how to use our software (The idea is that first year students should feel confident and comfortable using this software). 

### Method description

We briefly explained, what our software is doing. After that testers were given a laptop with the application running and were asked to do various tasks as a regular user:
* Register for the subject (testers were given name of the subject)
* Register for any elective course you wish
* Register for any masters course of this year
* Add subjects to draft timetable (testers were given name of the subject)
* Lock groups of your choice
* Register to all subjects in draft timetable

These tasks cover non-functional requirements:
* User should be able to register for courses in draft timetable with 1 click
* Registration for random course should not take over 10 clicks

### Results
All testers managed the tasks required of them. All testers managed to register for courses in draft timetable in 1 click. Registration for random course took on average 7 clicks.

Some issues that were pointed:
* Some testers pointed out, that they would like to have tutorial on using this software.
* One tester mentioned, that software design seemed a little bit messy (too much blank space and unnecessary sidebar). Since this software is going to be integrated with ÕIS 2.0, design will change to suit more whole application, so there is no need to change it.

Overall testers were happy with product. All student testers said, that this software was much easier to use than ÕIS 1. Non-student testers said, that software is easy to use. 5 out of 6 testers also said, that they liked design and colors of application.
