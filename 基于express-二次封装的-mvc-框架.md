### 基于express 二次封装的 mvc 框架

#### 以登录接口为例：localhost:3001/admin/user/check-user-login
##### admin是模块，little-man支持多模块。内置了admin,api,tools三个模块
##### users是controller, admin模块下面有个controller 文件夹，存放controller
##### check-user-login 是action。方法中的get_前缀是http请求方式，支持get,post,put,delete等

#### 视图文件和后台代码分离，存放于little-man/public中
```
.
├── default                            ----- 主题目录，默认为default
│   ├── js                             ----- js文件目录
│   │   ├── sea.js                  
│   │   ├── util                       ----- sea.js 封装的工具
│   │   ├── vendors                    ----- 第三方js模块
│   │   └── webapp                     ----- 前后端分离，前端js
│   ├── layui-admin-static             ----- layui
│   │   ├── css
│   │   ├── font
│   │   ├── images
│   │   ├── lay
│   │   └── layui.js
│   └── webapp                         ----- 前后端分离视图文件位置
│       ├── admin
│       └── tools
├── favicon.ico
└── robots.txt
```

#### 登录接口demo
```javascript
get_checkUserLogin : function(req,res) {
        var account = req.query.account;
        var password = req.query.password;

        if(!account && !password) {
            res.jsonWrap(null,1,'用户名或者密码不能为空');
        }

        userService.checkUserLogin(account,password,req).then(function(ret){
            res.jsonWrap(ret);
        }).catch(function(e){
            console.log(e);
            res.jsonWrap(null,2,e);
        });
    },
```