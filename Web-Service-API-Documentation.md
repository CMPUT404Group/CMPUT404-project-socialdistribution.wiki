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
examples:    
GET http://service/author/posts?page=4&size=50  
or  
GET http://service/author/posts?page=4  

basic example request:    
GET http://service/api/posts/    

response:   
`````  
{
        # there is only two posts so they both fit on one page
        "count": 2,
        "posts": [
            {
                # post id
                "id": "b70393be-9858-42a5-a1cb-fae70eddccc4",
                "title": "trytryre",
            # ground-breaking post content
            "content": "tyutr7y5tr",
            "published": "2016-03-12T00:47:42.764Z",
            "author": {
                # id of the author who published the post and their profile details
                "id": "88cfc05e-4ac1-419f-8e96-7896138f6151",
                "github_name": "falon3",
                "picture": "/media/profile_images/index_HBOCo5R.jpeg",
                "host": "http://127.0.0.1:8080/"
            },
            # visibility can be one of: [ PUBLIC, FRIENDS of FRIENDS, FRIENDS, ONLY ME, ONLY SERVER ]  
            "visibility": "PUBLIC",
            # content type  can be Markdown or plaintext
            "contentType": "text/plain",
            # all comments on this post displayed  as a list here
            "comments": [
                {
                    # comment id
                    "id": "651ba633-165e-4468-b8a1-fb5b2b18ab5f",
                    "author": {
                        # id and info of author who commented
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
            # if there is an image in the post(in this example there is) it's url location is here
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
To create a new post use:  
* POST : http://service/api/posts/  
This post will be assigned a new id, the post author will be the current logged-in author, the "published" field is assigned by the date and time the POST is made, "comments", "image_url" and "other_author" fields are empty by default for a new post (unless an image url is given).  
example of a new post POST:  
`````  

