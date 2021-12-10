## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the /users/signup page:
     * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.
     * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
      my valid entries (except my password).
     * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /log-in page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form and be redirected to 
      the questions page /questions.
    * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
      my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.in without needing to 
    * refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
     * I can click on a Demo User button to log me in and allow me access as a normal user.
     * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the dashboard with recent questions.
    * So that I can easily log out to keep my information secure.

# Question

## Searching Questions
* As a logged in user or logged out user, I want to be able to search a question/topic and be redirected to a list of questions that match my search criteria/topic.

## Create Questions

* As a logged in user, I want to be able to post new questions.
  * When I'm on the /questions page:
    * I can write and submit a new question.
    * So that I can ask questions and get the thoughts of the community.

## Create Answers

* As a logged in user, I want to be able to post new answers.
  * When I'm on the /questions/:id page:
    * I can write and submit a new answer.
    * So that I can ask answer question and help other in the community.

## Create Comments

* As a logged in user, I want to be able to post new comments to answers.
  * When I'm on the /answers/:id page:
    * I can write and submit a new comment.
    * So that I can share my comments with the community.

## Viewing Questions

* As a logged in user, I want to be able to view a selection of the most recent questions.
  * When I'm on the /home page:
    * I can view the ten most recently posted questions.
    * So that I can read and comment on the answers from the community.
    * As a logged in or logged out user, I want to be able to view a specific questions and its associated 
      answers, comments and upvote.
  * When I'm on the /question/:id page:
    * I can view the content of the question, as well as the associated answers, comments and upvotes.
    * So that I can read a comment, and add my own comments and upvotes in the comments.

## Updating Question

* As a logged in user, I want to be able to edit my questions by clicking an Edit button associated with the 
  question anywhere that question appears.
  * When I'm on the /questions/:id page:
    * I can click "Edit" to make permanent changes to questions I have posted.
    * So that I can fix any errors I make in my question.

## Deleting Question

* As a logged in user, I want to be able to delete my question by clicking a Delete button associated with 
  the question anywhere that question appears.
  * When I'm on the /questions/:id, or /users/:id/questions pages:
    * I can click "Delete" to permanently delete a question I have posted.
    * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Viewing an Answer

* As a logged in user, I want to be able to view a selection of the most recent answers to a questions.
  * When I'm on the /questions/:id page:
    * I can view the ten most recently posted answers.
    * So that I can read and comment on the answers/comments from the community.
    * As a logged in or logged out user, I want to be able to view a specific question and its associated 
      answers, comments and upvote.
  * When I'm on the /question/:id page:
    * I can view the content of the question, as well as the associated answers, comments and upvotes.
    * So that I can read an answer, add my own answer, and upvotes to the comments of answers.

## Updating an Answer

* As a logged in user, I want to be able to edit my answers by clicking an Edit button associated with the 
  question anywhere that question appears.
  * When I'm on the /questions/:id page:
    * I can click "Edit" to make permanent changes to answer I have posted.
    * So that I can fix any errors I make in my answer.

## Deleting an Answer

* As a logged in user, I want to be able to delete my answer by clicking a Delete button associated with 
  the question anywhere that question appears.
  * When I'm on the /questions/:id page:
    * I can click "Delete" to permanently delete a answer I have posted.
    * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Viewing a Comment

* As a logged in user, I want to be able to view a selection of the most recent comments to an answer.
  * When I'm on the /questions/:id page:
    * I can see the comments associated with the answers to questions.
    * So that I can read and comment on the answers/comments from the community.
    * As a logged in or logged out user, I want to be able to view a specific comment.
    * I can view the content of the question, as well as the associated answers, comments.
    * So that I can read an answer, add my own answer, and upvotes to the comments of answers.

## Updating a Comment

* As a logged in user, I want to be able to edit my comment by clicking an Edit button associated with the 
  answer anywhere that question appears.
  * When I'm on the /questions/:id page:
    * I can click "Edit" to make permanent changes to a comment I have posted.
    * So that I can fix any errors I make in my comment.

## Deleting a Comment

* As a logged in user, I want to be able to delete my comment by clicking a Delete button associated with 
  the comment anywhere that comment appears.
  * When I'm on the /questions/:id pages:
    * I can click "Delete" to permanently delete a comment I have posted.
    * So that when I realize I shouldn't have publicly said something, I can easily remove it.