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

## Usability testing