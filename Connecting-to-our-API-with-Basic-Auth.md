Basic Authentication
-------------

Our team will give each group a **HostID** and **HostPassword**.

To connect to our API which is hosted at :http://cmput404-team-4b.herokuapp.com/

In your HTTP Request, include the following header:
`````Authorization: Basic [base64 encoding]`````
where **[base64 encoding**] is replaced with the base64 encoding of your assigned **HostID** and **HostPassword** separated with a colon **:**

>  Authorization: Basic [base64 encoding of **HostID:HostPassword**]

For example:
Suppose you have author A on your node and we have author B on our node and you want to send a friend request from Author A on your node to Author B on our node.
Suppsose that :
> 
 - Your assigned **HostID** provided by our team is : **host1**
 - Your assigned **HostPassword** provided by our team is : **host1**  
(For body format of POST/PUT requests and what is required please see our [API documentation](https://github.com/CMPUT404Group/CMPUT404-project-socialdistribution/wiki/Web-Service-API-Documentation)  

Then you would form the string : 
>  **host1:host1**

Then base64 encode it attach the following header to your HTTP Request: 

> Authorization: Basic aG9zdDE6aG9zdDE=
