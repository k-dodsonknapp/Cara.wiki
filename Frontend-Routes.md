# User-facing routes

## `/`
This would be the landing page for be both the login and signup forms for Cara
> * `GET /` (would render the form for login or signup
> * `POST /`(would submit the login form or sign up form 

## `/home`
This page displays the ten most recent questions, answers, and upvotes, as well as a navigation bar with logout buttons Each question has an update and delete button if it belongs to the currently logged in user. Logged in users can upvote the questions on this page.
> * `GET /home`
> * `POST /questions/:id/upvote? or votes`
> * `DELETE /questions/:id/upvote? or votes`

## `/question`
This page displays a form with which a logged in user can draft a new Question, as well as a navigation bar with login/signup or logout buttons
> * `POST /question`

## `/questions/:id`
This page displays individual questions with associated comments and upvotes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the questions, this page also displays an update and delete button. Logged in users can upvote the questions or comments on this page, and can post comments. The logged in owners of those comments can update or delete them.
> * `GET /questions/:id`
> * `POST /questions/:id/upvotes`
> * `DELETE /questions/:id/upvotes`
> * `POST /questions/:id/comments`
> * `DELETE /questions/:id/comments`


