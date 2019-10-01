Schema 

User 

* id: not null
* username: not null, indexed, unique
* email: not null, indexed, unique 
* password_digest: not null 
* session_token: not null


Videos

* url: not null
* user_id:

Likes

* user_id:
* video_id:
* comment_id:

Comments 

body:  
* user_id:
* video_id:
