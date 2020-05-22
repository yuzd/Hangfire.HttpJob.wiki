## 使用Hangfire.HttpJob 版本需>= 3.0.2

### 1. 添加依赖 TimeZoneConverter 到您的项目中

![image](https://images4.c-ctrip.com/target/zb0r1a0000018icaj4D1E.png)


### 2.在 Startup.cs 中配置Hangfire.HttpJob时指定时区参数
![image](https://images4.c-ctrip.com/target/zb0s1a0000018qsvqF47D.png)

参考代码：https://github.com/yuzd/Hangfire.HttpJob/blob/master/Test/TestSqlserver/Startup.cs#L67

### 除了上面的方式以外也可以自己在创建job的时候自己定义时区参数，这个是每个job都是可以设定自己的时区！


![image](https://images4.c-ctrip.com/target/zb0c1g000001hf5km80D5.png)