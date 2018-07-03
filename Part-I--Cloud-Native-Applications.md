	Cloud Native 是一种开发风格，它鼓励在持续交付和价值驱动开发领域采用最佳实践。持续交付最佳实践等相关科目参见12-factor Apps（https://12factor.net/zh_cn/），12-factor-apps 主要阐述了开发实践应该与交付运营目标相一致，比如通过声明式编程、管理、监控。SC以多种方式促进这种开发风格，起点是一组易用的分布式组件。
	许多特性都已被Spring boot覆盖，SC基于Spring boot构建。SC提供了两个库（SC context / SC commons）包含了其它一些特性。SC context提供应用上下文服务（引导上下文，加密，刷新范围和环境端点）。SC commons是一组抽象类和常用类，用于对不同具体实现的抽象（SC Netflix vs SC Consul）。
	如果使用SUN JDK过程中遇到“Illegal key size”，请安装“java加密扩展”。
