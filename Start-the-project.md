# 启动项目
## 需要安装python3、pip3和postgresql数据库
1.将项目dev分支clone到本地:
```
git clone https://github.com/zhushh/TeamBuilder.git -b dev
```
2.进入项目文件夹中的mysite文件夹，输入：
```
pip3 install -r requirements.txt
```
安装需要的包

3.根据/mysite/mysite/settings.py中的DATABASE变量的设置创建postgresql的数据库，设置相应的账号、密码、端口，具体谷歌看看吧。。。。。

4.在mysite文件夹位置输入以下命令，会在对应的数据库中建表:
```
python manage.py makemigrations teamBuilder
python manage.py sqlmigrate teamBuilder 0001
python manage.py migrate
```
5.输入以下命令，创建超级用户，设定用户名密码:
```
python manage.py createsuperuser
```
6.启动项目:
```
python manage.py runserver port
```
其中port为端口号，不加默认为8000

7.浏览器输入http://localhost:port/teambuilder/进入首页

8.执行下面命令添加boostrap3前端框架：
```
pip install django-bootstrap3
```
如果mysite/mysite/settings.py里的INSTALLED_APPS没有看到'bootstrap3',那么在最后后面添加一下就可以，添加后如下：
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django.contrib.postgres',
    'rest_framework',
    'rest_framework_swagger',
    'teamBuilder.apps.TeambuilderConfig',

    'bootstrap3',
]
```
具体教程：[bootstrap3 for Django](http://django-bootstrap3.readthedocs.io/en/latest/installation.html)