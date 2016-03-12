* For API Documentation of what is currently in the database please see [this link](http://cmput404-geneva.herokuapp.com/api/)    

**in general:**  
 
The following are ways URIs that can be used for post retrieval  
* http://service/api/posts (all posts marked as public on the server with details and comments)  
or  
* http://service/api/author/{AUTHOR_ID}/posts (all posts made by {AUTHOR_ID} visible to the currently authenticated user)  
or  
* http://service/api/author/posts (posts that are visible to the currently authenticated user)  
or  
* http://service/api/posts/{POST_ID} (access to a single post with id = {POST_ID} )  
or  
* http://service/api/posts/{post_id}/comments  (access to the comments in a post)  
  
All of the previous URIs will get a list of posts like this:  
* If a page is provided, return the results for that page, if no page is provided return page 0  
* If a size is provided, return pages in this size up to the maximum set on the server. If no size is provided return the default page size  
* Use same pagination style for all endpoints in this file    
example:  
GET /api/posts/  

`````  
{
        "count": 2,
        "posts": [
            {
                "id": "b70393be-9858-42a5-a1cb-fae70eddccc4",
                "title": "trytryre",
            "content": "tyutr7y5tr",
            "published": "2016-03-12T00:47:42.764Z",
            "author": {
                "id": "88cfc05e-4ac1-419f-8e96-7896138f6151",
                "github_name": "falon3",
                "picture": "/media/profile_images/index_HBOCo5R.jpeg",
                "host": "http://127.0.0.1:8080/"
            },
            "visibility": "PUBLIC",
            "contentType": "text/plain",
            "comments": [
                {
                    "id": "651ba633-165e-4468-b8a1-fb5b2b18ab5f",
                    "author": {
                        "id": "88cfc05e-4ac1-419f-8e96-7896138f6151",
                        "github_name": "falon3",
                        "picture": "/media/profile_images/index_HBOCo5R.jpeg",
                        "host": "http://127.0.0.1:8080/"
                    },
                    "comment": "comment",
                    "contentType": "text/plain",
                    "published": "2016-03-12T00:49:36.724Z"
                }
            ],
            "image_url": "/media/images/index_pC90Rez.jpeg"
        },
        {
            "id": "21c198fc-e98a-4aaa-bcdf-0173ddfa94a7",
            "title": "ertertet",
            "content": "ardarare",
            "published": "2016-03-12T00:10:56.367Z",
            "author": {
                "id": "88cfc05e-4ac1-419f-8e96-7896138f6151",
                "github_name": "falon3",
                "picture": "/media/profile_images/index_HBOCo5R.jpeg",
                "host": "http://127.0.0.1:8080/"
            },
            "visibility": "PUBLIC",
            "contentType": "text/plain",
            "comments": [],
            "image_url": ""
        }
    ],
    "next": null,
    "query": "posts",
    "size": 15,
    "previous": null
}  
`````  

The following url can be used to access (OPTIONS) information about friends
* http://service/friends/<authorid>  
example:     &nbsp; &nbsp; (ask if anyone in the list is a friend)   
GET /api/friends/88cfc05e-4ac1-419f-8e96-7896138f6151/ &nbsp; (ask if anyone in the list is a friend)   
response:  
`````     
{
    "query": "friends",  
      #response of friend author ids  
     "authors": [ ]  
}  

