## General Website Requirements:
Inspection/Tests performed by Ajay
* Every page on the website will load within 2 seconds on the UW Wifi.
    * Use Google Chrome’s Performance Inspection test to test loading speed. A loading speed of under 2 seconds passes the test.
* The user can always get back to the homescreen within 3 clicks from any screen in the webpage they are at by clicking the “Home” button.
    * Manually test by navigating to the Home screen from each page and counting how many clicks it takes. Navigating to the Home screen within 3 clicks passes the test. 
* All screens of the website must be compatible with a screen reader by rendering semantic HTML, appropriately labeled elements, and alt/aria attributes.
    * Manually testing our website by using a screen reader on each page, though we only have limited experience with it. No errors thrown by the screen reader passes the test.
* Every page on the website must render a navigation bar at the top of the web page
    * Analyse our code to check that there is a navigation bar file component for all of our pages.
* All error popups must allow users to close them by clicking on the “try again” button.
    * Manually verify by clicking on the “try again” button. If clicking on the “try again” button closes the error popup, the test has passed. 
* All error popups must display text indicating the relevant error that occurred.
    * Analyse the code to ensure that all error messages contain appropriate text.

## Home Page Requirements:
Inspection/Tests performed by Ajay
* The home page must contain an empty input field that accepts UTF-8 characters to navigate to the do the problem set page if the user is logged in.
    * Analyse the home page component to ensure that there is an input field component that is initially empty and accepts UTF-8 characters.
* Users must be able to successfully access a problem set after generating a link for the problem set and inputting it into the input field if the user is logged in.
    * Manually testing by inputting a generated link into the input field and checking to see that it displays the correct problem set. If the correct problem set is displayed, the test has passed. 
* The homepage must contain a button labeled as “view leaderboards” that when clicked, redirects the user to the leaderboards page ignoring if they are logged in or not.
    * Manually test by clicking the “view leaderboards” button on the home page and checking that it redirects to the leaderboards page both when logged in and not. If the user is redirected to the leaderboards page, the test has passed. 
* The user must not be able to access a problem set from a given link unless they are logged in. After pressing the enter key and a valid problem set link is input into the text field, if the user is not logged in, they are redirected to the login page.
    * Manually test by inputting a generated link and pressing enter while not logged into an account to ensure that it redirects to the login page. If the user is redirected to the login page, the test has passed. 

## Navigation Bar Requirements:
Inspection/Tests performed by Ajay
* Users must be able to access global leaderboards based on problem set completions through the leaderboards button on the navigation bar, even if they are not logged in.
    * Manually test by clicking on the leaderboards button on the navigation bar while not logged into an account to ensure that it redirects to the global leaderboards page. If the user is redirected to the global leaderboards page, the test has passed. 
* If the user is not currently signed in to an account via the browser session, the navigation bar must not display the My Account button or the Log Out button.
    * Manually test by signing out of an account and checking that the navigation bar does not display the My Account button or Log Out button. If the navigation bar does not display the My Account button or Log Out button, the test has passed. 
* If the user is not currently signed in to an account via the browser session, the navigation bar must display the Create Account button.
    * Manually test by signing out of an account and checking that the navigation bar displays the Create Account button. If the Create Account button is displayed, the test has passed. 
* If the user is signed in to an account via the browser session the navigation bar must not display the Create Account button.
    * Manually test by signing into an account and checking that the navigation bar does not display the Create Account button. If the Create Account button is not displayed, the test has passed. 
* If the user is signed in to an account via the browser session the navigation bar must display the My Account button and the Log Out button in the top right corner of the page.
    * Manually test by signing into an account and checking that the navigation bar displays the My Account button and the Log Out button. If the My Account button is displayed, the test has passed. 

## Create Account Page:
Inspection/Tests performed by Zach
* Users must be able to create an account with a username and password that are less than 30 UTF-8 characters each. The user is unable to continue adding UTF-8 characters to either username or password input field above the 30 character limit. 
    * Manually test creating an account with a long username and password. If the user can successfully create an account with a username and password that are less than 30 UTF-8 characters each and is redirected to the login page, the test has passed. 
