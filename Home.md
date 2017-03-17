# little-man

## little-man 名字由来
### 女儿名字叫小满，她妈妈有一次很高兴的给女儿起了一个英文名。所以这个框架就用了这个名字。

### 开始使用
#### a. 先安装node.js 环境，这里不做说明，请自行百度
#### b. 下载little-man代码
```
cd little-man
npm update
npm i supervisor -g 
```
#### c. 创建数据库，导入admin_user表。admin_user表在little-man/backup目录中
#### d. 配置数据库，little-man/config/db.json
```javascript
{
  "default":{
    "username": "",
    "password": "",
    "database": "",
    "host": "",
    "dialect": "mysql",
    "port": "3306",
    "charset": "utf8mb4",
    "timezone": "+08:00",
    "directory": "./models",
    "additional": {
      "timestamps": false,
      "freezeTableName": true
    }
  }
}
```

#### supervisor node app 启动。在浏览器中输入 localhost:3001 进入内置管理后台登录页。账号：admin,密码：admin


### 1，基于express 二次封装的 mvc 框架
### 2，实现基于环境的配置文件读取（依赖 little-man-config 【是的，没错，这是作者自己的包】）
### 3，支持多数据库同时配置，支持mysql,mariadb,sqlite,postgres,mssql(依赖 sequelize.js)
### 4，内置可配置的后台模板（基于layui 改造）
### 5，内置数据库模型生成工具（依赖 sequelize-auto ）
### 6，定时任务集成（依赖 node-schedule)
### 7，日志功能集成（依赖 log4js)
### 8，session 本地存储，支持PM2 进行负载均衡
### 9，支持过滤器
### 10，支持图片验证码
### 11，支持websocket
### 12，支持ucloud 文件上传
### 13，支持async,await（依赖asyncawait包）