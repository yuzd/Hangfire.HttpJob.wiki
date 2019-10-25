# Hangfire.HttpJob 支持job运行成功or失败发送邮件通知

![image](https://images4.c-ctrip.com/target/zb0r190000017s6lgFD6E.png)

字段名称 | 备注
---|---
SendSucMail | 这个httpjob请求**无异常**的时候是否发送通知邮件 默认false
SendFaiMail | 这个httpjob请求**异常**的时候是否发送通知邮件 默认true
Mail | 设置通知邮件地址 如果有多个用半角逗号隔开

# 邮件服务是依赖MailKit.Net.Smtp组件，你需要在你的工程里面配置邮件服务的参数

![image](https://images4.c-ctrip.com/target/zb0a190000017v35y93C6.png)

字段名称 | 备注
---|---
Server | 邮件服务器
Port | 邮件服务器连接端口
UseSsl | 是否使用SSL连接邮件服务器
User | 邮件服务器需要验证时必填
Password | 邮件服务器需要验证时必填

Hangfire.HttpJob会初始化SmtpClient，代码如下：
![image](https://images4.c-ctrip.com/target/zb0f190000017tspwCB8B.png)