* The website must prevent users from creating an account without any characters in the username or password fields by displaying an error popup at the top of the page within the same window when the user clicks on the “create account” button.
    * Manually test creating an account without any characters. If an error message indicating invalid input is displayed when the user attempts to create an account with an empty username or password screen, the test has passed. 
* The website must display an error popup message on the top of webpage if either the username or password text input field is left empty and the user clicks on the “create account” button
    * Manually test creating an account without any characters. If an error message is displayed when either the username or password text input field is empty, the test has passed. 
* The website must display an error popup message on the top of webpage in the same window if the username input field contains UTF-8 characters that correspond to an existing username in the database after clicking on the “create account” button.
    * Manually test creating an account that already exists. If an error popup message is displayed at the top of the webpage if the user attempts to create an account with an existing username in the database, the test has passed. 
* The website must encrypt passwords using AES-256 and store this account information in a Firebase database
    * Analyze code to confirm that authentication information is encrypted in Firebase
* The website must redirect the user to the login page once they have successfully created an account on the ‘Create Account’ page after clicking on the “create account” button.
    * Manually test creating an account and being redirected. If the user is redirected to the login page after successfully creating an account, the test has passed. 

## Login Page:
Inspection/Tests performed by Zach
* Users must be able to login with the username and password that they registered with in the ‘Create Account’ page.
    * Manually test logging in with a username and password that exist in our database. If the user can successfully login with an existing username and password with no error popups shown or thrown, the test has passed. 
* The login page must display empty username, password input fields that accept UTF-8 characters, and a login button that redirects the user to the corresponding my account page if successfully authenticated.
    * Analyze code to confirm that empty UTF-8 fields exist on the login page
* The website must display an error popup on the same web page and browser window if the username and password input fields contain input that are not UTF-8 characters and they have clicked on the “login” button. 
    * Manually test logging in without text in the input fields. If an error popup is displayed and the user cannot successfully login, the test has passed. 
* The website must validate the login information with the backend account database to verify if its corresponding account exists after clicking on the “login” button.
    * Analyze code to confirm that account information is authenticated with the backend by checking if the credentials exist in the database. 
* The website must display an error message pop on the same webpage and window if the user entered a username or password that is not found in the account database after clicking on the “login” button.
    * Manually test logging in with an account that does not exist. If an error popup is displayed and the user cannot login with an account that does not exist, the test has passed. 
* The website must redirect the user to their my account page if their login credentials are verified successfully after clicking on the “login” button. 
    * Manually test logging in with an account that already exists. If no error popup is displayed and the user can successfully login, the test has passed. 

## Global Rankings Page:
Inspection/Tests performed by Brian
* The scores displayed on the page must be accurate before the webpage has finished loading within 2 seconds
    * Use Google Chrome’s Performance Inspection test to test loading speed. A loading speed of under 2 seconds passes the test.
* The usernames displayed on the page must correctly correlate to the amount of points displayed adjacent to it.
    * Manually look in Firebase to see if the displayed usernames and points are correctly correlated. Answers corresponding with their questions passes the inspection. 
* The amount of points accrued next to the name must correlate directly to the amount of problem sets a user has submitted with 100% completion, with one point being accrued for each problem set submitted with a score of 100%.
    * Manually login and complete a problem set to confirm points are being accrued. If the correct number of points are accrued for the user after completing a problem set, the test has passed.  
* All of the usernames and corresponding points accrued within the database must be displayed on the screen.
    * Manually login and check global rankings pages. If the usernames and corresponding points are displayed on the screen, the test has passed. 
* If the height of the list of usernames and scores exceeds the height of the screen, the user must be able to scroll vertically along the screen by scrolling on their mousewheel or keypad, clicking and dragging the scrollbar on the right hand side of the screen, or by using the up and down arrow keys on the keyboard.
    * Manually login and confirm correct scrolling functionality by scrolling with mousewheel/keypad, scrollbar, and up/down arrow keys. If the list of usernames and scores continues vertically while scrolling, the test has passed. 
* If two or more people have the same amount of points accrued at the time of the screen loading, then the person(s) who accrued the points first will be listed before the other(s).
    * Analyze code and use Google Chrome's inspection tool to check which persons accruement of points came in first. 

