# 感谢  windNight 给的PR 增加了 钉钉通知功能

# 默认该功能是关闭的，需要在工程的配置文件启用钉钉通知功能
![image](https://images4.c-ctrip.com/target/zb0f1g000001hcimdCC4D.png)


# Hangfire.HttpJob 支持job运行成功or失败发送钉钉机器人通知

![image](https://images4.c-ctrip.com/target/zb0j1g000001hc0dg251F.png)

字段名称 | 备注
---|---
SendSuccess | 这个httpjob请求**无异常**的时候是否发送通知 默认false
SendFail | 这个httpjob请求**异常**的时候是否发送通知 默认true
DingTalk.Token | 设置钉钉机器人的群Token 没有这个不会发送的
DingTalk.AtPhones | 设置钉钉机器人发送消息的时候要不要@人，多个用半角逗号隔开
DingTalk.IsAtAll | 设置钉钉机器人发送消息的时候要不要@所有的人，默认false


![image](https://images4.c-ctrip.com/target/zb0u1g000001hch37C863.png)
