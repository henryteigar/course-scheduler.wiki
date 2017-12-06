## Performance testing  
To test performance requirements of our application we used [Jmeter](http://jmeter.apache.org/) and [BlazeMeter](https://www.blazemeter.com/). The only non-functional requirement we tested using these tools was "Search function must not take more than 5 seconds", since it was only requirement, that acquired stress-testing (testing application under load similar to it's real-life conditions).

### Method description
To test the non-functional requirement we recorded steps, that user would do in order to search for subjects. After that we run recorded script on thread group of 100 users (similar number of users per minute that ÕIS has during registration time).

Test plan configuration is shown on the following screenshot.
![](https://i.imgur.com/Rk4Q42e.png)