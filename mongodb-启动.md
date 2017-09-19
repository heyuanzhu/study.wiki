./mongod --dbpath /Users/heyuanzhu/Documents/likes/blog/db

打开命令行并进入Mongodb目录

新建Mongodb数据库文件夹，用于存放数据文件（ps：数据库文件夹可以是任意目录，Mongodb默认的是“/data/db”），如果需要记录日志，同时也需要新建日志文件夹（ps：Mongodb不会自动新建文件夹及文件）

给数据库文件夹赋予读写权限： sudo chown -R data


启动Mongodb ：sudo ./mongod —dbpath [data路径]


关闭Mongodb ：ctrl+c 或者 db.shutdownServer({force : true}); 第二种方法需要将数据库切换至admin数据库



http://www.cnblogs.com/wx1993/p/5187530.html