## My Account Page:
Inspection/Tests performed by Brian
* The information displayed on the my account page must display information (Username, E-mail, and total Points accrued) relating to the currently logged in account via the browser session
    * Manually login and check that the information displayed matches the data in Firebase. If the user account information displayed matches the user data stored in the database, the test has passed. 
* The points accrues displayed on the page must be accurate to the database within 2 second of the loading of the page.
    * Use Google Chrome’s Performance Inspection test to test loading speed. If the page is accurate to the database within 2 seconds of loading the page, the test has passed. 
* The points must be a direct reflection of the amount of problem sets the user has submitted with a score of 100%
    * Manually login and calculate the points that should be a direct reflection of the amount of problem sets submitted with a score of 100%. Then compare the manually calculated points to the points on the My Account Page. If the calculated points reflect the amount of problem sets submitted, the test has passed. 
* If the user clicks on the Delete Account button the page must request confirmation as a popup from the user on if they want to delete their account forever.
    * If the user clicks on the button to confirm the deletion the user must be removed from being logged in via the browser session and redirected to the landing page.
    * All the information within the database that is related to that account including Username, Account ID, Password, E-mail, and Points Accrued must be deleted from the database. If the account information does not exist in the database anymore, the test has passed. 

## Create Problem Set Page:
Inspection/Tests performed by Daniel
* The problem set webpage must allow and require users to create a title that is less than 60 UTF-8 characters by typing UTF-8 input into the empty create title text input field.
    * Proof that proves that a problem set cannot be created with a title greater than 60 UTF-8 characters. When the create problem set component receives input from the title text input field, the length of the string must not exceed 60 or else an error message is displayed indicating invalid input. When the component receives input from the title text input field and the length of the string is less than 60 UTF-8 characters long, no errors must be displayed and the user can save the desired problem set title in the database. 
* The problem set webpage must prevent users from creating a problem set without any UTF-8 characters in the title input field by displaying an error popup within the same browser window
    * Proof that proves the property of an error popup displayed on the screen when the user decides to create a problem set without any UTF-8 characters in the title input field. When the create problem set component receives input from the title text input field, the length of the string must be greater than 0 or else an error message is displayed indicating invalid input. When the component receives input from the title input text field and the length of the string is greater than 0, no error is thrown or displayed and the user can save the desired problem set title in the database. 
* The problem set webpage must require users to create questions and answers that are less than 60 UTF-8 characters in their corresponding initially empty input fields. The user is unable to add UTF-8 characters to the input field if the input field contains 60 characters. 
    * Proof that proves that a created problem set cannot contain questions and or answers that have greater than 60 UTF-8 characters in the database. When the create problem component set receives input from the problem and answer text input fields, the length of the string must be less than 60 UTF-8 characters or else an error message is displayed indicating invalid input. Otherwise, when the component receives input from question/answer fields and the strings are less than 60 characters, no error is displayed or returned indicating invalid input. 
* The problem set webpage must display a new question and answer empty input field directly below the last question and answer field row when clicking the “New Question” button.
    * Proof that proves that the create problem set component must display a new question answer input field when the New Question event is triggered. The precise property being proved here is the newly rendered JSX that should display the additional input fields.
* The problem set webpage must prevent users from creating questions without any UTF-8 characters in the corresponding answer field by displaying an error popup within the same browser window.
    * Proof that proves that when the create problem set component receives input from the answer fields, the length of the string must be greater than 0, or else an error message indicating invalid input is displayed. Otherwise, no error message is thrown or displayed indicating invalid input and the user can proceed with creating their problem set. 
* The problem set webpage must prevent users from creating answers without any UTF-8 characters in the paired question field by displaying an error popup within the same browser window.
    * Proof that proves that when the create problem set component receives input from the question fields, the length of the string must be greater than 0, or else an error message indicating invalid input is displayed. No error message is thrown or displayed indicating invalid input if the input strings are greater than 0 in length. 
* The problem set webpage must prevent users from creating a problem set by displaying an error popup within the same browser window when none of the Question/Answer fields contain any UTF-8 characters.
    * Proof that proves that when the create problem set component receives input from the question or answer fields, the length of the string must be greater than 0, or else an error message indicating invalid input is displayed. No error message is thrown or displayed indicating invalid input if the input strings are greater than 0 in length. 
