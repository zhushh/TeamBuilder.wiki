# 1.获取页面:

页面资源在"templates"文件夹

## 主页
* URL: /
* Method: get
* 需要的数据接口
    * [获取项目列表](#getprojects)
* 页面：/layout/base.html

## 注册
* URL: /register
* Method: get
* 需要的数据接口
     * [注册](#regist)
* 页面： /accounts/register.html

## 登录
* URL: /login
* Method: get
* 需要的数据接口
     * [登录](#login)
* 页面：/accounts/login.html

## 个人中心
* URL: /user/:id
* Method: get
* 需要的数据接口
    * [获取用户](#getuser)
    * [获取用户详细信息](#getprofile)
    * [获取用户评价](#getusercomment)
* 页面: /accounts/profile.html

## 队伍信息
* URL: /team/:id
* Method: get
* 需要的数据接口
    * [获取队伍信息](#getteam)
    * [加入队伍](#jointeamapply)
    * [队伍项目报名(队长权限)](#teamregist)
    * [接受入队申请(队长权限)](#jointeamaccept)
    * [评论队员（队员权限)](#createcomment)
* 页面: /team/team_detail.html

## 项目信息
* URL： /project/:id
* Method: get
* 需要的数据接口
    * [获取项目信息](#getoneproject)
* 页面: /project/project_detail.html


## 项目队伍创建
* URL: /project/createTeam/:id
* Method: get
* 需要的数据接口
    * [创建队伍](#createteam)
* 页面: /team/create_team.html

## 项目创建(第三方权限)
* URL: /project/create
* Method: get
* 需要的数据接口
    * [创建项目](#createproject)
* 页面: /team/create_project.html

## 项目管理(第三方权限)
* URL /project/manage/:id
* Method: get
* 需要的数据接口
    * [获取项目信息](#getoneproject)
    * [接受报名申请](#acceptteam)
* 页面: /project/manage_project.html

# 2.数据操作

数据操作的API遵循RESTful规范，具体介绍见(http://www.ruanyifeng.com/blog/2014/05/restful_api.html)

详细的请求数据格式在运行项目后进入'/docs'查看

## regist
* 用户注册接口
* URL: /register
* Method: post
* **需要User模型的注册接口**

## login
* 用户登录接口
* URL: /login
* Method: get
* **需要User模型的登录接口**

## getUser
* 获取某用户基本信息(根据session中的id字段)
* URL: /api/users/:id
* Method: get
* **需要User模型的getById接口**

## getProfile
* 获取某用户详细信息(根据User中的profile字段的URL)
* URL: /api/profiles/:id
* Method: get
* **需要Profile模型的getById接口**

## createComment
* 对用户进行评价
* URL: /api/comments
* Method: post
* postdata:
```
{
  content: String
}
```

## getUserComment
* 获取对用户的评价(根据Profile中的字段的URL)
* URL: /api/comments/:id
* Method: get
* **需要Comment模型的getById接口**

## getTeam
* 获取某队伍信息(通过id)
* URL: /api/teams/:id
* Method: get
* **需要Team模型的getById接口**

## joinTeamApply
* 申请加入某队伍（通过id)
* URL: /api/teams/:id/joinApply
* Method: post
* **需要Team模型的添加入队申请的接口**
* postdata:
```
{
content: String
}
```

## joinTeamAccept
* 接受某用户的加入队伍申请(通过id,队长限定)
* URL: /api/teams/:id/joinAccept
* Method: post
* **需要Team模型的添加成员接口**
* postdata:
```
{
userId: id,
content: String
}
```

## createTeam
* 为项目创建新队伍(前端在表单数据自行绑定对应项目)
* URL: /api/teams/
* Method: post
* **需要Team模型的create接口（创建的队伍在项目未报名状态)**

## teamRegist
* 队伍提交项目报名申请
* URL: /api/teams/:id/applyProject?
* Method: post
* **需要Team模型查找对应的project，并在Project模型中添加该队伍的报名申请**
* postdata:
```
{
projectId: id,
content: String
}
```

## acceptTeam
* 接受队伍的报名申请（项目第三方权限）
* URL: /api/projects/:id/acceptApplication?teamId=XXX
* Method: get
* **需要Project模型根据teamId在申请列表查找出对应的申请，然后在对应的Team模型状态变更为已报名**

## getOneProject
* 获取某项目信息(通过id)
* URL: /api/projects/:id
* Method: get
* **需要Project模型的getById接口实现**

## getProjects
* 获取所有项目信息列表
* URL: /api/projects
* Method: get
* **需要Project模型的getAll接口实现**

## createProject
* 创建新项目（第三方权限）
* URL: /api/projects/
* Method: post
* **需要Project模型的create接口实现**

