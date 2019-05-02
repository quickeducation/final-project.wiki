# Architecture

## Database Component:
This component holds all of the data that is input to the website, including information about the user accounts and problem sets. The database also holds important information relating to the scores for each user in each of their completed problem sets as well as the overall completion score for each user. This component will talk to the problem set, authentication, and leaderboard components to receive and transmit the corresponding data. This component will be built using a Firebase datastore, which will handle input cleansing and load balancing.

### Data tables:
1. User table
    * ID (Unique int)
    * Username (String)
    * Password (String)
        * This value will be hashed and stored securely by Firebase
    * Overall score (int)
        * This value will be the number of 100% problem set completions for the user
    * Email (String)
2. Problem Sets
    * ID (Unique int)
    * Title (String)
3. Questions
    * ID (Unique int)
    * ProblemSetID (int)
    * Text (String)
4. Answers
    * ID (Unique int)
    * ProblemSetID (int)
    * Text (String)
5. QuestionToAnswer
    * QuestionID (int)
    * AnswerID (int)
    * ProblemSetID (int)
6. ProblemSetScores
    * ProblemSetID (int)
    * UserID (int)
    * HighScore (int)

### Connections:
1. Problem Set component
    * Input: Function call to store problem sets in database. Receives and stores information about new problem sets, including their questions and answers (stored as strings), and tracks problem set completions for the user.
    * Output: Function call to return problem set values. Returns questions and answers corresponding to a certain problem set ID given, outputs scores (as int) for a given user or a given problem set.
2. Authentication component
    * Input: Function call to store authentication values in database. Receives usernames and hashed password from login page (string), receives usernames, password, and email from signup page (string).
    * Output: None
3. Leaderboard component
    * Input: None
    * Output: Function call to return usernames (string) with the most number of problem set completions, or the top scorers on a particular problem set (string).

## Leaderboard Component:
The leaderboard component retrieves and displays the data pertaining to user scores for their completed problem sets. This could be the overall scores of users across all problem sets or problem set specific user scores. This component will talk to the database component and the do problem set component. 

### Data:
1. Problem Set Data
    * High Score (int)
    * Problem Set Scores (int)
2. User Data
    * Username (String)
    * User Scores (int)
    * Overall score (int)

### Functionality: 
1. getProblemSetData()
    * Input: Problem set id (int)
    * Retrieves the problem set data from the database component. Values include title, overall scores, high score (String or int)
2. getUserData()
    * Input: None
    * Output: Retrieves user overall scores from the database component (int)

3. displayData()
    * Input: None
    * Output: Displays leaderboard values on the page in leaderboard format. Values include username, overall score, high score. (JSX)


### Connections:
1. Database Component
    * Input: None
    * Output: Function call that returns problem set data or user data based on given request (string or int). Values include title, overall scores, high score.

2. Do Problem Set Component
    * Input: None
    * Output: Event handler that returns leaderboard values when the user has completed the current problem set (String or int)

## NavigationBar Component:
The navigation component retrieves information about whether or not the user is signed in, and based upon that it will display different navigation options for the user. This will be the main interface that the user utilizes to navigate throughout our website.

### Data:
1. Authentication Data
    * Is the user signed in (boolean)

### Functionality: 
1. displayNavBar()
    * Input: None
    * Output: Displays the navigation bar based upon whether or not the user is signed in or not (JSX).

### Connections:
1. Whatever component gathers authentication data
    * Communication: Event handler that determines if the user is logged in when they access any page that contains the navigation bar component. 
    * Input: None
    * Output: Returns a boolean indicating if the user is authenticated within the database 

## Problem Set Creation Component:
The problem set creation component displays a set of input fields, validates that they are filled in correctly, then passes that information to the database. Depending on the response from the database, this component will then either display further errors or redirect them to the created problem set page. In order to create a problem set they need to be logged in which means this component needs to interact with the database and the component that handles authentication.

### Data:
1. Authentication Data:
    * Is the user signed in (boolean)
2. Input Fields (Question/Answer)
    * The number of input fields displayed (integer > 0 but less than 30)
    * The current value of each input field (string)

