## Authors
   
*    URL: `/authors/`
*    **GET: retrieve all profiles on the server (paginated)**
*    Response example:
```json
{
   "type": "authors",      
   "items":[
        {
           "type":"author",
           "id":"http://127.0.0.1:5454/authors/1d698d25ff008f7538453c120f581471",
           "url":"http://127.0.0.1:5454/authors/1d698d25ff008f7538453c120f581471",
           "host":"http://127.0.0.1:5454/",
           "displayName":"Greg Johnson",
           "github": "http://github.com/gjohnson",
           "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
       },
       {
           "type":"author",
           "id":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
           "host":"http://127.0.0.1:5454/",
           "displayName":"Lara Croft",
           "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
           "github": "http://github.com/laracroft",
           "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
       }
    ]
}
```
## Single Author

*    URL: `/authors/{AUTHOR_ID}/`
*    **GET [local, remote]: retrieve AUTHOR_ID’s profile**
*    Response example:
```json
{
   "type":"author",
   "id":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
   "host":"http://127.0.0.1:5454/",
   "displayName":"Lara Croft",
   "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
   "github": "http://github.com/laracroft",
   "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
}
```
*   **POST [local]: update AUTHOR_ID’s profile**
*   Request example:
    
```json
{
   #Any field can be updated
   "host":"http://127.0.0.1:5454/",
   "displayName":"Lara Croft",
   "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
   "github": "http://github.com/laracroft",
   "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
}
```

## Post
   
*    URL: `/authors/{AUTHOR_ID}/posts/`
*    **GET [local, remote] get the recent posts from author AUTHOR_ID (paginated)**
*    Response example:
```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "type": "post",
            "title": "aa",
            "id": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8/posts/5b34dbd3-15fc-4c9b-bced-a652904694fc",
            "source": "",
            "origin": "",
            "description": "a",
            "contentType": "a",
            "content": "a",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8",
                "host": "http://127.0.0.1:8000",
                "displayName": "user2",
                "url": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8",
                "github": "",
                "profileImage": ""
            },
            "categories": "ss",
            "count": 0,
            "comments": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8/posts/5b34dbd3-15fc-4c9b-bced-a652904694fc/comments",
            "commentsSrc": "No comments",
            "published": "2020-05-05T00:00:00Z",
            "visibility": "public",
            "unlisted": false
        }
    ]
}
```

*   **POST [local] create a new post but generate a new id**
*   Request example:
```json
{
    "title": "New Post",
    "description": "This is a new post",
    "contentType": "text/plain",
    "content": "This is new post",
    "author": "{AUTHOR_ID}",
    "categories": "new",
    "published": "2011-03-10",
    "visibility": "PUBLIC",
    "unlisted": false
}
```

## Single Post

* URL: `/authors/{AUTHOR_ID}/posts/{POST_ID}`
* **GET [local, remote] get the post whose id is POST_ID**
* Response example:
```json
{
    "type": "post",
    "title": "New Post",
    "id": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8/posts/62b67078-1f48-43bb-a627-0d89a4cbee04",
    "source": "",
    "origin": "",
    "description": "This is a new post",
    "contentType": "text/plain",
    "content": "This is new post",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8",
        "host": "http://127.0.0.1:8000",
        "displayName": "Elon M",
        "url": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8",
        "github": "http://www.github.com/elon",
        "profileImage": ""
    },
    "categories": "new",
    "count": 0,
    "comments": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8/posts/62b67078-1f48-43bb-a627-0d89a4cbee04/comments",
    "commentsSrc": "No comments",
    "published": "2011-03-10T00:00:00Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```
* POST [local] update the post whose id is POST_ID (must be authenticated)
* DELETE [local] remove the post whose id is POST_ID

## Comments
* URL: `/authors/{AUTHOR_ID}/posts/{POST_ID}/comments`
* **GET [local, remote] get the list of comments of the post whose id is POST_ID (paginated)**
* Response example:
```json
{
    "type": "comments",
    "page": 1,
    "size": 5,
    "previous": null,
    "next": null,
    "post": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8/posts/5b34dbd3-15fc-4c9b-bced-a652904694fc",
    "id": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8/posts/5b34dbd3-15fc-4c9b-bced-a652904694fc/comments",
    "comments": [
        {
            "type": "comment",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8",
                "host": "http://127.0.0.1:8000",
                "displayName": "user2",
                "url": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8",
                "github": "",
                "profileImage": ""
            },
            "comment": "New comment",
            "contentType": "text/plain",
            "published": "2022-03-10T00:00:00Z",
            "id": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8/posts/5b34dbd3-15fc-4c9b-bced-a652904694fc/comments/f43322bd-4af3-4740-8358-5770ebe523c2"
        }
    ]
}
```


* **POST [local] if you post an object of “type”:”comment”, it will add your comment to the post whose id is POST_ID**
* Request example:
```json
{
    "type": "comment",
    "author": "{AUTHOR_ID}",
    "comment": "New comment",
    "contentType": "text/plain",
    "published": "2022-03-10"
}
```


## Single Comment
* URL: : `/authors/{AUTHOR_ID}/posts/{POST_ID}/comments/{COMMENT_ID}`
* **GET [local, remote] get the comment whose id is COMMENT_ID**
* Response example:
```json
{
    "type": "comment",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8",
        "host": "http://127.0.0.1:8000",
        "displayName": "user2",
        "url": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8",
        "github": "",
        "profileImage": ""
    },
    "comment": "New comment",
    "contentType": "text/plain",
    "published": "2022-03-10T00:00:00Z",
    "id": "http://127.0.0.1:8000/authors/1caf7350-e55c-4ab1-a9f7-637498f379b8/posts/5b34dbd3-15fc-4c9b-bced-a652904694fc/comments/f43322bd-4af3-4740-8358-5770ebe523c2"
}
```
## Like
* URL: `/authors/{AUTHOR_ID}/posts/{POST_ID}/likes`
* URL: `/authors/{AUTHOR_ID}/posts/{POST_ID}/comments/{COMMENT_ID}/likes`
* **GET [local, remote] a list of likes from other authors on AUTHOR_ID’s post POST_ID and comment COMMENT_ID**
* Response example:
```
 {
     "@context": "https://www.w3.org/ns/activitystreams",
     "summary": "Lara Croft Likes your post",         
     "type": "Like",
     "author":{
         "type":"author",
         "id":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
         "host":"http://127.0.0.1:5454/",
         "displayName":"Lara Croft",
         "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
         "github":"http://github.com/laracroft",
         "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
     },
     "object":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
}
```

* **POST [local, remote]: send a like object to POST_ID from AUTHOR_ID**
* Request example:
```json
 {
     "@context": "https://www.w3.org/ns/activitystreams",
     "summary": "Lara Croft Likes your post",         
     "type": "Like",
     "author":"{AUTHOR_ID}",
     "object":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
}
```
## Single Like
* URL: `/authors/{AUTHOR_ID}/posts/{POST_ID}/likes/{LIKE_ID}`
* DELETE [local] remove the like object whose id is LIKE_ID

## Inbox