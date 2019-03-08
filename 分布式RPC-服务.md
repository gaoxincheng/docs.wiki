### Dubbo 
#### [模块结构](http://dubbo.incubator.apache.org/zh-cn/docs/user/preface/architecture.html)
![dubbo 组件](images/dubbo.png)

|  节点 | 角色说明 |
| --- | --- |
| Provider  | 暴露服务的服务提供方 |
| Consumer  | 调用远程服务的服务消费方 |
| Registry  | 服务注册与发现的注册中心 |
| Monitor  | 统计服务的调用次数和调用时间的监控中心 |  
| Container  | 服务运行容器 | 

### sofa-rpc
#### [模块结构](https://www.sofastack.tech/sofa-rpc/docs/Structure-Intro)
![sofa 模块](images/sofa-1.png)

### Dubbo & sofa-rpc RPC

|| Dubbo | safa-rpc |
| --- | --- | --- |
|调用方式| sync\future\callback\oneway | sync\future\callback\oneway |
| 协议 | hessian\json | \hession2\json\protobuf |

### 主要功能点

|| Dubbo | safa-rpc |
| --- | --- | --- |
| 注册中心 | Y | Y |
|  服务提供方 | Y | Y |
|  服务消费方 | Y | Y |
|  监控中心 | Y | Y |
|  负载均衡 | Y | Y |