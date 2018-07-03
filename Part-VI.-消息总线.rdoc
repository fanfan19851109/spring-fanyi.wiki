spring cloud 消息总线通过一个轻量级的消息代理将分布式系统的各个节点连接起来。这可以用来广播状态的改变（例如配置文件的改变）或其他管理信息的改变。消息总线的设计理念是作为分布式spring boot应用的大管家，但它也可以用来作为不同应用之间的通讯渠道。官方提供了AMQP和Kafka两种发送消息的方式，但是基础特征是一致的。

spring cloud是基于非限制的Apache 2.0协议开源的。如果你找到bug或者想做出贡献，请直接在github提交即可。

快速开始

如果classpath中包含消息总线的jar包，就会启用。只需要把spring-cloud-starter-bus-amqp或者spring-cloud-starter-bus-kafka添加到依赖关系中。还要确定RabbitMQ或者Kafka已经配置好：本地运行不需要做什么，如果远程运行就需要做一些配置，例如：
application.yml. 
spring:
  rabbitmq:
    host: mybroker.com
    port: 5672
    username: user
    password: secret
消息总线目前支持发送消息给所有监听的节点或者eureka上注册的服务。以后会支持更多发送消息的条件。/bus/*端点下存在了一系列的端点，目前有两个端点有具体的实现。1、/bus/env，发送key/value对来更新每个节点的Spring环境。2、/bus/refresh，会重新加载每个应用的配置，实现和应用本身的/refresh端点一样。
