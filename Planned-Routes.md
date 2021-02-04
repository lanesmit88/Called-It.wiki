## Login(/login)
  * The login form to get a user sign-in
  * Also a POST request to this route to log in the user
## Sign-up(/signup)
  * A sign up form to create a new user
  * Also a POST request to this route to sign up the user
## Home Route(/)
  * The Home route for a user
  * This will be the feed for the posts that are made by who the logged-in user is following
## Profile Page(/profile/userId)
  * The profile page for each specific user
  * This page will display user information and all of the open and closed posts made by the user
## Create New Post(/userId/post, "POST")
  * A POST request to make a prediction posted by the current user
## Follow A User(/userId/currentUserId, "POST")
  * A post route to make a follow connection between a user and another
## Agree/Disagree(/userId/postId/(agree/disagree), "POST")
  * A post route to either agree with another users prediction or disagree
## Comment(/userId/postId/comment), "POST")
  * A Post route for a user to leave a comment on another users post
## Message(/userId/currentUserId/dm, "POST")
  * A Post route for a user to send a message to another user