### Functionality: 
1. addQuestion
    * Adds and displays 1 input field to the bottom of both the problem’s column and the answer’s column in the form (JSX).
    * If the user has already reached the maximum number of input fields, display an error popup notifying the user and don’t add any input fields. (JSX)

2. removeQuestion
    * Removes the bottom row from the problem and answer inputs. (JSX)
    * If the user has already reached the minimum number of input fields, display an error popup notifying the user and don’t remove any input fields (JSX).
    * If either of the input’s in the bottom row have any characters within them notify the user with a confirm prompt (JSX). If they accept the confirmation remove that field otherwise don’t.
3. submitProblemSet
    * Input: Plain text from input fields for question and answer (string).
    * validateUserInputs
        * Client-side validation, displays an error popup if an input field is empty.
        * Returns a boolean value which represents whether the input fields are formatted correctly.
    * displayLoadingScreen
        * While waiting for a response from the database this component should hide the input fields and overlay a spinner to indicate to the user that their problem set is being sent
        * Once the database component responds remove the spinner and the overlay used to hide the input fields.
    * If the server response indicates that the problem set was added to the database, display the created problem sets ID. If the server response indicates that it failed to add the problem est notify the user that it failed to create a new problem set with an error popup.

### Connections:
1. Database Component
    * Event handler after user has submitted questions to store in database.
    * Input: A list of problems, questions and a title for this problem set. (String)
    * Output: The unique ID given to the problem or a response indicating it failed to add this problem set. (int)

2. Authentication Component
    * Event handler that allows the user to view this component if they are authenticated.
    * Communication: Determines if the user is logged in when they access any page that contains the problem set component. 
    * Input: None
    * Output: Returns a boolean indicating if the user is authenticated within the database.

 
## Problem Set Answering Component:
The problem set creation component displays a list of questions paired with input fields, validates that they are filled in correctly, then passes that information to the database.  Depending on the response from the database, this component will then either display further errors or redirect them to the submitted problem page. In order to answer a problem set they need to be logged in which means this component needs to interact with the database and the component that handles authentication.

### Data:
1. Authentication Data:
    * Is the user signed in (boolean)
2. Input Fields
    * The current value of each input field (string)
3. Problem Set Data
    * The questions from the problem set they are answering (string)

### Functionality: 
1. submitProblems
    * validateUserInputs
        * Client-side validation, displays an error popup (JSX) if an input field is empty.
        * Returns a boolean value which represents whether the input fields are formatted correctly.
    * displayLoadingScreen
        * While waiting for a response from the database this component should hide the input fields and overlay a spinner to indicate to the user that the page is loading.
        * Once the database component responds remove the spinner and the overlay (JSX) used to hide the input fields.
    * If the database response indicates that the input it was sent was valid, the page then redirects (JSX) to the answered answer set page which contains the leaderboard component which relates to the problem set they just answered along with the number of questions they answered correctly on the last attempt. If this isn’t included in the response there will be an error popup (JSX) notifying the user that their input is invalid.


### Connections:
1. Database Component
    * Event handler that connects to database if the user is authenticated and when they submit the problem set.
    * Input: The unique ID (int) of this problem set and a list of values of the answer input fields. 
    * Output: The number (int) of questions they correctly answered on this problem set and the leaderboard data for this problem sets leaderboard component.

2. Authentication Component
    * Communication: Event handler. Determines if the user is logged in when they access any page that contains the problem set answering component. 
    * Input: None
    * Output: Returns a boolean indicating if the user is authenticated within the database 

## Authentication Component:
This component holds process the authentication for the username and password when logging in or signing up to the website. This authentication and encryption is done using the built-in features of Google Firebase. This component checks for validity of username and password entered when logging in, as well as prevents malicious inputs and restricts input types to those specified in our design spec.

### Data:
1. Input Fields
    * The UTF-8 text in the username and password input fields

### Functionality:
1. Process input
    * Sends input field content into Firebase authentication (string)
    * Receive confirmation of authentication success or failure (boolean)
    * Output: Reports success or failure to user (JSX), follows site protocol to redirect or ask for further input 

### Connections:
1. Database Component
    * Database checks if username and password exist
    * Database will encrypt and cleanse through Firebase authentication

