### 链式调用
> 这个指引主要完成两个目标 1. 链式调用， 2. 多节点

> 3个api `外部`login/guest & base/rename , `内部` mail/send

[![image.png](https://i.postimg.cc/HxNhsbPB/image.png)](https://postimg.cc/BLxgmP3K)

在[BraidSample](https://github.com/pojol/braid-sample)，有一份完整的样例。

#### gate
> 用于模拟入口节点，可以负责一些`鉴权`,`限流`,`路由` 等功能

#### base 
> 基础服务节点（假设用户量级少的话，这里可以聚合大部分业务逻辑。

#### login
> 登录服务节点（用户处理用户登录相关业务，当业务量大的时候，我们可以通过这种方式拆分业务。

#### mail
> 邮件服务节点