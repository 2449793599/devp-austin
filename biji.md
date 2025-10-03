# AUSTIN--统一消息推送平台

![](doc/images/1.jpeg)
![](doc/images/640.png)

[参考文档](https://www.yuque.com/u1047901/eg5qvy/hh0gk5p4uwie8bva)

## 1. 部署

1. 前端项目：https://github.com/ZhongFuCheng3y/austin-admin
   - austin-admin：基于AMIS
   ```
   git clone https://github.com/ZhongFuCheng3y/austin-admin
   cd austin-admin
   npm install
   npm start
   ```
2. 后端项目
   - austin-web：强依赖MYSQL和REDIS
   - austin-stream：数据管理
   - austin-data-house：
3. 新建数据库：doc/sql/austin.sql

   项目默认使用的是MYSQL5.7X，如果实际使用MYSQL8则需要调整POM.XML所依赖的版本
   ```
   <!--
        <mysql-connector-java.version>5.1.35</mysql-connector-java.version>
   -->
        <mysql-connector-java.version>8.0.31</mysql-connector-java.version> 
   ```
4. 配置文件：application.properties
```
spring.datasource.url=jdbc:mysql://${austin.database.ip:localhost}:${austin.database.port:3306}/austin?useUnicode=true&characterEncoding=UTF-8&autoReconnect=true&useSSL=false&zeroDateTimeBehavior=convertToNull
spring.datasource.username=${austin.database.username:root}
spring.datasource.password=${austin.database.password:123456}
```
```
spring.redis.host=${austin.redis.ip:localhost}
spring.redis.port=${austin.redis.port:6379}
spring.redis.password=${austin.redis.password:}
```
5. 额外配置：
- 数据管理：austin-stream
```
依赖REDIS和KAFKA：
com.java3y.austin.stream.constants.AustinFlinkConstant
    public static final String GROUP_ID = "austinLogGroup";
    public static final String TOPIC_NAME = "austinTraceLog";
    public static final String BROKER = "austin-kafka:9092";
    
    public static final String REDIS_IP = "austin-redis";
    public static final String REDIS_PORT = "6379";
    public static final String REDIS_PASSWORD = "austin";

以及：
application.properties
austin.business.log.topic.name：TOPIC
```
- 定时任务：xxl-job
```
application.properteis

austin.xxl.job.ip
austin.xxl.job.port
```
- 分布式日志采集：graylog
```
application.properteis

austin.graylog.ip
```
- 系统监控：promethus+grafana
```

```
- 动态配置中心：apollo
- 数据仓库：hive
```
通过FLINK把数据写入到HIVE中（FLINK环境也要安装好），将AUSTIN-DATA-HOUSE的JAR包提交到FLINK执行
```

- [正式环境](http://192.168.0.12:3000/#/crud/list?page=1)
    - 前端地址：192.168.0.12
    - 后端地址：192.168.0.11/192.168.0.20
    - 数据地址：192.168.32.4
- [测试环境](http://10.10.10.91:3000/#/crud?page=1)

[参考文档](https://mp.weixin.qq.com/s/74zN5_CuAFa4RowYGuDI6Q)



对外接口：
```
curl -XPOST "127.0.0.1:8080/send" -H 'Content-Type: application/json' -d
'
{
    "code":"send",
    "messageParam":{
        "receiver":"13788888888",
        "variables":{
            "title":"yyyyyy",
            "contentValue":"6666164180"
        }
    },
    "messageTemplateId":1
}
'
```

WEB界面相关接口：

- /trace
- /material
- /messageTemplate
- /refresh

发送示例：
1. 邮件
```
curl -XPOST "127.0.0.1:8080/send" -H 'Content-Type: application/json' -d
'
{
    "code":"send",
    "messageParam":{
        "receiver":"13788888888",
        "variables":{
            "title":"yyyyyy",
            "contentValue":"6666164180"
        }
    },
    "messageTemplateId":1
}
'

'
{
    "code": "send",
    "messageTemplateId": 40,
    "messageParam": {
        "receiver": "xieming@adwetec.com",
        "extra": null,
        "variables": {
            "content": "测试内容 \u003ca href='http://www.baidu.com'\u003e百度\u003c/a\u003e",
            "title": "测试内容",
            "url": ""
        }
    }
}
'
curl -XPOST 'http://austin.admark.adwetec.cn/send' -H 'Content-Type: application/json' -d '{"code":"send","messageTemplateId":40,"messageParam":{"receiver":"xieming@adwetec.com","extra":null,"variables":{"content":"测试内容 \u003ca href='http://www.baidu.com'\u003e百度\u003c/a\u003e","title":"测试内容","url":""}}}'
```

# 常见问题

1. 发送邮件报错：
```
com.sun.mail.smtp.smtpsendfailedexception: 530 5.7.1 authentication required
```
解决办法：设置参数
```
props.put("mail.smtp.auth"，"true");
props.put("mail.smtp.starttls.enable"，"true")；
```
[参考文档](https://cloud.tencent.com/developer/ask/sof/105578874)