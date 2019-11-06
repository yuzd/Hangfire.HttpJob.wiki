## 使用Hangfire.HttpJob 版本需大于 3.0.2

### 1. 添加依赖 TimeZoneConverter 到您的项目中

![image](https://images4.c-ctrip.com/target/zb0r1a0000018icaj4D1E.png)


### 2.在 Startup.cs 中配置Hangfire.HttpJob时指定时区参数
![image](https://images4.c-ctrip.com/target/zb0s1a0000018qsvqF47D.png)

参考代码：https://github.com/yuzd/Hangfire.HttpJob/blob/master/Test/TestSqlserver/Startup.cs#L67
