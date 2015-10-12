# 我的安装使用过程

帮朋友找个能参考的erp系统，就找到了这个，但发现没有说明文档，补写这个帮其他人参考下。

我运行使用的是python2.7，python3+没试用。

## requirements

```
Django==1.8.5
django-mysql==0.2.2
MySQL-python==1.2.5
wheel==0.24.0
xlrd==0.9.4
xlwt==1.0.0
```

上述可能多一两个，没有去深究，将上述保存在requirements.txt中，然后步骤如下：

## 使用virtualenv创建虚拟环境

```
$ virtualenv-2.7 venv
```

激活虚拟环境：

```
$ source venv/bin/activate
```

安装requirements：

```
(venv) $ pip install -r requirements.txt
```

## 创建superuser

```
(venv) $ ./manager.py createsuperuser
```

按照提示，输入超级用户的用户名和密码。

## 导入mysql DB "mis"

进入mysql创建数据库mis

```
$ mysql -h localhost -u root -p
```

输入密码进入mysql，后导入mis.sql

```
>mysql \. SQL/mis.sql
```

过段时间后导入完毕，即可开启server了

```
(venv) $ ./manager.py runserver
```

之后登录127.0.0.1:8000，使用之前设置的超级用户名和密码登录即可。