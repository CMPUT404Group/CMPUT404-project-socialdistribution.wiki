users{
 id, 
 username PK,
 pwd,
}

posts{
 id PK,
 author FK users,
 type,
 privilege,
 pub_time,
 content,
 img_url,
}

admins{
 id,
 username PK,
 pwd,
 node_id FK nodes,
}

nodes{
 id,
 nodename PK,
 userid FK users,
}

comments{
 id PK,
 author FK users,
 text,
 pub_time,
}

friending{
 userid PK FK users,
 friend_id PK FK users,
}

following{
 userid PK FK users,
 following_id PK FK users,
}

commenting{
 post_id PK FK posts,
 comment_id PK FK comments,
}

waiting{
 node_id PK FK nodes,
 waiting_id PK FK users,
}
 