Schema 

User 

* id: not null
* username: not null, indexed, unique
* email: not null, indexed, unique 
* password_digest: not null 
* session_token: not null


Videos
* title: string, not null
* description: string, not null
* url: string, not null
* user_id: integer, not null

Likes

* user_id: integer, not null
* video_id: integer, not null
* comment_id: integer, not null

Comments 

body:  
* user_id:
* video_id:
* author_id: integer
