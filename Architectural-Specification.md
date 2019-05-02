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
    * ProblemSetID
    * Text (String)
4. Answers
    * ID (Unique int)
    * ProblemSetID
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
    * Input: Receives and stores information about new problem sets, including their questions and answers, and tracks problem set completions for the user
    * Output: Returns questions and answers corresponding to a certain problem set ID given, outputs scores for a given user or a given problem set
2. Authentication component
    * Input: Receives usernames and hashed password from login page, receives usernames, password, and email from signup page
    * Output: None
3. Leaderboard component
    * Input: None
    * Output: Returns usernames with the most number of problem set completions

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
    * Retrieves the problem set data from the database component.
2. getUserData()
    * Retrieves the user data from the database component.
3. displayData()
    * Displays the data on the page in leaderboard format. 

### Connections:
1. Database Component
    * Input: None (Or request for data?)
    * Output: Returns problem set data or user data based on given request. 
2. Do Problem Set Component
    * Input: None
    * Output: Returns that the user has completed the current problem set and that the leaderboard for the current problem set should be displayed. 

## NavigationBar Component:
The navigation component retrieves information about whether or not the user is signed in, and based upon that it will display different navigation options for the user. This will be the main interface that the user utilizes to navigate throughout our website.

### Data:
1. Authentication Data
    * Is the user signed in (boolean)

### Functionality: 
1. displayNavBar()
    * Displays the navigation bar based upon whether or not the user is signed in or not.

### Connections:
1. Whatever component gathers authentication data


## Problem Set Creation Component:
The problem set creation component displays a set of input fields, validates that they are filled in correctly, then passes that information to the database. Depending on the response from the database, this component will then either display further errors or redirect them to the created problem set page. In order to create a problem set they need to be logged in which means this component needs to interact with the database and the component that handles authentication.

### Data:
1. Authentication Data:
    Is the user signed in (boolean)
2. Input Fields
    The number of input fields displayed (integer > 0 but less than 30)
    The current value of each input field

### Functionality: 
1. addQuestion
    * Adds 1 input field to the bottom of both the problem’s column and the answer’s column in the form.
    * If the user has already reached the maximum number of input fields, display an error popup notifying the user and don’t add any input fields.
2. removeQuestion
Removes the bottom row from the problem and answer inputs. 
    * If the user has already reached the minimum number of input fields, display an error popup notifying the user and don’t remove any input fields.
    * If either of the input’s in the bottom row have any characters within them notify the user with a confirm prompt. If they accept the confirmation remove that field otherwise don’t.
3. submitProblemSet
    * validateUserInputs
        * Client-side validation, displays an error popup if an input field is empty.
        * Returns a boolean value which represents whether the input fields are formatted correctly.
    * displayLoadingScreen
        * While waiting for a response from the database this component should hide the input fields and overlay a spinner to indicate to the user that their problem set is being sent
        * Once the database component responds remove the spinner and the overlay used to hide the input fields.
    * If the server response indicates that the problem set was added to the database, display the created problem sets ID. If the server response indicates that it failed to add the problem est notify the user that it failed to create a new problem set with an error popup.

### Connections:
1. Database Component
    * Input: A list of problems, questions and a title for this problem set. 
    * Output: The unique ID given to the problem or a response indicating it failed to add this problem set. 
2. Authentication Component
 

## Problem Set Answering Component:
The problem set creation component displays a list of questions paired with input fields, validates that they are filled in correctly, then passes that information to the database.  Depending on the response from the database, this component will then either display further errors or redirect them to the submitted problem page. In order to answer a problem set they need to be logged in which means this component needs to interact with the database and the component that handles authentication.

### Data:
1. Authentication Data:
    * Is the user signed in (boolean)
2. Input Fields
    * The current value of each input field
3. Problem Set Data
    * The questions from the problem set they are answering

### Functionality: 
1. submitProblems
    * validateUserInputs
        * Client-side validation, displays an error popup if an input field is empty.
        * Returns a boolean value which represents whether the input fields are formatted correctly.
    * displayLoadingScreen
        * While waiting for a response from the database this component should hide the input fields and overlay a spinner to indicate to the user that the page is loading.
        * Once the database component responds remove the spinner and the overlay used to hide the input fields.


### Connections:
1. Database Component
    * Input: The unique ID of this problem set and a list of values of the answer input fields. 
    * Output: 
2. Authentication Component
 


## Authentication Component:
This component holds process the authentication for the username and password when logging in or signing up to the website. This authentication and encryption is done using the built-in features of Google Firebase. This component checks for validity of username and password entered when logging in, as well as prevents malicious inputs and restricts input types to those specified in our design spec.

### Data:
1. Input Fields
    * The UTF-8 text in the username and password input fields

### Functionality:
1. Process input
    * Sends input field content into Firebase authentication
    * Receive confirmation of authentication success or failure
    * Reports success or failure to user, follows site protocol to redirect or ask for further input

### Connections:
1. Database Component
    * Database checks if username and password exist
    * Database will encrypt and cleanse through Firebase authentication

