Our components are organized as follows: 

* Root:
* * App:
* * * NavBar
* * * (main component)
* * * Footer

The following routes, defined in App, will render components between Navbar and Footer:

* /
* * Home
* /login
* * SessionForm
* /signup
* * SessionForm
* Feed
* * VideoIndex
* * * VideoIndexItem
* /users/userId
* * Profile Component
* * VideoIndex
* * * VideoIndexItem
* /videos/new
* * VideoForm
* /videos/videoId
* * VideoShow
* /videos/videoId/edit
* * VideoForm
* /comments/new
* * CommentForm
* /comments/commentId/edit
* * CommentForm