* The problem set webpage must store a complete and structurally valid (all questions have answers, all fields have at least 1 UTF-8 character but less than 60  UTF-8 characters) problem set after the user has clicked “submit problem set” button.
    * Proof that proves that when the create problem set component submit problem set event is triggered and attempts to save the problem set data in the database, the string length of all question and answer sets must be less than 60 UTF-8 characters but at least 1, or else an error message indicating invalid input is displayed. 
* The problem set page must redirect the user when clicking on the “submit problem set” button to the created problem set page after creating a structurally valid and complete problem set.
    * Proof that proves that when the submit problem set event is triggered in the create problem set component, the component redirects and renders the created problem set component, indicating that the problem set is successfully created and saved. 


## Created Problem Set Page:
Inspection/Tests performed by Daniel
* The created problem set page must display a uniquely generated problem set link in UTF-8 for the user to copy and share to others. 
    * Run an automated test that takes the generated problem set link in UTF-8 and checks if the same problem set link exists in the database. If the newly generated link doesn’t exist in the database, the test has passed. Otherwise, the test has failed. 
* The created problem set page must display a button labeled as “Test Yourself” and redirects the user to the do the problem set page corresponding to the problem set if the user clicks on it.
    * Manually test by navigating to the created problem set page and checking if the “Test Yourself” button exists on the page and when clicked on, redirects the user to the corresponding do problem set page. If the user can click on a “Test Yourself” button and is redirected to the correct do problem set page that corresponds to the problem set they created, the test has passed. Otherwise, the test has failed. 
* The created problem set page must display a button labeled as “Create Another Problem Set” and redirects the user to the do the create problem set page the user clicks on it.
    * Manually test by navigating to the created problem set page and checking if the user can visibly see and click on a button “Create Another Problem Set” and is subsequently redirected to another create problem set page. If the user can view and click on a “Create Problem Set” button and is redirected to the create problem set page, the test has passed. Otherwise, the test has failed. 

## Do the Problem Set Page:
Inspection/Tests performed by Daniel
* The do the problem set page must display the questions and their corresponding empty input answer input fields on the page when accessing a problem set from a URL link in a browser window. 
    * Manual test by inputting a valid URL link that corresponds with an existing problem set in the database and checking if the user is redirected to the do problem set page that corresponds to the given problem set. If the user is redirected to the do problem set page corresponding to the provided URL link, the test has passed. Otherwise, the test has failed. 
* The do the problem set page must allow and require users to input answers that are less than 60 UTF-8 characters in their corresponding input fields. The user is unable to add UTF-8 characters to the answer input fields if the input field already contains 60 characters. 
    * Proof that proves that an error popup is displayed for the user when the do problem set component handles the form submission event and attempts to save the answer strings that are greater than 60 UTF-8 characters in length to the database. When the do problem set component handles the form submission event and receives answer strings lengths that are less than 60 characters, the answers are successfully saved to the database and the user can proceed to next steps. 
* The do the problem set page must display the title of the current problem set above the questions at the top of the webpage. 
    * Manual test by comparing the title of the problem set saved in the database in the do problem set component against the title being rendered on the page for the user at the top of the webpage. If the strings match, the test has passed. Otherwise, the test has failed. 
* The do the problem set page must display questions and corresponding answer input fields directly below the last question shown on the problem set page as the user scrolls down (if the number of questions/answers exceeds the number that can be displayed on the screen without scrolling).
    * Analyze render code in the do problem set component to ensure the questions and answers are adjacent to each other on the webpage. Also analyze code in the render function of the do problem set component to ensure that all question/answer pairs are displayed vertically and thus allows the user to scroll vertically to view all question/answer pairs. 
* The do the problem set page must display a button with the text “submit your answers!” that allows users submit their answers at the bottom of the page.
    * Analyze the render code in the do problem set component that proves that the render function of the do problem set component displays the “submit your answers!” button and also handles the onclick event handler where the user can successfully submit their answers to the database. 
* The do the problem set page must allow users to submit questions with empty corresponding answer input fields
    * Proof that proves that when the user attempts to submit answers with corresponding empty input fields, the “submit your answers!” event handler in the do the problem set component must allow answer UTF-8 strings to be of length 0 and not throw any errors by successfully saving the answers in the database and allowing the user to proceed to the finished problem set page. Answer UTF-8 strings of length 0 to 60 are accepted. 
