# API v1.2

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
    
## List

The following api return the list of corresponding model instances where `post` method can create a new instance.

I plan to add some extra parameters to `get` method to filter unwanted instances in the next api version.

- http://localhost:8000/api/users/
- http://localhost:8000/api/profiles/
- http://localhost:8000/api/projects/
- http://localhost:8000/api/teams/
- http://localhost:8000/api/comments/

Take User list as example.

- `count`: The number of model instances returned.
- `next`: The url of next page.
- `previous`': The url of previous page.
- `results`: A list of model instances.


```json
{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "url": "http://localhost:8000/api/users/3/",
            "username": "peter",
            "email": "sptzxbbb@gmail.com",
            "is_staff": true,
            "profile": "http://localhost:8000/api/profiles/1/",
            "project_published": [
                "http://localhost:8000/api/projects/1/"
            ],
            "team_candidate": [],
            "team_member": [],
            "comment_made": null
        },
        {
            "url": "http://localhost:8000/api/users/1/",
            "username": "test001",
            "email": "test001@gmail.com",
            "is_staff": false,
            "profile": "http://localhost:8000/api/profiles/2/",
            "project_published": [],
            "team_candidate": [],
            "team_member": [
                "http://localhost:8000/api/teams/8/"
            ],
            "comment_made": null
        },    
    ]
}
```

The api of a specific model instance looks like below.

```
http://localhost:8000/api/models/pk
```

## User
 
```json
{
    "url": "http://localhost:8000/api/users/1/",
    "username": "test001",
    "email": "test001@gmail.com",
    "is_staff": false,
    "profile": "http://localhost:8000/api/profiles/2/",
    "project_published": [],
    "team_candidate": [],
    "team_member": [
        "http://localhost:8000/api/teams/8/"
    ],
    "comment_made": "http://localhost:8000/api/comments/1/"
}
```

## Profile

```json
{
    "url": "http://localhost:8000/api/profiles/1/",
    "owner": "http://localhost:8000/api/users/3/",
    "realname": "张三",
    "phone": "18800000000",
    "school": "Sun Yat-Sen University",
    "department": "School of Data and Computer Science",
    "major": "Software Engineering",
    "grade": "2013",
    "description": "This is a descriptionf",
    "role": "common",
    "tags": [
        "tag1",
        "tag2",
        "tag3"
    ],
    "comment_received": [
        "http://localhost:8000/api/comments/1/"
    ]
}
```

## Project
To filter on title, add _?search=text_ after api. Filtering is case insensitive.

For example

```
https://sysu-team-builder.herokuapp.com/api/projects/?search=demo
```


```json
{
    "url": "http://localhost:8000/api/projects/1/",
    "title": "Demo Project 1",
    "owner": "peter",
    "description": "Enter your description here",
    "school": [
        "Sun Yat-sen University",
        "South China University of Technology"
    ],
    "department": [
        "School of Data and Computer Science",
        "School of Engineering"
    ],
    "major": [
        "Software Engineering",
        "Computer Science and Technology"
    ],
    "min_num": 3,
    "max_num": 10,
    "team_enrolled": [
        "http://localhost:8000/api/teams/8/"
    ]
}
```


## Team

```json
{
    "url": "http://localhost:8000/api/teams/8/",
    "name": "Demo Team1",
    "tags": [
        "tag1",
        "tag2",
        "tag3"
    ],
    "description": "Enter your description here",
    "is_confirmed": false,
    "is_special": false,
    "owner": "http://localhost:8000/api/users/1/",
    "project": "http://localhost:8000/api/projects/1/",
    "member_list": [
        "http://localhost:8000/api/users/1/"
    ],
    "candidate_list": [
        "http://localhost:8000/api/users/2/",
        "http://localhost:8000/api/users/5/"
    ]
}
```

## Comment

```json
{
    "url": "http://localhost:8000/api/comments/1/",
    "content": "Enter your comment here",
    "time": "2016-07-05T15:19:18Z",
    "owner": "http://localhost:8000/api/profiles/1/",
    "commentator": "http://localhost:8000/api/users/1/"
}
```
