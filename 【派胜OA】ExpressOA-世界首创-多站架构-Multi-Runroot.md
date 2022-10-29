# ExpressOA 多站架构 Multi-Runroot
# 多站托管 高可用

ExpressOA 是现代化的企业级工作流。

基于[派胜](https://www.paicore.com/)自主的高科技融合之道。

使用 C# .NET 和 ASP.NET Core 高性能技术构建。

ExpressOA 基于[派胜首创的多站架构 Multi-Runroot](https://www.paicore.com/cn/blogs/p/expressoa-multi-runroot-architecture.html)，不同于传统的单体和微服务。

ExpressOA 支持多个 runroot 程序实例托管。

每个 runroot 配置不同的安全策略和网络链路。

每个 runroot 基于独立的应用程序配置（appsettings），完全独立提供服务。

自由切换每个 runroot 的网络链路和生产状态。

![](https://cdn.paicore.com/static/tutorials/create-flow_1.png)