* The do the problem set page problem set page must redirect the user when clicking on the “submit your answers!” button to the finished problem set page. 
    * Analyze the render code in the do problem set component to ensure that the “submit your answer” button is displayed and also triggers the event handler to redirect the user to the finished problem set page when triggered. 

## Finished Problem Set Page:
Inspection/Tests performed by Matt
* The finished problem set page must allow users to reattempt the problem set they just completed by clicking on the “try again” button.
    * Manual test the “try again” button and verify that it is the same problem set.
* The finished problem set page must display the percentage of questions they answered correctly in plaintext on the problem set they just answered, rounded down to the nearest whole number. 
    * Analyze the function which performs percentage calculation & rounding to verify correctness on edge cases.   
* The finished problem set page must display 10 of the highest scoring users for this problem set in plaintext, showing both their username and score. If there are ties in the highest scoring, the first users to achieve that score are given higher priority and are placed higher. If less than 10 users have attempted this problem set, this webpage only displays those that have, including the user who just attempted this problem set.
    * Manually test with problem sets which haven’t been answered before, a problem set with fewer than 10 responses and a problem set with greater than 10 responses which have the same score. Compare results to those expected from the database.
* The 10 scores displayed on the finished problem set page must be accurate to the database 1 second before the webpage has finished loading within 2 seconds
    * Analyze firebase code to ensure that the problem set information in the database is accurate before each user attempt, allowing the scores to be displayed quickly and on each completion
* The finished problem set page must display a button which allow users to create their own problem set within one click called “create your own problem set” and redirect the user to the create problem set page after clicking on it.
    * Manually test finishing a problem set then clicking the button to create a new problem set.
* The finished problem set page must display a button to redirect the user to the review problem set page called “review missed Q’s” and redirects the user to the missed problems page after clicking on it.
    * Manually test finishing a problem set then clicking the button to review missed questions.

## Review Problem Set Page:
Inspection/Tests performed by Matt
* The review problem set page must display the problem set questions and answers in plaintext corresponding to the set that a user wanted to review from finished problem set page as well as the answers submitted by the same user. 
    * Manually test answering a problem set then going to the review page and then verify the problem set is the same and that the answers are those submitted by the user on their last attempt.
* The review problem set page must display a checkmark icon next to the answers that the user provided correctly and an X icon for the incorrect answers during their most recent attempt of this problem.
    * Manually test answering some questions correctly and some incorrectly then going to the review page. Compare answers marked as incorrect with the database and answers marked as correct. 
* The review problem set page must not display the correct answer for problems which the user got wrong. 
    * Analyze the information sent from firebase to verify that the answer is never included.
* The review problem set page must display a button labeled “try again” and redirects the user to its corresponding do the problem set page after clicking on it.
    * Manually test answering a problem set then reviewing it, then using the “try again” button to make sure that it redirects to the correct page.

## Leaderboards Page:
Inspection/Tests performed by Matt
* The leaderboards page must display a title displaying “Top Solvers:” in plaintext at the top of the page above the users who completed the most problem sets to 100% completion. 
    * Manually compare the displayed “top solvers” to the firebase database.
* The leaderboards page must display the rank (as an integer number), the username in plaintext, and points of all users in plaintext who submitted answers in numerical order with highest scores at the top and lowest scores at the bottom. 
    * Analyze the firebase function which provides this information to make sure that it is all being sent, then analyze the function that requests this and displays it on the web page to verify that it is all being displayed.
* The website must display the rank, username, and points of lower ranked users directly below the last user shown on the leaderboards page as the user scrolls down.
    * Automate the comparison by writing a function which compares the displayed user’s rank to the one below it, verifying that the one displayed lower is a lower rank. 





For the code analysis and proof steps, we will test our verifications on each commit. This will ensure that our code is logically consistent and correct before it deploys. For our functional and manual tests, we will test our verifications on each deployment (5/23, 5/27, 5/30, and 6/6). This will ensure that our code works in the way that it is supposed to when it is published, even if we have already verified some of our code through code analysis. Code analysis and proofs will be tested by the developer that has pushed the commit as well as one other developer that is available to conduct the analysis. 
