There's a Google doc with all the
[URLs, usernames and passwords for our test LMS instances.](https://docs.google.com/document/d/1p7XiZclKWDlkOxlcuHXdkrsGtemGeR5gQiJ4qUq7o00/)

Testing the process of creating new assignments (as a teacher)
-----------------------------------------------

You will need:

* You can either use the **SCRATCH AREA** in [Test Course 1](https://hypothesis.instructure.com/courses/83/)
  as a place to create new assignments in, or create your own course and use
  that.

* You can use the `eng+canvasteacher@hypothes.is` user account to create test assignments.
  This user is already set up as a teacher in Test Course 1.

* You can use the preinstalled QA and production instances of our app to test
  creating assignments.

To create a new assignment:

![Creating an assignment](images/canvas/creating-an-assignment.gif)

1. Click the <kbd>+ Assignment</kbd> button on the course home page.

   <details>
    <summary>Alternatively you can <strong>edit</strong> an existing assignment
    instead of creating a new one every time.</summary>

    <p>All of the steps that follow are the same whether editing or creating an
    assignment. The easiest way to edit an assignment is to launch the
    assignment and click the <kbd>Edit assignment settings</kbd> button on the
    left, this will take you to the same page as is used for creating new
    assignments:</p>

    <p><a href="editing-an-assignment.png" target="_blank" rel="noopener noreferrer"><img src="images/canvas/editing-an-assignment.png" alt="Editing an assignment" style="max-width:100%;"></a></p>
   </details>

2. Enter a title for your assignment

3. Choose <samp>External tool</samp> from the <samp>Submission type</samp> dropdown

4. Click <kbd>Find</kbd> to select which preinstalled external tool (LTI app) to use for the assignment

5. Choose the <samp>Hypothesis QA</samp> external tool

6. Canvas will now launch the Hypothesis LTI app's assignment configuration UI:

   ![Assignment configuration UI](images/canvas/assignment-configuration-ui.png)

   There are four different types of assignment that you can create, and you should test each one:

   1. Choose <kbd>Enter URL of web page or PDF</kbd>, enter the URL of a public HTML page, and click <kbd>Submit</kbd>
   2. Choose <kbd>Enter URL of web page or PDF</kbd>, enter the public URL of a PDF file, and click <kbd>Submit</kbd>
   3. Choose <kbd>Select PDF from Canvas</kbd>. Authorize Hypothesis to allow
      file access, if it asks you to. You should see a list of PDF files
      that've been uploaded to the Canvas course. Choose a file and click <kbd>Select</kbd>.
   4. Choose <kbd>Select PDF from Google Drive</kbd>. Authorize Hypothesis to
      allow Google Drive access if it asks you to. Select a PDF file from your Google Drive and click <kbd>Select</kbd>

   After submitting your choice of document you need to click <kbd>Select</kbd>
   again in Canvas, then scroll down to the bottom of the page and click
   <kbd>Save & publish</kbd>. Canvas should now launch the new assignment.

Testing the process of launching assignments (as a student)
--------------------------------------------

You will need:

* You can use the `eng+canvasstudent@hypothes.is` user account to test
  launching assignments as a student.
  This user is already set up as a student in Test Course 1.

[Test Course 1](https://hypothesis.instructure.com/courses/83/) contains
pre-created test assignments of different types for both QA and production:

![QA and production test assignments](images/canvas/qa-and-production-test-assignments.png)

All you have to do to test launching assignments as a student is login to the
`eng+canvasstudent@hypothes.is` account and launch each of these test
assignments. There are handy <kbd>Previous</kbd> and <kbd>Next</kbd> buttons at
the bottom of the page for moving between assignments, so you can quickly step
through them all:

![Launching assignments](images/canvas/launching-assignments.gif)
