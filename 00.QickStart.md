这里用Mysql作为hangfire的存储。

nuget引用如下包：
### Hangfire.Dashboard.BasicAuthorization
### Hangfire.MySql.Core
### NLog.Extensions.Logging


```

 public class Startup
    {
       
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddHangfire(Configuration);//Configuration是下面的方法
        }
        private void Configuration(IGlobalConfiguration globalConfiguration)
        {
            globalConfiguration.UseStorage(
                    new MySqlStorage(
                        "HangfireMysqlConnectionString",
                        new MySqlStorageOptions
                        {
                            TransactionIsolationLevel = IsolationLevel.ReadCommitted,
                            QueuePollInterval = TimeSpan.FromSeconds(15),
                            JobExpirationCheckInterval = TimeSpan.FromHours(1),
                            CountersAggregateInterval = TimeSpan.FromMinutes(5),
                            PrepareSchemaIfNecessary = true,
                            DashboardJobListLimit = 50000,
                            TransactionTimeout = TimeSpan.FromMinutes(1),
                            TablePrefix = "hangfire"
                        }))
                .UseConsole(new ConsoleOptions()
                {
                    BackgroundColor = "#000079"
                })
                .UseHangfireHttpJob(new HangfireHttpJobOptions
                {
                    MailOption = new MailOption
                    {
                        Server = "smtp.qq.com",
                        Port = 465,
                        UseSsl = true,
                        User = "1877682825@qq.com",
                        Password = "test",
                    },
                    DefaultRecurringQueueName = "recurring" //这个是在下面设置的queue列表中的其中一个
                });
        }
        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory logging)
        {
            #region NLOG
            NLog.LogManager.LoadConfiguration("NLog.Config");
            logging.AddNLog();
            #endregion


            //强制显示中文
            System.Threading.Thread.CurrentThread.CurrentUICulture = new System.Globalization.CultureInfo("zh-CN");

            //强制显示英文
            //System.Threading.Thread.CurrentThread.CurrentUICulture = new System.Globalization.CultureInfo("");

        

            var queues = new List<string> {"default","apis","recurring"};
            app.UseHangfireServer(new BackgroundJobServerOptions
            {
                ServerTimeout = TimeSpan.FromMinutes(4),
                SchedulePollingInterval = TimeSpan.FromSeconds(15),//秒级任务需要配置短点，一般任务可以配置默认时间，默认15秒
                ShutdownTimeout = TimeSpan.FromMinutes(30),//超时时间
                Queues = queues,//队列
                WorkerCount = Math.Max(Environment.ProcessorCount, 40)//工作线程数，当前允许的最大线程，默认20
            });

            var hangfireStartUpPath = "/job";
            app.UseHangfireDashboard(hangfireStartUpPath, new DashboardOptions
            {
                AppPath = "#",
                DisplayStorageConnectionString = false,
                IsReadOnlyFunc = Context => false,
                Authorization = new[] { new BasicAuthAuthorizationFilter(new BasicAuthAuthorizationFilterOptions
                {
                    RequireSsl = false,
                    SslRedirect = false,
                    LoginCaseSensitive = true,
                    Users = new []
                    {
                        new BasicAuthAuthorizationUser
                        {
                            Login = "admin",
                            PasswordClear =  "test"
                        }
                    }

                }) }
            });

            var hangfireReadOnlyPath = "/job-read";
            //只读面板，只能读取不能操作
            app.UseHangfireDashboard(hangfireReadOnlyPath, new DashboardOptions
            {
                IgnoreAntiforgeryToken = true,
                AppPath = hangfireStartUpPath,//返回时跳转的地址
                DisplayStorageConnectionString = false,//是否显示数据库连接信息
                IsReadOnlyFunc = Context => true
            });

            app.Run(async (context) =>
            {
                await context.Response.WriteAsync("ok.");
            });
        }
    }

```
注意： 如果没有在数据库里面创建一个db叫hangfire的话 会报错！
可以不创建hangfire的表 因为按照如上配置 启动程序会判断有没有叫hangfire的db。如果存在没有表会初始化hangfire的表！

# 按照以上配置 启动程序 
浏览器打开 localhost:5000/job 就会打开hangfire的 dashbord
![image](https://images4.c-ctrip.com/target/zb0n14000000wn2rf80CF.png)

![image](https://images4.c-ctrip.com/target/zb0t14000000wo2ca227A.png)

浏览器打开 localhost:5000/job-read 就会打开hangfire的只读 dashbord 以上按钮将隐藏



