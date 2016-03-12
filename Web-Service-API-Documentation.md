* For API Documentation of what is currently in the database please see [this link](http://cmput404-geneva.herokuapp.com/api/)  

**in general:**  
 
The following are ways URIs that can be used for post retrieval  
* http://service/api/posts (all posts marked as public on the server)  
or  
* http://service/api/posts/{POST_ID} (access to a single post with id = {POST_ID} )  
or  
* http://service/api/posts/{post_id}/comments  (access to the comments in a post)  
  
All of the previous URIs will get a list of posts like this:  
* If a page is provided, return the results for that page, if no page is provided return page 0  
* If a size is provided, return pages in this size up to the maximum set on the server. If no size is provided return the default page size  
* Use same pagination style for all endpoints in this file    
example:  



The following url can be used to access (OPTIONS) information about friends
* http://service/friends/<authorid>  
example:     &nbsp; &nbsp; (ask if anyone in the list is a friend)   
GET /api/friends/88cfc05e-4ac1-419f-8e96-7896138f6151/ &nbsp; (ask if anyone in the list is a friend)   
response:   
{  
    &nbsp;&nbsp;&nbsp;&nbsp;"query": "friends",  
      &nbsp;&nbsp;&nbsp;&nbsp; #response of friend author ids  
     &nbsp;&nbsp;&nbsp;&nbsp;"authors": [ ]  
}  




