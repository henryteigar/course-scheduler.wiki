## Performance testing  
To test performance requirements of our application we used [Jmeter](http://jmeter.apache.org/) and [BlazeMeter](https://www.blazemeter.com/). The only non-functional requirement we tested using these tools was "Search function must not take more than 5 seconds", since it was only requirement, that acquired stress-testing (testing application under load similar to it's real-life conditions).

### Method description
To test the non-functional requirement we recorded steps, that user would do in order to search for subjects. After that we run recorded script on thread group of 100 users (similar number of users per minute that ÕIS has during registration time).

Test plan configuration is shown on the following screenshot.
![](https://i.imgur.com/Rk4Q42e.png)

### Results
Summary report is shown on the following screenshot
![](https://i.imgur.com/e9xMGrx.png)

Here you can see, that searching functionality works really well (Searching functionality is the last row with label http://course-scheduler.me:3000/api/courses?q=computer. q=computer means that input into searching field was "computer"). You can see, that API average response time for searching was 252 milliseconds (0.2 seconds), which is very good.

The most time was spent on actually getting to the main page (http://course-scheduler.me:3000). That however is not a problem, since our application will be part of bigger application and not self standing web app.
