# Gee Framework Internals

用 Go 从零复刻一个 Web 框架（Gee），目标不是再造一个 Gin，而是把 Gin 里
"看起来像魔法"的部分拆开看清楚：路由为什么快、中间件为什么能层层包裹、
`net/http` 到底给框架留下了什么接口。

第一天 熟悉前置知识 http.Handler接口(http\cmd)
base1  展示了一个web的基本服务，包含设置路由,绑定了对应的Handler方法
base2  后续可以自定义路由映射规则，统一些处理逻辑
 




