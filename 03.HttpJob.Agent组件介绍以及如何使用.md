搭建一个job调度系统和job的业务代码部署分离，job的业务代码开发不需要过多了解hangfire本身，这就是HttpJob.Agent组件的初衷

### HttpJob.Agent是什么？
是一个基于netcore web的一个中间件，

**NUGET地址：Install-Package Hangfire.HttpJob.Agent**

帮助创建的HttpJob有以下特色
1. job的调度和业务完全分离 
2. 可以在hangfire的后台进行添加变成一个HttpJob(支持一次性job和周期性job)
3. 支持在hangfire后台手动发送该job 执行命令(动态参数指定) 和 停止命令
4. 支持多种类型的job，比如 长时间运行，Hang住的job(例如消息队列的监听等)
5. 可以在Hangfire Dashbord查询job运行状态,比如长时间的运行的job 运行了多长时间等！
6. JobAgent里面很方便的把日志(也支持progressbar进度条的方式)打到hangfire的dashbord console里面查看(文末有详细介绍)

### JobAgent和Hangfire.HttpJob部署说明
我目前采用的是如下方式
![image](https://images4.c-ctrip.com/target/zb0v15000000y2e6c2478.png)

Hangfire.HttpJob 单独部署成windows服务或者docker容器 (部署一台)

小项目的话：
用JobAgent开发的 单独部署成Windows服务或者docker容器

业务线多的话 也可以把JobAgent分开成不同的工程！


### 如何使用
JobAgent 是作为一个中间件来使用的
DEMO 可以查看
https://github.com/yuzd/Hangfire.HttpJob/tree/master/Test/TestHangfireAgent


### 1.创建一个netcore的web空的工程
![image](https://images4.c-ctrip.com/target/zb0914000000x2i22CEA5.png)

![image](https://images4.c-ctrip.com/target/zb0o14000000wyxtu5561.png)

安装nuget包
![image](https://images4.c-ctrip.com/target/zb0e14000000x2uk06806.png)

这里我也用NLOG组件来记录日志：
所以也安装下Nlog的包：
NLog.Extensions.Logging

新增一个Nlog.config文件，可以参考
https://github.com/yuzd/Hangfire.HttpJob/blob/master/Test/TestHangfireAgent/NLog.Config

配置startup

![image](https://images4.c-ctrip.com/target/zb0w14000000x64v2EF74.png)

说明 
默认是会自动寻找当前Assembly下的Job类。
如果想要自己注册非当前Assembly下的Job类需要自己注册。参考如下图：
1. 支持注册一个Type
2. 支持注册一个Assmbly
3. AddJobAgent 代表注册单例 AddTransientJobAgent代表注册多例 

![image](https://images4.c-ctrip.com/target/zb0s15000000xz8tf744B.png)

在appsettings.json里面配置JobAgent的启动参数

![image](https://images4.c-ctrip.com/target/zb0k14000000x4a6iF9D4.png)

参数说明

字段名称 | 备注
---|---
Enabled | 代表是否启用JobAgent
SitemapUrl | 代表JobAgent的请求地址 默认"**/jobagent**"
EnabledBasicAuth | 代表是否开启basicAuth认证 如果true 需要设置下面2个参数
BasicUserName | basicAuth认证的用户名
BasicUserPwd | basicAuth认证的密码

## AgentJob 分下面两种

1. 单例的Job
  ===> 指的是在Agent运行期间只会存在一个实例 如果该实例没有执行完毕 是不允许再次执行的
2. 多例的Job
  ===> 每次执行都会新生成一个实例

**PS：Job类都是注册在Netcore 的 DI容器里面的，所以可以在job类的构造方法 注入你想要的类，比如Logger组件**

## 开始写job了


### 1. 写一个最简单的job
新建一个cs 叫 TestJob.cs

让它继承 JobAgent 并且重写 下面3个方法

- OnStart
- OnStop
- OnException

**特别说明： OnStart方法在被执行的时候是在一个独立的线程执行的，所以能够执行长时间的任务**

**默认注册的单例JOB，下面会有多例的举例**

![image](https://images4.c-ctrip.com/target/zb0714000000xgsem734C.png)

### 2. 注册到Hangfire里面去
![image](https://images4.c-ctrip.com/target/zb0l1a0000018b0p98EC4.png)
```
# 特别要注意的以下几个参数
1. Url 要填 Agent的注册地址 “/jobagent”
2. BasicUserName 和 BasicPassword 要填 Agent的配置的basicAuth
3. AgentClass 要填你添加的job类的完整名称
4. DelayFromMinutes这里我们填<=0 代表立即执行 如果填>1 代表延迟分钟数

# 那么对应如下填写：

{
  "JobName": "TestJob",                     //Job名称
  "Method": "POST",                         //http请求的方法 
  "ContentType": "application/json",        //http参数类型
  "Url": "http://localhost:5002/jobagent",  //Agent的注册地址 
  "DelayFromMinutes": 1,                   //1代表延迟1分钟
  "Data": "",
  "Timeout": 5000,                          //http调用超时设置
  "BasicUserName": "test",                  //Agent设置的basicAuth
  "BasicPassword": "123456",                //Agent设置的basicAuth
  "QueueName": "recurring",                 //设置你先要在哪个queue执行
  "EnableRetry": false,
  "SendSucMail": false,
  "SendFaiMail": true,                      //http失败时发邮件通知
  "Mail": "1877682825@qq.com",              //http调用失败通知我
  "AgentClass": "TestHangfireAgent.Jobs.TestJob,TestHangfireAgent"
}

```
### 这里我演示添加一个只能我手动触发的job

![image](https://images4.c-ctrip.com/target/zb071a0000018rj5lCC20.png)

添加成功后可以在job列表查到
1. 由于我刚刚添加设置的是Cron为空 所以显示【DISABLED】代表只能自己点击按钮执行
![image](https://images4.c-ctrip.com/target/zb091a0000018d94g83E2.png)
2. 由于我们填了AgentClass 这个属性，所以Hangfire会认为这个是一个AgentJob
 在[作业]显示的名称里面会有 【JOBAGENT】的字样
![image](https://images4.c-ctrip.com/target/zb0q1a0000018c53lEEA0.png)
3. 如果需要设置Cron但对Cron不熟悉的话可以使用
![image](https://images4.c-ctrip.com/target/zb021a0000018hxzk4494.png)

如下图 手动触发试一试 示：
![image](https://images4.c-ctrip.com/target/zb0u1a0000018atyb57A0.png)

4. 如果你想单独手动去执行一次又想要运行时使用不同的参数可以使用
![image](https://images4.c-ctrip.com/target/zb0e1a0000018dm053173.png)

可以看到AgentJob的控制台看到 调用执行成功 参数也传的没问题
![image](https://images4.c-ctrip.com/target/zb0o14000000wyyw723B0.png)

5. 如果你添加了一个周期性job想要临时暂停可以：
![image](https://images4.c-ctrip.com/target/zb0t1a0000018awz9D9A3.png)

6. JobAgent开发的job支持查询运行状态
![image](https://images4.c-ctrip.com/target/zb021a0000018hy4j2949.png)
![image](https://images4.c-ctrip.com/target/zb0n1a00000189xgs86FF.png)

再回到Hangfire的后台看下调用的日志

![image](https://images4.c-ctrip.com/target/zb0g14000000x0tnwF89F.png)

**注意：由于这个是一个单例的JOB，在Onstart方法里面我们
采用 await Task.Delay(1000 * 10); 延迟了10秒
所以如果你在这10秒内重复执行这个Job 会提示 这个Job正在running 不能重新启动！等OnStart方法执行完毕后这个job才能被再次调用**


## 2. 创建一个多例的JOB
其实很简单 就是在类上面加一个[**TransientJob**]标签就变成多例了

如下图所示 我们创建一个测试多例的job：TestTransientJob.cs
然后在它的类上面打上一个[**TransientJob**]标签
如下图所示：

![image](https://images4.c-ctrip.com/target/zb0d14000000wyng13614.png)

采用和上面一样的方式注册到Hangfire里面去！
和上面单例的唯一区别就是 多例的Job 每次都是一个新的实例，不会判断你上一个实例有没有执行完.

## 3. 创建一个可以Hang住OnStart方法的Job
意思就是 Job在执行OnStart方法完成的时候 不去结束这个Job 而是Hang住。
和Console.ReadKey() 类似的感觉！！

等到收到OnStop命令才去终止这个Job。

**常见使用场景：消息队列Client端处理**

使用也很简单 在类上打一个标签[**HangJobUntilStop(true)**]即可

![image](https://images4.c-ctrip.com/target/zb0g14000000x0tupC5A1.png)


## 用于JobAgent的记录log到hangfire 的 Dashbord Console里面 中间件

支持Sqlserver的NUGET 地址：
https://www.nuget.org/packages/Hangfire.HttpJob.Agent.MssqlConsole/

支持Mysql的NUGET 地址：
https://www.nuget.org/packages/Hangfire.HttpJob.Agent.MysqlConsole/

也是开源的 开源代码在：https://github.com/yuzd/Hangfire.HttpJob

这个中间件的目的是能让JobAgent 写log到hangfire的Console

**支持 log记录 和 progress进度条记录**


如下图：

![image](https://images4.c-ctrip.com/target/zb0b15000000xfq3uC3BF.png)

![image](https://images4.c-ctrip.com/target/zb051f000001g7vrsC28B.png)

### 如何在JobAgent记录日志而且Hangfire后台能查到呢？

1. 首先引用中间件的NUGET包
- mysql: [Install-Package Hangfire.HttpJob.Agent.MysqlConsole](https://www.nuget.org/packages/Hangfire.HttpJob.Agent.MysqlConsole/)
- sqlserver: [Install-Package Hangfire.HttpJob.Agent.MssqlConsole](https://www.nuget.org/packages/Hangfire.HttpJob.Agent.MssqlConsole/)

2. 在application.json里面配置
![image](https://images4.c-ctrip.com/target/zb0b15000000xfq8oDC87.png)

3. 在startUp.cs文件里面注册
![image](https://images4.c-ctrip.com/target/zb0r15000000xbrjh878F.png)

4. 在Job类里面使用
![image](https://images4.c-ctrip.com/target/zb0q15000000xemu1627E.png)

### 注意说明：
如果你不注册使用MysqlConsole这个中间件的话，

那么默认的：
jobContext.Console.WriteLine 方法，代码运行不会报错 默认实现等于 _logger.LogInformation(message);

### jobagent里面如何记录progress呢？

```csharp
        public override async Task OnStart(JobContext jobContext)
        {
            //第一种方式
            // 注意这行的意思是创建一个progressbar 10代表初始值 满分是100(固定值无法设定)
            var bar = jobContext.Console.WriteProgressBar("testbar", 10);

            for (int i = 0; i < 10; i++)
            {
                bar.SetValue(i*10);//更新progressbar的进度 %10 %20 %30 .... %100
                await Task.Delay(1000);
            }

            bar.SetValue(100);//让progress到100%
            
            //第二种方式
            //使用扩展方法的方式
            var list = new List<string>{"1","2","3","4","5"};
            foreach (var item in list.WithProgress(jobContext.Console)) // WithProgress是扩展方法
            {
                jobContext.Console.WriteLine(item); 
                //由于list的count=5  每循环次一次会更新progress 所以会按照这个进度： 20% 40% 60% 80% 100%
            }

        }
```
 ![image](https://images4.c-ctrip.com/target/zb0t1f000001gelzf2E49.gif)