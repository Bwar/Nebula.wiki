&emsp;&emsp;Actor为事件（消息）处理者，所有业务逻辑均抽象成事件和事件处理，Actor分为Cmd、Module、Step、Session四种不同类型。
业务逻辑代码均通过从这四种不同类型事件处理者派生子类来实现，专注于业务逻辑实现，而无须关注业务逻辑之外的东西。Nebula是一个
IoC网络框架，开发者只需熟悉Actor相关的类无须对了解整个框架即可开发出分布式服务，对应用开发者而言开发更高效，这是Proactor模
式的Nebula框架跟许多其他网络框架不太一样的地方。

![nebula actor](images/nebula_actor.png)

