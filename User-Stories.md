- [X] As an author I want to make posts.
  - Test Location: 
    - CMPUT404-project-socialdistribution/api/tests.py test_success_post
    - [[https://youtu.be/4zgsHDWk6vE]] 
- [X] As an author, posts I create can link to images.
  - Test Location:
    - CMPUT404-project-socialdistribution/api/tests.py test_get
    - [[https://www.youtube.com/watch?v=b2vh-Q5nm9A&feature=youtu.be]]
- [X] As a server admin, images can be hosted on my server.
  - Test Location:
    - [[https://www.youtube.com/watch?v=4zgsHDWk6vE&feature=youtu.be]]
- [X] As an author, posts I create be private to me
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py  test_view_access
- [X] As an author, posts I create be private to another author
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py test_view_access 
- [X] As an author, posts I create be private to my friends
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py test_view_access 
- [X] As an author, posts I create be private to friends of friends
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py test_view_access 
- [X] As an author, posts I create be private to only friends on my host
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py test_view_access 
- [X] As an author, posts I create can be public
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py test_get_public_post 
    - [[https://youtu.be/4zgsHDWk6vE]] 
- [X] As an author, posts I make can be in simple plain text
  - Test Location:
    - [[https://youtu.be/4zgsHDWk6vE]] 
- [X] As an author, posts I make can be in markdown (commonMark is good)
  - Test Location:
    - [[https://youtu.be/xfPWn5h3gHU]]
- [X] As an author, I want a consistent identity per server
  - Test Location:
- [x] As a server admin, I want to host multiple authors on my server
  - Test Location:
    - CMPUT404-project-socialdistribution/api/tests.py test_get
- [ ] As a server admin, I want to share or not share posts with users
 on other servers.
   - Test Location:
- [ ] As a server admin, I want to share or not share images with users
 on other servers.
   - Test Location:
- [X] As an author, I want to pull in my github activity to my "stream"
  - Test Location: https://youtu.be/O8oAgiSMcfw
- [X] As an author, I want to post posts to my "stream"
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py  test_put_success
- [X] As an author, I want to delete my own posts.
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py test_delete_success
    - https://www.youtube.com/watch?v=b2vh-Q5nm9A&feature=youtu.be
- [x] As an author, I want to befriend local authors
  - Test Location:https://youtu.be/zn3B0oE8r8E
    -  CMPUT404-project-socialdistribution/api/tests.py test_view_access 
- [X] As an author, I want to befriend remote authors
  - Test Location:
- [X] As an author, I want to feel safe about sharing images and
 posts with my friends -- images should not publicly accessible
 without authentication.
   - Test Location:
- [ ] As an author, I want un-befriend local and remote authors
  - Test Location:
- [X] As an author, I want to be able to use my web-browser to manage
 my profile
   - Test Location: https://youtu.be/Kgd7T17z2gs
- [X] As an author, I want to be able to use my web-browser to manage/author
 my posts
   - Test Location:  
- [X] As a server admin, I want to be able add, modify, and remove
 authors.
   - Test Location: https://youtu.be/_OGdnZxHFjM
- [X] As a server admin, I want to be able allow users to sign up but
 require my OK to finally be on my server
   - Test Location: https://youtu.be/ZtmitYIib94
- [X] As a server admin, I don't want to do heavy setup to get the
 posts of my author's friends.
   - Test Location: https://youtu.be/TC56NaBBC6Y
- [X] As a server admin, I want a restful interface for most operations
  - Test Location:
- [X] As an author, other authors cannot modify my data
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py test_put_not_author
- [X] As an author, I want to comment on posts that I can access
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py test_post_comment_success
- [x] As an author, my server will know about my friends
  - Test Location:https://youtu.be/zn3B0oE8r8E
    - CMPUT404-project-socialdistribution/api/tests.py test_view_access
- [x] As an author, When I befriend someone it follows them, only when
 the other authors befriends me do I count as a real friend.
   - Test Location:https://youtu.be/zn3B0oE8r8E
- [X] As an author, I want to know if I have friend requests.
  - Test Location:
- [X] As an author I should be able to browse the public posts of everyone
  - Test Location:
    -  CMPUT404-project-socialdistribution/api/tests.py test_view_access (backend)
- [X] As an author I should be able to browse the posts of others depending on my status
  - Test Location:
- [ ] As a server admin, I want to be able to add nodes to share with
  - Test Location:
- [ ] As a server admin, I want to be able to remove nodes and stop
 sharing with them.
   - Test Location:
- [ ] As a server admin, I can limit nodes connecting to me via
 authentication.
   - Test Location:
- [X] As a server admin, node to node connections can be authenticated
 with HTTP Basic Auth
   - Test Location:
- [ ] As a server admin, I can disable the node to node interfaces for
 connections that are not authenticated!
   - Test Location: