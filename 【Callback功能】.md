
![image](https://images4.c-ctrip.com/target/zb0v1d000001eqpkf9A38.png)

## 如上图 可以自行添加 Success 或者 Fail 作为子job

如果定义了Success 那么父job执行成功没有报错则运行 Success定义的job

如果定义了Fail 那么父job执行失败 则运行 Fail定义的job

Success 里面还可以定义 Success 和 Fail

Fail 里面还可以定义 Success 和 Fail

![image](https://images4.c-ctrip.com/target/zb011d000001esl4uC898.png)




## 子Job的Json参数

字段 | 说明
---|---
Url | 请求Url
Method | Post,Get
Data | Post时可以填，如果输入的值包含  @parent@  在运行子job的时候会拿上一级父job的返回值进行replace，对于Fail 如果设置@parent@，应该传递的是报错信息
ContentType | application/json
Timeout | 超时(毫秒)
BasicUserName | basicauth用户名
BasicPassword | basicauth密码
AgentClass | 基于jobAgent开发的httpjob需要填
Headers | key：value 的jsonstring "{\"key\":,\"value\"}"

## 子job执行的逻辑

注意：子job不是作为新的的HangfireHttpJob执行的，是依附在最顶级的父Job的！

举例：

![image](https://images4.c-ctrip.com/target/zb0l1d000001efu079DDC.png)


### 如果：JobA -》 Fail B -> Success BB 


JobA本身执行错误的话则会走重试逻辑(如果开启重试的话)，重试到顶后 进入 Fail B,
Fail B 执行成功 则进入 Success BB。如果Success BB 执行成功，那么 JobA 则认为是成功的，否则认为失败！


### 如果：JobA -》 Fail B -> Fail  BB 


JobA本身执行错误的话则会走重试逻辑(如果开启重试的话)，重试到顶后 进入 Fail B,
Fail B 执行失败 则进入 Fail  BB 。Fail  BB  执行失败，那么 JobA 认为失败！

Fail B 执行成功 进入 Success C,   Success C,执行成功 认为 JobA 认为成功，否则 Job A 认为失败！


### 总结：如果有子job 则会按照子job一路走下去，看最后一个子job是否成功。如果成功 则认为整个链路执行成功，否则认为失败！