{
    "id": "b3c5ec55-c0e6-4ed4-b604-be31fd4bb686",
    "title": "new post",
    "content": "new post content",
    "published": "2016-03-18T18:02:10.083Z",
    "author": {
        "id": "84311dd4-8a39-4bab-a2d0-204fdc625c9c",
        "github_name": "",
        "picture": null,
        "host": "http://127.0.0.1:8080/"
    },
    "visibility": "PUBLIC",
    "contentType": "text/x-markdown",
    "comments": [],
    "image_url": "",
    "other_author": ""
} 
`````  

To Update or Delete a post use:  
* PUT : http://service/api/posts/{post_id}  
Updates the post specified at post_pk

* DELETE : http://service/api/posts/{post_id}  
Deletes the post specified by the post_id

The following urls can be used to access information about comments:    
* http://service/api/posts/{post_id}/comments    
access to the comments in a specific post by its post id)   
  
* http://service/api/posts/{post_id}/comments?page=4  
   
example:   
GET : http://service/api/posts/b70393be-9858-42a5-a1cb-fae70eddccc4/comments/    
response:  
`````
{
    "count": 1,
    "comments": [
        {
            # comment id for the only comment on that post
            "id": "651ba633-165e-4468-b8a1-fb5b2b18ab5f",
            "author": {
                # info of author who made the comment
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
    "next": null,
    "query": "comments",
    "size": 15,
    "previous": null
}

`````  

To add a new comment to a post use:
* POST : http://service/api/posts/{post_id}/comments/    
required fields in the POST body are the author making the comment, the comment and contentType, such as:   
    {
	"author":{
	        # ID of the Author (UUID)
		"id": "4fd7e786-7307-47e0-80d4-2c7a5cd14cb4",
                "github": "geneva",
                "picture": null,
                "host": "http://cmput404-team-4b.herokuapp.com/",
                "displayname": "geneva"
	},
	"comment":"Sick Olde English",
	"contentType":"text/x-markdown",
}
     
example response:  
POST : http://service/api/posts/bc831841-546f-4cc6-8b8e-95467a65f570/comments/  
````` 
{
    "id": "ff6f4df0-a21d-4177-9a88-15bfc24ab022",
    "author": {
        "id": "84311dd4-8a39-4bab-a2d0-204fdc625c9c",
        "github_name": "",
        "picture": null,
        "host": "http://127.0.0.1:8080/"
    },
    "comment": "this is a comment",
    "contentType": "text/plain",
    "published": "2016-03-18T17:59:08.269Z"
}
````` 
To update or delete a comment use:  
* PUT : http://service/api/posts/{post_pk}/comments/{comment_id}  
Updates the comment specified at comment_id  
  
* DELETE : http://service/api/posts/{post_pk}/comments/{comment_id}  
Deletes the comment specified by the comment_id  
   
Find out if an author is friends with any of the authors in the list (by their id's) by posting to http://service/api/friends/ {author_id}  
  
example request:    
GET : http://service/api/author/88cfc05e-4ac1-419f-8e96-7896138f6151/    
`````  
{
	"query":"friends",
	# Array of Author IDs
	"authors":[
		"de305d54-75b4-431b-adb2-eb6b9e546013",
		"ae345d54-75b4-431b-adb2-fb6b9e547891"
	],
 	# boolean true or false
	 "friends": true
}
 `````  
response to example:  
 ````` 
{
    "id": "88cfc05e-4ac1-419f-8e96-7896138f6151",
    "github_name": "falon3",
    "picture": "/media/profile_images/index_HBOCo5R.jpeg",
    "host": "http://127.0.0.1:8080/",
     # author is not friends with either of those other authors so this list is empty
    "friends": [],
    "url": "http://127.0.0.1:8080/author/falon"
}
 ````` 
When one author follows another the other author is notified and it is considered a friend request.  
So to make a friend request, make a POST to /api/friendrequest/ and then the author has to accept the offer by following them back.    
example:    
POST : http://service/api/friendrequest/    
`````   
{    
   # this author with this id requests friendship of the other
    "query":"friendrequest",  
    "author": {    
        "id": "88cfc05e-4ac1-419f-8e96-7896138f6151",    
        "github_name": "falon3",    
        "picture": "/media/profile_images/index_HBOCo5R.jpeg",    
        "host": "http://127.0.0.1:8080/"  
    },  
    # the other of this id that the author wishes to befriend 
    "following": {  
        "id": "dd2ba986-6fe1-4b62-b565-103b06f6393d",  
        "github_name": "",  
        "picture": "/media/profile_images/Curling_at_Eglinton_castle_Ayrshire_Scotland_c2qaLpd.jpg",  
        "host": "http://127.0.0.1:8080/"  
    }  
}  
````` 
* To accept request can ALSO post to this url:  POST http://service/api/friendrequest/  
example of how this author accepts offer in the POST: 
`````      
{
    "query":"friendrequest",
    "author": {
        "id": "dd2ba986-6fe1-4b62-b565-103b06f6393d",
        "github_name": "",
        "picture": "/media/profile_images/Curling_at_Eglinton_castle_Ayrshire_Scotland_c2qaLpd.jpg",
        "host": "http://127.0.0.1:8080/"
    },
    "friend": {
        "id": "88cfc05e-4ac1-419f-8e96-7896138f6151",
        "github_name": "falon3",
        "picture": "/media/profile_images/index_HBOCo5R.jpeg",
        "host": "http://127.0.0.1:8080/"
    }
}
````` 
Now we can see they are friends with this sample GET request to /api/friends/{author_id}/ to see a list of all of that author's friends in a list:  
   
GET : http://service/api/friends/dd2ba986-6fe1-4b62-b565-103b06f6393d/  

response:   
````` 
{
    "query": "friends",
    # only one in the list right now
    "authors": [
        "88cfc05e-4ac1-419f-8e96-7896138f6151"
    ]
}
````` 
* Another way to check is if we do generally: GET : http://service/api/friends/{author_id1}/{author_id2}  
Which returns the 2 author's ids & a boolean specifying if the 2 authors are friends or not.   
 
For this specific example:   
GET : http://service/api/friends/dd2ba986-6fe1-4b62-b565-103b06f6393d/88cfc05e-4ac1-419f-8e96-7896138f6151  
response:  
````` 

{
    "query": "friends",
    "friends": true,
    "authors": [
        "dd2ba986-6fe1-4b62-b565-103b06f6393d",
        "88cfc05e-4ac1-419f-8e96-7896138f6151"
    ]
}

````` 



To get information about another author's profile can use the following url:
* http://api/service/author/{author_id}   
example:   
GET : http://service/api/author/dd2ba986-6fe1-4b62-b565-103b06f6393d/  
response:  
````` 
{
    "id": "dd2ba986-6fe1-4b62-b565-103b06f6393d",
    # optional attributes are github account and picture
    "github_name": "",
    "picture": "/media/profile_images/Curling_at_Eglinton_castle_Ayrshire_Scotland_c2qaLpd.jpg",
    "host": "http://127.0.0.1:8080/",
    # list of users friends
    "friends": [
        {
            "id": "88cfc05e-4ac1-419f-8e96-7896138f6151",
            "github_name": "falon3",
            "picture": "/media/profile_images/index_HBOCo5R.jpeg",
            "host": "http://127.0.0.1:8080/"
        }
    ],
    # this authors account url with their account name 'admin' on the end
    "url": "http://127.0.0.1:8080/author/admin"
}
````` 