* [接口：ngx_cc的API - route](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#%E6%8E%A5%E5%8F%A3ngx_cc%E7%9A%84api---route)
  * [route.cc与route.cast](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#routecc%E4%B8%8Eroutecast)
    * [通道内通信与跨通道通信](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#1-%E9%80%9A%E9%81%93%E5%86%85%E9%80%9A%E4%BF%A1%E4%B8%8E%E8%B7%A8%E9%80%9A%E9%81%93%E9%80%9A%E4%BF%A1)
    * [子通道](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#2-%E5%AD%90%E9%80%9A%E9%81%93)
    * [目标通道需要识别子通道](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#3-%E7%9B%AE%E6%A0%87%E9%80%9A%E9%81%93%E9%9C%80%E8%A6%81%E8%AF%86%E5%88%AB%E5%AD%90%E9%80%9A%E9%81%93)
    * [跨通道通信的终极方案：切换到目标通道](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#4-%E8%B7%A8%E9%80%9A%E9%81%93%E9%80%9A%E4%BF%A1%E7%9A%84%E7%BB%88%E6%9E%81%E6%96%B9%E6%A1%88%E5%88%87%E6%8D%A2%E5%88%B0%E7%9B%AE%E6%A0%87%E9%80%9A%E9%81%93)
  * [route.self与route.remote](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#routeself%E4%B8%8Erouteremote)
    * [子通道本质上一种remote call](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#1-%E5%AD%90%E9%80%9A%E9%81%93%E6%9C%AC%E8%B4%A8%E4%B8%8A%E4%B8%80%E7%A7%8Dremote-call)
  * [route.isRoot()](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#routeisroot)
  * [route.isInvokeAtMaster()](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2)#routeisinvokeatmaster)

## 接口：ngx_cc的API - route
以如下代码为例：
```lua
ngx_cc = require('ngx_cc')
route = ngx_cc:new()
```
第二组API是route上的属性（你可以理解为对象方法/成员）：
```
route.cluster        : 当前worker所持有的集群配置信息。在同节点的相同channel中，各worker的cluster.master/.super/.router都是一样的；而在同节点的不同channel之间，只有cluster.master是确保一样的。
route.cc()           : 主要的通信函数，支持(super/master/clients/workers)四个方向（direction）。
route.cast()         : route.cc()的一个封装，强制在workers方向上通信。
route.self()         : ngx.location.capture()的一个封装，在当前request的上下文中发起一个子调用(sub-request)
route.remote()       : 对nginx.conf中的localtion '/.../cast'的一个封装，相当于向一个远程的ngx_cc结点发起RPC(remote procedure call)，可以实现跨集群通信（或multi-root architecture）
route.isRoot()       : 工具函数，检查当前节点是否是Root节点
route.isInvokeAtMaster() : 工具函数，检查当前worker是否是multi-workers（即第三层的master/workers通信层）中的route节点，如果是则直接返回true，否则将发起一次worker->master的转发。
route.say()          : (同ngx_cc.say)
route.optionAgain()  : (同ngx_cc.optionAgain)
route.optionAgain2() : (同ngx_cc.optionAgain2)
```
#### route.cc与route.cast
> function route.cc(url, opt)

> function route.cast(url, opt)

其中route.cast()只是route.cc()的一个封装，强制在workers方向上通信。所以下面我们只介绍route.cc()，它是route实例（以及它所代表的通信channel）中的最关键的函数。

route.cc()中的参数url与它“表面的”含义并不太一致，你甚至可以给出一个完整url，例如：
```lua
route.cc('http://www.sina.com.cn/test/invoke?abcd', ngx_cc.optionAgain('matser'))
```
但是由于route.cc()事实上发送的方向是由opt来决定的（例如这里的master），所以url中将只有uri部分会生效。也就是说它完全等效于：
```lua
route.cc('/test/invoke?abcd', ngx_cc.optionAgain('matser'))
```
uri中的'invoke'是无意义的，在这个位置上出现的任何字符都将被直接替换掉并直接转换成'cast'，然后再进入我们在nginx.conf中所配置的：
> * location ~ ^/([^/]+)/cast { ...

进行真正的、针对于'opt.direction'所指定方向的转发。我们通常把这个location称为“/channel_name/cast”。
> 在uri的'invoke'是无意义的，推荐使用invoke这个字符串，仅是因为它可以显式地表明所有route.cc()转发的请求都由某个invoke来处理。

接下来，'?'号字符后的abcd会发生什么呢？

这是一个在url中传入的参数(paraments)。按照ngx.location.capture*的约定，它将与options.args中写入的参数合并到一起。所以上面的代码与下面是等效的（我们可以用占位符'_'来表示当前通道，而不必显式指明它）：
```lua
route.cc('/_/invoke', ngx_cc.optionAgain('matser', { args = { abcd = true }}))
```
关于route.cc()的第二个参数(opt)，请参见有关ngx_cc.optionAgain()的API说明（[在这里](https://github.com/aimingoo/ngx_cc/wiki/ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#ngx_ccoptionagain%E4%B8%8Engx_ccoptionagain2)）。但一些情况下，你只是想新发起一个请求，而与当前worker正在处理的请求（中的参数或信息）无关。那么你就不需要使用ngx_cc.optionAgain()，而是直接构造一个options即可，例如：
```lua
route.cc('/_/invoke', {
	direction ='matser',
	args = {
		abcd = true
	}
})
```
route.cc()的返回值总是两个数据：
> r_status, r_resps

由于route.cc()同时处理1:1和1:*的消息投送，为了提供一致的界面，因此route.cc()约定：
> * r_resps总是返回一个表，包含每一个request返回结果(resp from ngx.location.capture)，因此如果是一个1:1的请求，那么该请求的结果将在r_resps[1]中返回。

> * 只要有（至少）一个请求返回成功，r_status为true；如果所有的请求都失败，则为false。判断某个请求返回的resp成功/失败的条件是：

>> * resp.status == ngx.HTTP_OK

##### 1) 通道内通信与跨通道通信
我们在上面代码的uri中指明了channel_name，但是如果当前所在的通道为'kada'，那么会发生什么情况呢？

这种情况下，通信会被发往你所指明的'test'通道。这一方面实现了“跨通道的通信”（参见后续介绍），另一方面也带来了困扰。为了避免可能带来的潜在BUG，建议你使用下面这样的uri来尽量保证在“通道内通信”（占位符'_'将被自动替换为当前通道，例如'kada'）：
```lua
route.cc('/_/invoke?abcd', ngx_cc.optionAgain('matser'))
```
那么，跨通道通信如何处理呢？

假定我们真的存在这样的需求，那么有两点是你需要特别注意的：
> * 如果在第三层(master/workers)上的通信架构是异构的，那么你并不能保证跨通道的通信能成功，因为当前通道所持有的master/workers信息与目标通道可能不一致。但如果是同构的，那么：

>> * 你可以向master（假定它就是目标通道的router）发消息。但在目标通道中，对这条消息如何处理必须是显式、敏感的：例如调用route.isInvokeAtMaster()来确保由master处理。
>> * 你可以向workers发消息，这与在目标通道中发到workers效果是一样的。

> * 如果在第一层(super/clients)上的通信架构是异构的，那么你并不能保证这两个方向上的消息发送是有效的。

在跨通道通信时，ngx_cc的行为表现与通常情况下并不完全一致。因此（如果你真的需要构建如此复杂的通信模型），建议你使用“子通道”方案。
##### 2) 子通道
首先“子通道”通常只工作在ngx_cc通信的第三层，也就是说通常是在'master'和'workers'方向上适用。如果在第一层使用，你需要记住如下这条规则：
> * 如果在第一层(super/clients)上的通信架构是异构的，那么你并不能保证这两个方向上的消息发送是有效的。

所以建议如果是在第一层(super/clients)上使用子通信，则必须保证架构（super/clients）是同构的。

子通道只能工作在跨通道模式之下，并且需要这样来写uri：
```lua
route.cc('/_/_/test/invokeXXXX?abcd', ngx_cc.optionAgain('matser'))
```
这个uri中，
```
/_/_
```
用了两次占位符来替代"/当前通道/invoke"，这可以显式地表明在使用跨通道通信；接下来的'test'用于指明目标通道，而'XXXX'就是子通道。

这样一样，route.cc会先把请求转成(当前通道为kada)：
> route.cc('/kada/cast/test/invokeXXXX?abcd', ...)

然后在nginx.conf中，localtion rewrite会把它再转换成：
> http://host:port/test/invokeXXXX?abcd', ...)

并根据opt.direction重写了上面的host:port。于是，在目标通道'test'上收到的这个消息时，它事实上就会收到：
> /test/invokeXXXX?abcd

##### 3) 目标通道需要识别子通道
如何在目标通道上处理'invokeXXXX'呢？

显然，根据我们在nginx.conf中的配置，这个请求也会被交由：
> content_by_lua 'ngx_cc.invokes(ngx.var[1], true)';

来处理。ngx_cc.invokes()会根据uri中的'/test/'选择正确的通道，并将请求交给

> route = ngx_cc.channels['test'].invoke

来处理。我们此前讲过，invoke是可以由用户代码定制的——参见文档[架构 - “更复杂的invoke和invokes”](https://github.com/aimingoo/ngx_cc/wiki/ngx_cc%E7%9A%84%E6%9E%B6%E6%9E%84#%E6%9B%B4%E5%A4%8D%E6%9D%82%E7%9A%84invoke%E5%92%8Cinvokes)小节，写一个invoker函数来替代defaultInvoker。在这个函数的处理中就可以加入对uri的进一步识别。例如：
```lua
-- in init_worker.lua
rotue = ngx_cc:new('test')
route.invoke = pcall(function(invoke)
	-- code from ngx_cc.lua
	function defaultInvoke(...)
		for key, action in pairs(invoke or {}) do
			if arg[key] then
				return action(...)
			end
		end
	end
	-- your custom invoker
	return function myInvoker(route, channel, arg)
		local sub = ngx.req.uri.match('/invoke(.*)$')
		if sub then
			...
		else
			return defaultInvoke(...)
		end
	end
end, route.invoke)
```
##### 4) 跨通道通信的终极方案：切换到目标通道
如下代码：
```
test_route = ngx_cc.channels['test']
test_route.cc('/_/invoke?abcd', ngx_cc.optionAgain('matser'))
```
DONE.
#### route.self与route.remote
> function route.self(url, opt)

> function route.remote(url, opt)

route.self()是指在当前request中发起一个子请求（sub-request）。关于sub-request，请参考ngx.location.capture*有关说明。route.self()做这种封装，只是方便你使用ngx_cc.optionAgain()，以及构造与ngx_cc其它API一致的返回结果风格而已。

sub-request只能用在当前host，所以route.self()的url只接受本地请求，即使你带上完整URL，route.self()也会截去host部分（这与route.cc()的行为是一致的）。另外，为route.self的opt.direction指定任何值都是无意义的。除了接口不同，route.self()的表现与ngx.location.capture*完全一样。

相反，route.remote()只能用在外部调用上，它相当于一个Remote Procedure Call(RPC)——当然你也可以用在当前host，但表现也与外部请求没有什么不同（最终的效果其实是由nginx通过proxy_pass完成了一些跨域的转发）。

route.remote()与route.self()在返回值上的处理与route.cc()一致。

##### 1) 子通道本质上一种remote call
仔细阅读route.remote()的代码，它与route.cc()在核心步骤上并没有什么不同。但是route.remote()会将url转换成如下格式再交给nginx中的/channel_name/cast来处理：
```
'/channel_name/cast' .. uri
```
这与子通道的用法是如出一辙的：
```
'/_/_' .. '/target_channel_name/invokeXXXX'
```
也就是说，所谓子通道，事实上也是作为远程请求在处理。它与route.remote()的区别在于：route.remote()的远程host:port是由url来指定的，而子通道的这些信息是使用route.cluster.super或shared:get('ngx_cc.registed.clients')。

如果抛开“子通道”的说法，我们如果要针对super/clients去做一次remote call的简单方法是这样：
```lua
-- 访问super的'/ding'
--     （'invoke'仅用于显式表示向上单播，可用'_'占位）
route.cc('/_/invoke/test', { direction = 'super' })

-- 访问所有clients的'/ding'
--     （'cast'仅用于显式表示向下多播，可用'_'占位）
route.cc('/_/cast/test', { direction = 'clients' })
```
这再一次证明“子通道”不是过nginx.cc()工作在remote call方式下的一个变种而已。而这种remote call方式，就是ngx_cc能够跨通道通信，以及进行多root结点通信的最后秘密了。

最后，整理一下这些url型式所表达的含义（方向是指opt.direction）：
```
'/_/invoke'           : 目标方向上当前通道中invoke的action
'/_/invoke/ding'      : 目标方向上单播的一个remote call, uri为'/ding'
'/_/cast/ding'        : 目标方向上广播的一个remote call, uri为'/ding'
'/_/_/test/invokeXXX' : 目标方向上的'test'通道中的一个invoke，使用XXX子通道
```
#### route.isRoot()
> function route.isRoot()

该函数简单检测当前工作进程所在结点是否是集群中的Root结点。在ngx_cc集群中，根结点是指没有super的结点，但为了检测的方便，它事实上是判断super与master是否完全相同（即super等于自身）：
> * cluster.master.host == cluster.super.host

> and
> * cluster.master.port == cluster.super.port

在ngx_cc中，如果当前结点是root，则向super方向调用route.cc()的操作会被忽略，不会有任何效果。这种情况下route.cc()的返回值是：
> * r_status, r_resps = true, {}

表明没有任何错误，但实际并没有发生任何请求。
#### route.isInvokeAtMaster()
> function route.isInvokeAtMaster()

该函数检测当前工作进程所在端口是否是集群中的routePort，亦即当前worker是否是router。由于在这一层实现的通讯是master/clients模型，所以该进程也被称为master，且可以通过：
> * opt.direction = 'master'

向它发消息。并且，事实上只有两种方式能安全地向master通信并确信是由它来接收：
> 1) 使用route.cc()并像上面这样指明'master'方向

> 2) 使用/channel_name/hub?action_name&...来触发invoke

但是问题在于，由于nginx是无差别处理各个worker processes的，因此如果采用了别的方式来发消息，那么其它的进程也会收到（你计划发向master）的请求。这种情况下，在用户的invoke代码中（的当前worker process）就需要使用route.isInvokeAtMaster()来检查是否工作在master进程中。

在一个invoke中，你应该这样来调用该函数：
```lua
route.invoke.XXX = function()
	if route.isInvokeAtMaster() then
		...  -- （用户代码）
	end
end
```
这段代码的技巧在于，当isInvokeAtMaster()检测到当前进程是master时，它会直接返回true, 那么用户代码就可以处理XXX请求。但是如果当前不是master，那么isInvokeAtMaster()还会直接将当前的请求做一次复制并转发给master；然后，它返回false。

是的，这里一定要注意，在当前worker process不是master时，这个函数会返回false。因此上面的用户代码并不执行。而同时，由于有一个转发给master的请求触发了，所以当前channel的router进程就会收到并处理这个消息——在这个router进程中，这个isInvokeAtMaster()就会返回true并继续后面的用户代码了。

所以，一旦当前进程不是master，那么就会多出一次请求并激活master来处理之。总而言之，会确保master进程真正处理掉'XXX'请求。

然而有些时候事情并不这么简单——如果你想要处理XXX请求的返回值的话。

这是因为XXX请求的发起者(client/requester)事实上仍然是通过当前进程来获得返回值的，上面的示例代码并没有考虑这一点，因此在当前进程不是master时就简单的退出了——没有给出任何返回，即使另一个进程已经处理了XXX请求。

所以，如果你需要向发起者返回结果值，那么完整的代码是这样：
```lua
route.invoke.XXX = function()
	local no_redirected, r_status, r_resps = route.isInvokeAtMaster()
	if no_redirected then
		...  -- （用户代码）
	else
		route.say(r_status, r_resps)
	end
end
```
在“用户代码”中，只需要像普通WebService API一样通过ngx.say()来返回结果即可。