mongodb下启动mongodb成功后，但是每次关闭cmd都需要需要重新启动使用起来很不方便。因此我们需要建立一个永久性服务，这就需要我们把Mongo加入到Windows本地服务中去。

好了废话不多说下面直接给出解决方案：

1、以管理员身份启动cmd（涉及到权限问题，如果不是管理员身份启动可能在win10下无法成功创建到服务中）

2、在命令行中输入（创建服务）：

mongod --dbpath "D:\MongoDbData" --logpath "D:\MongoDbData\log\MongoDB.log" --install --serviceName "MongoDB"

本命令中涉及的路径需要提前准备好

3、启动MongoDB，在命令行中输入net start MongoDB

删除服务：

mongod --dbpath "D:\MongoDbData" --logpath "D:\MongoDbData\log\MongoDB.log" --install --remove "MongoDB"

停止服务：net stop MongoDB