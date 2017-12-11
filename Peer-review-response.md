## Bugs
   * Both obligatory and elective filters show all courses - This bug was fixed in 4th iteration
   * When user searches something with filter "all" and then switches to another filter, results are shown based on that search - This bug was also fixed
   * Once detailed search has been used, it can be hidden but not turned off again - Bug has been fixed. Detailed search can now be hidden.

## Design issues
   * Placement of "add to draft" and "register... " buttons creates unused space while search results are compressed - Good point, but we decided not to fix this issue, since it is not our primary target right now and there are lots of other points to develop. 

## Antipatterns
   * /spec folder contains tests, even though there is a separate folder /test for tests. - Test folder contains only automated tests, that are automatically run by software. /spec folder has templates for subjects and test data.

## Security
   * No issues found, since we only use mimic ÕIS data.

## Additional
   * There are no overlapping lesson times in example data - More data was added in 4th iteration
   * Assumed information about student in UC-6 is "some data that doesn't update" mentioned under known bugs, otherwise it's an issue - This feature will be added later.


