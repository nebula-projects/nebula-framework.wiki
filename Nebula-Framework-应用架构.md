一个Nebula Framework 应用一般由三部分组成： 流程发动器、流程worker和活动Worker. 这三个部分可以是在一个运行实例中，但更常见的情况应该是分布式的运行在不同实例中。 Framework 负责启动worker,注册到Nebula Services并进行通信。  这些Worker可以方便的嵌入到用户的应用中

下面图例描述了一个基本的Nebula Framework <br>

[[images/Nebula-arch.jpg|width=1152]]
![](images/Nebula-arch.jpg)