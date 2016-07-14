# API v1.4

This is the api demonstration of team builder's model. 

Swagger is used as api docs.

```
localhost:8000/docs
```

![Swagger Docs]( https://github.com/zhushh/TeamBuilder/blob/dev/doc/img/swagger_docs.png)

## Permission

All api is **read only** for any **unauthenticated users**.

Currently, only the **authenticated owner** of model instance can edit it. Otherwise, it's **read only**.

And only those whose role is `special` can create `project` as we've discussed in meeting 01.

## Login

Because we decide to use login api, so we have to manage token manually.

POST following api with json field username and password as body to retrieve a token which should be added to all requests as header like 'Authorization: Token your_token_value'.
```
localhost:8000/api/token-auth/ 
```

For example:

Request A:
```
http POST 127.0.0.1:8000/api-token-auth/ username='test009' password='zxczxczxc'
```

Response A:
```json
{
    "token": "c74f49b4bb409fbd7dbd97dee5caeb4794c86d13"
}
```

Request B:
```
http PUT 127.0.0.1:8000/api/users/21/ 'Authorization: Token c74f49b4bb409fbd7dbd97dee5caeb4794c86d13' username='test009' password='zxczxczxc' email='test0090@gmail.com'
```

Response B:
```json
{
    "email": "test0090@gmail.com", 
    "url": "http://127.0.0.1:8000/api/users/21/", 
    "user_profile": "http://127.0.0.1:8000/api/userprofiles/18/", 
    "username": "test009"
}
```


## Current user

To get the current user, GET

```
localhost:8000/api/users/current/
```

The response expected is

```json
{
    "email": "test009@gmail.com", 
    "url": "http://127.0.0.1:8000/api/users/21/", 
    "user_profile": "http://127.0.0.1:8000/api/userprofiles/18/", 
    "username": "test009"
}
```

## List

The following api return the list of corresponding model instances where `post` method can create a new instance.

I plan to add some extra parameters to `get` method to filter unwanted instances in the next api version.

- http://localhost:8000/api/users/
- http://localhost:8000/api/userprofiles/
- http://localhost:8000/api/projects/
- http://localhost:8000/api/teams/
- http://localhost:8000/api/messages/

Take User list as example.

- `count`: The number of model instances returned.
- `next`: The url of next page.
- `previous`': The url of previous page.
- `results`: A list of model instances.


```json
{
    "count": 12,
    "next": "http://localhost:8000/api/users/?page=2",
    "previous": null,
    "results": [
        {
            "url": "http://localhost:8000/api/users/4/",
            "username": "test002@gmail.com",
            "email": "test002@gmail.com",
            "user_profile": null
        },
        {
            "url": "http://localhost:8000/api/users/5/",
            "username": "test003",
            "email": "test003@gmail.com",
            "user_profile": null
        },
        {
            "url": "http://localhost:8000/api/users/6/",
            "username": "test004",
            "email": "test004@gmail.com",
            "user_profile": "http://localhost:8000/api/userprofiles/2/"
        },
        {
            "url": "http://localhost:8000/api/users/9/",
            "username": "test008",
            "email": "test008@gmail.com",
            "user_profile": "http://localhost:8000/api/userprofiles/5/"
        },
        {
            "url": "http://localhost:8000/api/users/10/",
            "username": "test009",
            "email": "test009@gmail.com",
            "user_profile": "http://localhost:8000/api/userprofiles/6/"
        }
    ]
}
```

The api of a specific model instance looks like below.

```
http://localhost:8000/api/models/pk
```

## User
 
*user_profile* is read only.

```json
{
    "url": "http://localhost:8000/api/users/10/",
    "username": "test009",
    "email": "test009@gmail.com",
    "user_profile": "http://localhost:8000/api/userprofiles/6/"
}
```

## UserProfile

*project_published*, *team_captain*, *team_member*, *team_candidate*, *comment_receive*, *comment_made* are read_only.

```json
{
    "url": "http://localhost:8000/api/userprofiles/11/",
    "owner": "http://localhost:8000/api/users/14/",
    "realname": "张三",
    "phone": "18800000000",
    "school": "Sun Yat-sen University",
    "department": "School of Data and Computer Science",
    "major": "Software Engineering",
    "grade": "2013",
    "description": "This is a description",
    "role": "common",
    "tags": [
        "tag1",
        "tag2",
        "tag3"
    ],
    "project_published": [],
    "team_captain": [],
    "team_member": [],
    "team_candidate": [],
    "msg_received": [],
    "msg_sent": [
        "http://localhost:8000/api/messages/2/",
        "http://localhost:8000/api/messages/3/"
    ]
}
```

## Project
To filter on title, add _?search=text_ after api. Filtering is case insensitive.

For example

```
https://sysu-team-builder.herokuapp.com/api/projects/?search=demo
```

*team_enrolled* is read only.

```json
{
    "url": "http://localhost:8000/api/projects/4/",
    "title": "SYSU",
    "owner": "http://localhost:8000/api/userprofiles/7/",
    "description": "Foo",
    "school": [
        "['a']"
    ],
    "department": [
        "['b']"
    ],
    "major": [
        "['c']"
    ],
    "min_num": 2,
    "max_num": 6,
    "team_enrolled": [
        "http://localhost:8000/api/teams/3/"
    ]
}
```


## Team

```json
{
    "url": "http://localhost:8000/api/teams/3/",
    "owner": "http://localhost:8000/api/userprofiles/7/",
    "project": "http://localhost:8000/api/projects/4/",
    "name": "K",
    "tags": [
        "['a']"
    ],
    "description": "Foo",
    "is_confirmed": false,
    "is_special": false,
    "member_list": [
        "http://localhost:8000/api/userprofiles/7/"
    ],
    "candidate_list": []
}
```

## Message

```json
{
    "url": "http://localhost:8000/api/messages/2/",
    "msg_type": "APPLY",
    "content": "test",
    "post_time": "2000-11-11T01:01:00Z",
    "owner": "http://localhost:8000/api/userprofiles/7/",
    "sender": "http://localhost:8000/api/userprofiles/11/"
}
```
