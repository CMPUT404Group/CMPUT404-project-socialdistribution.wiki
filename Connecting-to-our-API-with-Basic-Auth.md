Basic Authentication
-------------

Our team will give each group a **HostID** and **HostPassword**.

To connect to our API which is hosted at : http://127.0.0.1:8000/api [ update this with a working Heroku URL],

In your HTTP Request, include the following header:
`````Authorization: Basic [base64 encoding]`````
where **[base64 encoding**] is replaced with the base64 encoding of your local author's uuid concatenated with **@** and your assigned **HostID** and **HostPassword** separated with a colon **:**

>  Authorization: Basic [base64 encoding of **authorUUID@HostID:HostPassword**]

For example:
Suppose you have author A on your node and we have author B on our node and you want to send a friend request from Author A on your node to Author B on our node.
Suppsose that :
> 
 - **Author A's UUID** is : **d0c555b1-2ffc-4472-8a79-2207b13fc36f**
 - Your assigned **HostID** provided by our team is : **host1**
 - Your assigned **HostPassword** provided by our team is : **host1**

Then you would form the string : 
>  **d0c555b1-2ffc-4472-8a79-2207b13fc36f@host1:host1**

Then base64 encode it attach the following header to your HTTP Request: 

> Authorization: Basic ZDBjNTU1YjEtMmZmYy00NDcyLThhNzktMjIwN2IxM2ZjMzZmQGhvc3QxOmhvc3Qx
