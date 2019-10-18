There's a Google doc with all the
[URLs, usernames and passwords for our test LMS instances.](https://docs.google.com/document/d/1p7XiZclKWDlkOxlcuHXdkrsGtemGeR5gQiJ4qUq7o00/)

The instructions here pertain to our shared, test BlackBoard Learn installation at https://blackboard.hypothes.is


Testing the process of launching assignments (as a student)
--------------------------------------------

You will need:

* The passwords for username `modelstudent` (our student user) and username `professor` (our instructor account). Both are set up as users in the course site Hypothesis 101.
* You can create assignments in the [Hypothesis 101](https://blackboard.hypothes.is/webapps/blackboard/execute/modulepage/view?course_id=_16_1&cmp_tab_id=_23_1&editMode=true&mode=cpview) course site or create your own course. 

## Important! Installing the Hypothesis LMS app in BlackBoard

Do not install Hypothesis "globally" as an administrator in our BlackBoard instance. Instead, before creating assignments as a teacher/instructor user, follow the instructions for [installing the Hypothesis LMS app as an instructor](https://web.hypothes.is/help/installing-the-hypothesis-lms-app-for-blackboard-instructor-guide/).

Make sure to create credentials at the correct "target" LMS site for your intended assignment creation, e.g.:

* Production: https://lms.hypothes.is/welcome
* QA: https://qa-lms.hypothes.is/welcome
* Local testing: http://localhost:8001/welcome

Testing the process of creating new assignments (as a teacher)
-----------------------------------------------

You will need:

* The `professor` login
* TODO Where to create assignments.

To create a new assignment, follow the knowledge base article for [creating Hypothesis-enabled readings in BlackBoard](https://web.hypothes.is/help/creating-hypothesis-enabled-readings-in-blackboard/#if-an-administrator-has-not-installed-the-app). Keep in mind that there are lots of different BlackBoard UIs; try not to be thrown by that.

Note that you can configure an assignment to:

* Use a public URL _or_ Google Drive document
* Be grade-able or not grade-able

Make sure to use the appropriate credentials for the environment you want to test against (see above).

Testing the process of launching assignments (as a student)
-----------------------------------------------
You will need:

* The `modelstudent` login
* TODO Instructions for launching an assignment