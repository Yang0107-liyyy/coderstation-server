
## 1.准备
在 coderstation-server 目录下新建 ```.env```文件。

```
DB_NAME=coderstation
DB_HOST=localhost
SESSION_SECRET=coderstation
LOGIN_PERIOD=7
JWT_SECRET=coderstation
NEW_ADMIN_PASSWORD=123123
NEW_ADMIN_NICKNAME=新增管理员
NEW_USER_NICKNAME=新用户
NEW_USER_PASSWORD=123456
DB_USER=mongo_xxxU
DB_PASS=mongo_xxxP
```

## 2.数据恢复
首先需要先下载安装 [Mongodb](https://www.mongodb.com/try/download/community) 和 [mongoimport ](https://www.mongodb.com/try/download/database-tools)

在 PowerShell 运行如下指令，导入数据（数据存放在 data 目录）：
```
mongoimport --uri "mongodb://localhost:27017/coderstation" --collection admins --file "文件位置" --jsonArray

mongoimport --uri "mongodb://localhost:27017/coderstation" --collection books --file "文件位置" --jsonArray

mongoimport --uri "mongodb://localhost:27017/coderstation" --collection comments --file "文件位置" --jsonArray

mongoimport --uri "mongodb://localhost:27017/coderstation" --collection interviews --file "文件位置" --jsonArray

mongoimport --uri "mongodb://localhost:27017/coderstation" --collection issues --file "文件位置" --jsonArray

mongoimport --uri "mongodb://localhost:27017/coderstation" --collection types --file "文件位置" --jsonArray

mongoimport --uri "mongodb://localhost:27017/coderstation" --collection users --file "文件位置" --jsonArray

```

## 3.启动服务器
```bash
git clone https://github.com/Yang0107-liyyy/coderstation-server.git
cd coderstation-server
npm install
npm start
```

如果看到控制台如下的输出：
```
服务器端已启动，监听 7001 端口...
coderstation 数据库已经连接...
```
说明服务器已经启动成功。



