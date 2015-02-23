# ngx_cc的架构

  * [集群架构](ngx_cc%E7%9A%84%E6%9E%B6%E6%9E%84#ngx_cc-%E9%9B%86%E7%BE%A4%E6%9E%B6%E6%9E%84)
  * [集群通信架构](ngx_cc%E7%9A%84%E6%9E%B6%E6%9E%84#ngx_cc-%E9%9B%86%E7%BE%A4%E9%80%9A%E4%BF%A1%E6%9E%B6%E6%9E%84)
  * [异构的集群通信模型](ngx_cc%E7%9A%84%E6%9E%B6%E6%9E%84#ngx_cc-%E5%BC%82%E6%9E%84%E7%9A%84%E9%9B%86%E7%BE%A4%E9%80%9A%E4%BF%A1%E6%A8%A1%E5%9E%8B)
  * [集群的健壮性](ngx_cc%E7%9A%84%E6%9E%B6%E6%9E%84#ngx_cc-%E9%9B%86%E7%BE%A4%E7%9A%84%E5%81%A5%E5%A3%AE%E6%80%A7)
  * [集群的安全性](ngx_cc%E7%9A%84%E6%9E%B6%E6%9E%84#ngx_cc-%E9%9B%86%E7%BE%A4%E7%9A%84%E5%AE%89%E5%85%A8%E6%80%A7)

## ngx_cc: 集群架构
ngx_cc将集群的物理架构设定为一个树型结构。若将一台物理机器视为一个结点，则该集群由Root/Super/Client三种结点构成：

[[images/cluster_arch_1.png]]

Root是唯一的，但它只在逻辑上表明“没有更上一层的Super”而已，除此之外，它与Super并没有区别。因此整个集群也可以表达为多Root结构，即：

[[images/cluster_arch_2.png]]

>（虽然并不那么明显，但）在ngx_cc中的多Root之间是可以实现通信的。

#### 结点与服务
一个结点在逻辑上是指服务器上运行的一个nginx实例。因此如果在单台服务器上部署多个nginx实例，那么ngx_cc会将它理解为多个结点。这意味着，你可以在单个物理服务器上模拟（由多个结点构成的）整个集群。

换言之，结点与“nginx服务”是相等的概念，它对外的接口即是该nginx实例侦听的端口（即，结点=实例=服务=端口）。这是由nginx.conf中的配置：
```conf
http {
	server {
		listen	   80;
		server_name  localhost;
		...
```
来设定的。

根据现在的描述，我们可以认为，在一个ngx_cc集群中：

    * root是没有super的结点（在代码中它描述为“super等于自身”）
    * super是拥有1个或多个client的结点
    * client通常拥有单个super结点
    * super/clients是否提供相同的服务(invokes)能力，是由用户代码决定的
    * super/clients之间通过其对外公布的端口来通信，例如上述配置中的80

在super/clients之间的通信端口（向上/向下）称为HubPort，它通过
>http://server_name:hub_port/channel_name/hub

来提供服务/响应通信。ngx_cc在结点（的nginx）初始化时，通过如下两种方式来使super/clients持有对方的上述信息：

    * client必须配置super的host+port信息，这需要用户代码通过ngx_cc.cluster.super来指定
    * client会向super上报(report)自已的host+port信息，这将由ngx_cc内置过程initializer()来实现

#### 结点的集群配置(cluster.super setting)
必须在initializer()之前进行先配置它的集群信息（除非你愿意使用默认值）。它的代码如下：
```
ngx_cc = require('ngx_cc')
su = ngx_cc.cluster.super
su.host, su.port = '127.0.0.1', port='80'
```
或直接set一个super结点信息:
```
ngx_cc = require('ngx_cc')
ngx_cc.cluster.super = {
    host = '127.0.0.1',
    port = '80'
}
```
ngx_cc将'127.0.0.1:80'作为默认值，仅是方便你在不修改super配置的情况下，很简单地在localhost上组建一个演示集群（当然，你要开多个nginx并使用多份nginx.conf）。绝大多数情况下，线上环境的代码都需要先配置super然后再进行后续的“结点的初始化”。

#### 结点的初始化(initializer)
内置过程initializer()有两个具体实现，称为manual_initializer/automatic_initializer。manual_initializer()允许用户代码通过在调用ngx_cc:new()之前加入更多的options来初始化当前结点(作为client时)的信息，并立即完成初始化；而automatic_initializer()会自动地收集这些信息并随后（稍有延迟地）完成初始化。

用户代码在调用ngx_cc:new()时可以通过options.initializer来选择使用哪种initializer()，参数默认为'automatic'。

如下代码将完成结点的配置、声明与初始化整个过程：
```lua
ngx_cc = require('ngx_cc')
-- ngx_cc.cluster.super = ....
route = ngx_cc:new('test')
```
#### 结点的配置(options)
上述代码中的new()函数使用了缺省options参数。该参数其缺省值如下：
```
options = {
    host = '127.0.0.1',
    port = '80',
    dict = 'test_dict',
    initializer = 'automatic'
}
-- route = ngx_cc:new('test', options)
```
ngx_cc:new()总是为结点初始化一个通道(channel，稍晚一点我们会具体解释它的意义)，一个结点可以有多个通信通道，这只需要调用多次ngx_cc:new()即可。每个通道必须有一个自己独立的共享词典(shared dictionary)，共享词典只用于登记一些简单信息，因此大小设置在1~10M之间即可。
>	* 词典可以挪作它用，但不能作为另一个channel的词典。

词典声明与初始化都是由nginx自己进行的，它总是声明在nginx.conf中：
```conf
http {
	lua_shared_dict test_dict 10M;
	...
```
在缺省情况下，ngx_cc认为词典名为
> channel_name .. '_dict'

因此如果你在nginx.conf中声明的词典满足这一规则，那么你不需要显式地配置options.dict参数。

需要强调的是，options.host/options.port指的是当前结点(作为client时)的host/port值。
## ngx_cc: 集群通信架构
现在，在我们实现的nginx集群上可以完成'super/clients'之间的双向通信。放在nginx服务上，简单地说，就是两个nginx实例之间是可以通信的了。

问题在于，假定super_a向client_b发一个信息，而client_b结点上的nginx显然是（也通常就是）有多个worker processes的，那么：
>    * 究竟是哪一个worker来处理上述消息呢？
>    * 如何确知是某个worker处理了上述消息呢？

比如super->client发布了两个消息，而两个消息是有逻辑关系的（在同一个seesion/transaction中），那么如何确保这两个消息是投给同一个worker，或者在多个worker之间同步这两个请求呢？

问题的关键在于nginx的multi-workers模型中，各worker是完全对等、相互无依赖/零通信的。我们此前讨论过，这是nginx的核心假定，也是ngx_cc要解决的核心问题。

答案是：在多个worker中“选举”出一个唯一的routePort。
#### channels与routePort
此前我们讨论的“集群架构”其实是nginx集群的物理架构，以及在这个物理架构上的一个简单的影射（亦即是一个简单的super/clients逻辑架构）。
>> 注：我们使用super/clients这样的命名，而不是使用master/clients这样更加通用的命名方式，是因为'master'在nginx中是另有所指的，事实上这个词在ngx_cc中也另有一层（逻辑层上的）含义。

super/clients是“ngx_cc可通信集群架构”中通信层的第一层抽象，表明“服务/nginx实例/hubPort”这个层次上、物理层直接映射而来的通信。而channels代表的则是第二层抽象，它是纯逻辑抽象。它是后续第三层通信与第一层之间的一个中间层——和绝大多数中间层一样，它用于多层之间（例如物理/逻辑层之间）的解耦。

简单地说：
> * 一组super/clients之间可以有多个通信channel
> * 一个通信channel在节点上对应一个routePort
> * 当routerPort上发生一个通信，如何处理该通信是由routePort的invoke代码自行决定的

由于我们将“结点（即super/clients）通信”与“channel通信”进行了解耦，所以下面这样一些推论是成立的：
> * 即使在同一个结点（即同一个nginx实例）上，不同channel之间的routePort也可以是不一样的；但它们report给super的hubPort是一样的。
> * channel之间的具体服务/响应（invokes）就算是同名的，也可以提供完全不同的功能。
> * 在单个结点上，channel代表的是“一个routePort + 一组invoke”，但由哪些worker来响应invoke则是由用户代码决定的。
> * 根据上一条，也可以推论：一个routePort后端的worker/worker_port是0~n个，并不绝对是0个、1个，或由nginx.conf中的worker_processes参数所配置的n个。

现在，我们得到了ngx_cc所实现的集群通信架构的第二、三层次。如下图所示：

[[images/cluster_arch_3.png]]

#### routePort的选举与它在通信中的位置
当nginx启动时，它会创建一个master process和一组(由nginx.conf中的worker_processes参数决定的)worker processes。事实上我们并不知道哪个worker进程会先启动，也同样不知道对应的哪个端口会“率先”提供服务。由于这个过程是不可控的，所以ngx_cc推荐options.initializer使用缺省值'automatic'，这样ngx_cc内核会来决定如何在多个worker中“选举”一个router，这个router的侦听端口即是routePort。

automatic_initializer()选举过程的逻辑是这样的：
>    * 首先，用户代码总是在init_worker_by_lua*中来调用ngx_cc:new()，因此，在init_worker_by_lua完成之前，事实上当前worker并不提供服务；
>    * 因此automatic_initializer()会在ngx_cc:new()中通过os.execute发起一次使用bash shell的、面向当前worker_port的http访问（这个访问的目的是使用进程pid通过lsof换取到端口号），该访问触发ngx_cc_core.lua中的http请求：
>   * /channel_name/invoke?setWorker
>    * 各个worker都会通过setWorker()来响应上述请求时并初始化自己的信息（包括完整的cluster信息），而在完成初始化之前，他们都并不提供服务能力；在这个阶段，setWorker()会通过调用ngx.shared.xxx_dict.add()来抢占'ngx_cc.RouterPort'这个key，以完成routePort的登记。
>    * add()函数是先占的，首先抢到该key的work process即是所有workers中的router，其端口为routePort。

一旦某个worker process成为router，那么它就将具有双重身份：
>   * 它既是一个普通的worker，同时
>   * 又是所有worker中面向channel通信时的router

它的第二个身份在ngx_cc的通信中被称为master。亦即是说，第三层次上的通信采用master/workers模式：
>   * 如果向指定channel的master发消息，则该消息总是由router进程处理的；
>   * router进程可以选择自己处理上述消息（的部分或全部），并决定后续是否由其它workers处理。
>   * 当由workers处理时，router进程与其它worker进程是平等的，即它“有可能会”再次处理该消息。

上述第二、三个逻辑用于处理这样一种情况：router进程写入某个状态，而worker processes会统一根据该状态做后续处理。一个典型的例子是：router更新配置文件，而workers载入该配置文件并hot update。

router是nginx multi-processes中的一个进程，它通过nginx.conf中的
```conf
http {
    server {
        listen     80;
        listen     8010 per_worker; ## 关键配置2
        ...
```
per_worker参数分配到一个端口（例如8011）。作为automatic_initializer()的一项强制要求，你必须用per_worker这个“关键配置”声明一组比默认的（main listen port，例如这里的80）更大的端口——manual_initializer没有这项要求。

当nginx响应main listen port上的请求时，它仍然会有一定的机率将请求分发给router，这个过程是不可控的。用户代码可以读ngx.var.server_port来识别之：如果是80，则来自于main listen process并由nginx内核自动分配；如果是8010等，则是在url上指定端口进行的直接访问（ngx_cc内部也通过相同的方式来访问这些端口）。
#### channel的创建与invoke的初始化
代码：
```lua
ngx_cc = require('ngx_cc')
-- ngx_cc.cluster.super = ....
route = ngx_cc:new('test')
```
用于创建并得到一个channel。上面将new()返回的变量名声明为route，表明这是一个工作在三层通信上的route对象。如前所述，它（至少）代表一个routePort，以及通过这个routePort交互的channel。并且，事实上它是ngx_cc通信框架的一个核心对象，用于完成通信、响应等全部行为。

如此前所述，ngx_cc_core.lua会内置三个invoke：
```lua
	kernal_actions = {
		reportClient = reportClient,
		reportHubPort = reportHubPort,
		registerWorker = registerWorker
	},
```
>   * 在使用automatic_initializer时，ngx_cc_core.lua会再添加一个名为setWorker的内置invoke。但它并没有声明在上述的kernal_actions中。

因此用户代码得到一个route之后，它需要确定如何在这个route上实现（除开上述3~4个action之外的）全部invoke。

ngx_cc假定所有的invoke都是如下格式的http请求：
> http://server_name:PER_WORKER_PORT/channel_name/invoke?action_name

在这其中，PER_WORKER_PORT说明我们的每个invoke动作都要尽可能地认为该请求是发生在某个per_worker_port上的。亦即是说，我们要认为它要么发生在router_port上，要么就（因为router的进一步转发而）发生在所有的worker_port上。

用户代码需要实现针对action_name的具体处理。为了简化代码，建议"invoke?"之后的第一个参数（http url paraments）总是作为action_name，并总是使用boolean类型值——即，如果该参数存在则表示true，不存在则表示false。晚一点我会解释这样做的便利之处。

尽管我并不推荐这样做，但事实上action_name接受任何类型的值。例如kernal_actions的三个actions其实都接受字符串参数：
> * /channel_name/invoke?registerWorker=WORKER_PORT
> * /channel_name/invoke?reportHubPort=HUB_PORT
> * /channel_name/invoke?reportClient=WORKER_PORT_BY_CLIENT

简单地实现一个invoke的代码如下：
```lua
-- (参见init_worker.lua)
route2 = ngx_cc:new('kada')
route2.invoke.showMe = function()
	ngx.say("Hi, Welcome to the ngx_cc cluster!")
end
```
这表明访问如下URL:
> http://localhost/kada/invoke?showMe

时返回的responseBody会是“Hi, Welcome to the ngx_cc cluster!”

请注意，上述示例的showMe()在处理逻辑上并没有对“当前worker”的任何要求，它的invoke工作在任何端口上都是可行的。因此，在访问http://localhost/时将由nginx决定交给哪个工作进程处理。

当然，如果用户代码需要“强制”由router来处理之，那么这个请求的URL改作：
> http://localhost/kada/hub?showMe

就可以了。'hub?...'将把这个请求准确地投送给指定channel上的routePort。
#### 更复杂的invoke和invokes
你可以将一批invoke写入到一个lua module，并通过require()来装载和初始化它们。ngx_cc框架的代码包中提供了这样做的一个示例——它将获取集群服务信息的getServiceStat写成了一个module并放在ngx_cc/module/invoke.lua中：
```lua
-- (参见module/invoke.lua)
local function apply(invoke)
    invoke.getServiceStat = function(route, channel, arg)
        ...
    end
    ...
    return invoke
end

return {
	apply = function(route)
		return apply(route.invoke)
	end
}
```
>   * 建议apply()函数返回invoke表(而不是route实例)

每一个invoke.action_name的处理函数的接口总是：
>   function(route, channel, arg)

其中route是指当前route实例，channel是通道名称，而arg是URL中的参数表（亦即是ngx.req.get_uri_args()的返回值）。在ngx_cc通信过程中，route是并不知道自己所处的channel名称的，这一信息有且仅有在invoke的上述函数接口中可以获得——或者用户代码自己声明的变量/常量值。

一个这样的模块可以apply给任意多个channel的invoke。在这种情况下，如果需要在invoke函数中进行通信（并且需要使用channel_name）的话，那么可以用占位符（下划线‘_’）来替代之。ngx_cc会在通信过程中处理这一语义并填入正确的channel_name。例如在getServiceStat中需要递归列举所有clients上的服务信息：
```lua
	invoke.getServiceStat = function(route, channel, arg)
		route.cc('/_/invoke', route.optionAgain({ direction = 'clients' }))
        ...
```

对于任何一个worker process来说，用户代码可以在init_worker.lua中将ngx_cc framework装载到一个全局变量。例如下面的ngx_cc变量：
```
-- (参见init_worker.lua)
-- load ngx_cc framework
ngx_cc = require('ngx_cc')
...
```
然后我们就可以通过ngx_cc来访问framework中的两张关键的全局表：
```lua
-- next is index of ngx_cc
ngx_cc.invokes(channelName)
ngx_cc.channels
```
其中channels是一个key/value对象，用于通过channel_name得到route实例，即：
```lua
route = ngx_cc:new('test')
print( route == ngx_cc.channels['test'] )  -- true
```
而invokes()是一个函数，用于访问指定channelName的invoke服务。如此前的代码所展示的，通常这些invoke服务登记在route.invoke表中，因此ngx_cc.invokes()事实上只是调用了一个内部的invoker去列举和处理上述route.invoke表而已。这个缺省的invoker实现如下：
```lua
local function defaultInvoker(route, channel, arg)
	for key, action in pairs(route.invoke or {}) do
		if arg[key] then
			return action(route, channel, arg)
		end
	end
end
```
你可以为route.invoke重置一个invoker函数，用自己的逻辑来处理invoke。通过这样的方法，你可以极大地扩展每一个route的处理能力。当然，你一定要清楚这样做的可能后果，并且处理好既已登记的（包括kernal_actions在内的）那些action_name。下面是一段推荐的实现代码：
```lua
route.invoke = pcall(function(invoke)
    -- 处理已登记的invoke，以及你新增的action
    ...
    return function myInvoker(route, channel, arg)
        -- 你的invoker逻辑
    	...
	end
end, route.invoke)
```
## ngx_cc: 异构的集群通信模型
通过默认的automatic_initializer()可以维护一个同构的ngx_cc可通信集群。这个集群的特点是：单个结点中的所有nginx worker processes都会参与通信；无论你开多少个通道，这些worker processes的处理(invoke)能力都是一样的。

这是nginx自身的特性：因为每个worker process都一样，没有差异，所以它不需保证某个request“是/否”投送到指定的worker process。这样来实现Load Balance是很好的，但对于通信来说则并不理想。

假定client/super之间知道每个通道上交换信息的种类/方式，那么这个通道需要所有的worker都参与吗？当然不需要。但在这样的设计下，整个集群的通信模型就将是异构的了。

这事实上涉及两个部分。其一是第一层通信上的问题，即super/clients之间是否需要单根结点。答案是：可选。亦即是说，ngx_cc事实上允许用户为一个client指定多个super，以便于client能在多个super之间建立不同的channels，这当然很复杂，但事实上基于ngx_cc能够实现的。

第二个部分是第三层通信上的问题，即不同channels是否可以包含不同数量的、指定的worker process的问题。答案仍然是：可选。在ngx_cc中，如果你通过manual_initializer()来创建channel，那么你就有机会来为每个channel指定参与通信的具体workers列表。

下面稍为详细地讨论一下这种异构的通信模型的实现框架。
#### 为不同的channel指定super
ngx_cc:new()中，每一个instance.cluster.super的meta.__index将指向ngx_cc.cluster.super。因此在在ngx_cc:new()之前重置super，可以使不同的channel工作在各自的super之下。例如：
```lua
ngx_cc = require('ngx_cc')

ngx_cc.cluster.super = {host='192.168.1.1', port='80'}
route1 = ngx_cc:new('channel_1')
route2 = ngx_cc:new('channel_2')

ngx_cc.cluster.super = {host='10.10.0.1', port='80'}
route3 = ngx_cc:new('channel_3')
```
这样，channel_3将有一个与channel1/2不同的super(10.10.0.1:80)，只要你确保当前结点能访问这两个不同的网段，那么ngx_cc是可以在这样的环境中通信的。

#### 为不同的channel指定worker
在manual_initializer()中完成了基本的初始化工作，但端口配置的工作仍需由用户代码来实现。一个简单的参考如下：
```lua
-- in init_worker.lua
local dict = ngx.shared['channel_4_dict']
dict:set('ngx_cc.RouterPort', '8010')
dict:set('ngx_cc.registed.workers', '8010,8011')
route_4 = ngx_cc:new('channel_4')
```
>你可能会注意到这里并没有向super上报hubPort。是的，manual_initializer()并不主动上报这一信息，它依赖于一个心跳模块(module/heartbeat.lua)来向super更新这个信息。需要说明的是，心跳模块会在worker得到第一个request时触发一次，而后再按interval间隔来触发心跳。

>关于这一部分的细节，请参考下一小节“ngx_cc: 集群的健壮性”。

## ngx_cc: 集群的健壮性
在ngx_cc框架下，super/clients间是可以通过心跳来确认有效性，以确保集群的健壮性的。但通过nginx来搭建的本身是一个短连接的、非可靠的集群，包括其上的通讯也是不依赖状态的http/web api，因此ngx_cc并不打算提供完整的集群健康检查机制，而仅仅是提供简单服务器状态上报(report)。

任何一个super持有它所有第一级clients的Host+HubPort信息，这些信息是在client中的具体channel在initializer()阶段向super去上传(report)的。正常情况下，如果client's nginx中的某个worker process失效导致重置，这并不会影响super/clients的通信能力，这是因为super是通过hubPort来通信，而hubPort是由“nginx的master process”负责的，与某个worker的状态无关。

更进一步的，如果client's nginx整个重置了，那么它会在短时间内无法通信。这种情况下，super中下行的通信会受到影响，但最多也只是导致http connect失效，通信无法达成（ngx.location.capture*会返回错误但不会导致框架层面的系统故障）。ngx_cc通过在如下nginx.conf中加入connect_timeout来减少连接失效带来的影响：
```conf
		# caster, internal only
		location ~ ^/([^/]+)/cast {
			internal;
			...
			proxy_read_timeout      2s;
			proxy_write_timeout     2s;
			proxy_connect_timeout   2s;
		}
```
> 注1：read/write_timeout的值非常小，这是因为ngx_cc主要用来处理私有网络（集群）内的通信，其通信质量会很高；

> 注2：connect_timeout设为2s，主要是考虑到不应当因为ngx_cc的节点间通信而使当前（正在进行中的）request被挂起过久时间。

ngx_cc没有提供在super中自动kick某个失效client的机制。super一旦获得client的report信息，就一直认为该client是存在的；即使它失效了，也仅是短期的、可恢复的。

剩下来，“super故障导致重置”将是ngx_cc中的心跳模块
> * module/heartbeat.lua

所需要处理的唯一问题。因为采用了“上报(report)”来维护super/clients集群信息，所以一旦super重置，则所有client都需要重新report；而client与super之间没有持久连接，所以这个report就只能通过不断的心跳来进行。

由于ngx_cc留备了后台任务的基本接口(ngx_cc.tasks)，因为我们只需要为它初始化一个任务管理器(tasks management)即可。这段代码如下：
```lua
-- (参考module/heartbeat.lua)
-- reset tasks management module
local Tasks = require("lib.ngx_tasks")
local meta = getmetatable(route.tasks)
if not meta or meta.__index ~= Tasks then
	setmetatable(route.tasks, { __index = Tasks })
	...
end
```
接下来，我们向ngx_cc.tasks添加一个heartbeat任务：
```lua
-- (参考module/heartbeat.lua)
-- task of heartbeat
route.tasks:push({
	name = 'heartbeats of clients',
	identifier = 'client_heartbeats',
	interval = 60,
	typ = 'preemption',		-- preemption in multi-workers, only once
	callback = function(self)
		route.self('/_/invoke', { args={heartbeat=true} })
	end
})
```
在这个task中，将每60s触发一次invoke。由于task.typ设置为'preemption'，因此将只有唯一一个worker会实际发起该task：
```lua
-- (参考module/heartbeat.lua)
--	/channel_name/invoke?heartbeat
invoke.heartbeat = function(route, channel, arg)
	local cluster = route.cluster
	if cluster.worker_initiated then
		route.cc('/_/invoke', { direction='super', args={reportHubPort=cluster.master.port} })
		...
	end
end
```
并触发super中该invoke的处理代码，即reportHubPort。

换而言之：client会因为执行task而有一次
> * /channel_name/invoke?heartbeat

请求。super会在
> * /channel_name/invoke?reportHubPort=xxx

中收到上报信息。

根据ngx_tasks模块的要求，我们还需要一个机制来驱动tasks中托管的任务（让他们得到执行的机会）。在ngx_cc中，推荐在nginx.conf中添加如下配置：
```conf
http {
	# install <tasks management> into request's response time
	rewrite_by_lua 'local kada=ngx_cc.channels["kada"]; if kada then kada.tasks:run() end';
	...
```
注意这个示例只处理了kada通道上的心跳。如果要使所有通道上的心跳生效，应该使用类似如下代码（第一步）：
```lua
-- (in init_worker.lua)
-- initiating tasks
ngx_cc.tasks = setmetatable({dict=ngx.shared['YOUR_DICT']}, { __index = require('lib.ngx_tasks') })
-- add scanTasksByWork task
ngx_cc.tasks:push({
	name = 'scan tasks by per-worker',
	identifier = 'scanTasksByWork',
	interval = 60,
	typ = 'normal',
	channels = ngx_cc.channels,
	callback = function(self)
		for channel, route in pairs(self.channels) do
			if route.tasks.run then
				route.tasks:run()
			end
		end
	end
})
```
以及（第二步）：
```conf
http {
	# install <tasks management> into request's response time
	rewrite_by_lua 'ngx_cc.tasks:run()';
	...
```
当然，你也可以在init_worker.lua中使用ngx.timer.at来为tasks初始化定时器，而不是使用rewrite_by_lua来驱动之。这二者间的区别，请参考ngx_tasks模块中有关per-request/per-worker模式的描述。

## ngx_cc: 集群的安全性
ngx_cc没有独立提供集群安全机制，但这其中的确存在隐患。这是因为ngx_cc的三个请求（nginx location）：
> * /channel_name/cast
> * /channel_name/invoke
> * /channel_name/hub

中，只有cast工作在internal模式上。而invoke和hub都工作在普通模式上因而可以被外部请求访问到。这意味着任何浏览器端或远端都有机会发起ngx_cc通信。

请参考nginx的ngx_http_access_module的说明，为nginx.conf中的如下配置：
> * location ~ ^/([^/]+)/invoke {
> * location ~ ^/([^/]+)/hub {

添加限制，使这些location仅能被通信集群中的主机访问。或者，你也可以考虑使用nginx lua中的“access_by_lua*”来提供更复杂的安全限制。

更进一步地，你还可以自由地组合安全认证、主机限制或SSL等各种方案，来为ngx_cc提供安全机制。你在这些方案中需要保护的，仅仅是上述两个location所提供的对外服务而已。