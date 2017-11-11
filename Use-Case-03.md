#### Description
Student should be able to unregister from courses

#### Preconditions
* User has courses registration window opened.
* User is registered for course he wants to unregister
#### Primary actor
User (Student)
#### Main scenario
1. User clicks on subject in registered subjects window ([See registered subjects window](https://i.imgur.com/9FQLIAl.png))
2. Additional window is opened
3. User clicks on "Unregister from course" button
4. Confirmation window with text "Are you sure you want to unregister from this course?" pops out
5. User clicks on "yes" button
6. User is removed from registered course.
#### Alternative scenarios
* If user clicks "no" in confirmation window, confirmation window is closed and he is redirected back to subjects list menu

tasks: [#25](../issues/25)  
tests: [#79](../issues/79)