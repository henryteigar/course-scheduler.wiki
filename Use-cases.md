## Use Case 1
### Description
Student should be able to log into our system with their current UT (ÕIS 1) credentials.

### Preconditions
User is on log in page

### Primary actor
User (Student)

### Main scenario
1. User inserts his ÕIS 1 Username and Password in given fields
2. User clicks on log in button
3. User is logged in

### Alternative scenarios
1. If Username and Password don't match, the system lets him know that either Username or Password was incorrect.

## Use Case 2
### Description
Student should be able to search courses from UT database

### Preconditions
User is logged in ÕIS 2 and on registration page

### Primary actor
User (Student)

### Main scenario


### Alternative scenarios

## Use Case 3
### Description
Student should be able to register to courses open for registration

### Preconditions
User is logged in ÕIS 2 and on registration page with available subjects.
Subject is available for registration

### Primary actor
User (Student)

### Main scenario
1. User selects subject that he wants to register from subject list by clicking on corresponding checkbox.
2. User clicks on "register to selected courses" button
3. User is registered to subject.

### Alternative scenarios
1. User can also add subject to draft timetable by clicking "add course to draft table" button.

## Use Case 4
### Description
Student should be able to unregister from courses

### Preconditions
User has courses registration window opened.
User is registered for course he wants to unregister

### Primary actor
User (Student)

### Main scenario
1. User clicks on "manage registered courses" button
2. Additional window is opened
3. User clicks on "remove subjects" button
4. List of subjects is shown
5. User selects subject he wants to unregister by marking it in checkbox
6. User clicks on "Unregister from selected course" button
7. Confirmation window with text "Are you sure you want to unregister from this course?" pops out
8. User clicks on "yes" button
9. User is removed from registered course.

### Alternative scenarios
1. If user clicks "no" or "cancel" in confirmation window, confirmation window is closed and he is redirected back to subjects list menu
2. If user doesn't select any course from unregistration window, "Unregister from selected course" button is not active

