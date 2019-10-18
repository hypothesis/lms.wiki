Testing the LTI App in Brightspace
==================================

There's a private devdata repo with all the
[URLs, usernames and passwords for our test LMS instances](https://github.com/hypothesis/devdata)
(Canvas, Blackboard, Moodle, ...)

Testing the process of creating new assignments (as a teacher)
-----------------------------------------------

You will need:

* You can either use the **SCRATCH AREA** in [Test Course 1](https://partners.brightspace.com/d2l/home/8383)
  as a place to create new assignments in, or create your own course and use
  that.

* You can use the `Hypothesis.F1` user account to create test assignments.
  This user is already set up as a teacher in Test Course 1.

* You can use the preinstalled QA and production instances of our app to test
  creating assignments.

To create a new assignment:

![Creating a new assignment](images/brightspace/creating-assignments.gif)

1. Login as `Hypothesis.F1` and go to [Test Course 1](https://partners.brightspace.com/d2l/home/8383)

2. Click the <kbd>Content</kbd> link in the top left

3. Click <kbd>Add Existing Activities</kbd> and select <kbd>External Learning Tools</kbd> from the dropdown

4. Click <kbd>Hypothesis (QA)</kbd>

5. Brightspace now creates an assignment with the same name as the LTI app
   installation. So you now need to rename the assignment to something else:

   1. Click on the <kbd>˅</kbd> icon next to the assignment name **Hypothesis (QA)**
      and select <kbd>Edit Properties In-place</kbd> from the dropdown menu.
   2. Now click on the assignment name **Hypothesis (QA)** to edit it and press
      <kbd>Enter</kbd> to save your new name

6. Finally, click on the <kbd>˅</kbd> icon next to the assignment name again
   and select <kbd>View Topic</kbd> to launch the assignment.

   Brightspace will now launch the Hypothesis LTI app, and the app will be
   showing its assignment configuration UI.

   This is an **unconfigured assignment**. At this point, if a student were to
   launch the assignment, they would see an error page.

   As a teacher you can configure the assignment by entering either a public
   HTML or PDF URL or choosing a file from Google Drive and clicking
   <kbd>Submit</kbd>.  Once a teacher has configured the assignment it becomes
   a **DB-configured assignment** and can now be launched by students.

Testing the process of launching assignments (as a student)
--------------------------------------------

You will need:

* You can use the `Hypothesis.S1` user account to test
  launching assignments as a student.
  This user is already set up as a student in Test Course 1.

[Test Course 1](https://partners.brightspace.com/d2l/home/8383) contains
pre-created test assignments of different types for both QA and production:

![QA and production test assignments](images/brightspace/qa-and-production-test-assignments.gif)

All you have to do to test launching assignments as a student is login to the
`Hypothesis.S1` account and launch each of these test assignments. There are
handy previous and next buttons at the bottom of the page for moving between
assignments, so you can quickly step through them all:

![QA and production test assignments](images/brightspace/launching-assignments.gif)