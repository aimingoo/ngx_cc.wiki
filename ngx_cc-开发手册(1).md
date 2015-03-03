  * [快速入门](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)
    * [基本的运行环境](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#%E5%9F%BA%E6%9C%AC%E7%9A%84%E8%BF%90%E8%A1%8C%E7%8E%AF%E5%A2%83)
    * [一个本地测试的集群](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#%E4%B8%80%E4%B8%AA%E6%9C%AC%E5%9C%B0%E6%B5%8B%E8%AF%95%E7%9A%84%E9%9B%86%E7%BE%A4)
    * [添加你自己的代码](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#%E6%B7%BB%E5%8A%A0%E4%BD%A0%E8%87%AA%E5%B7%B1%E7%9A%84%E4%BB%A3%E7%A0%81)
  * [接口：nginx.conf中的location](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#%E6%8E%A5%E5%8F%A3nginxconf%E4%B8%AD%E7%9A%84location)
  * [接口：ngx_cc的API - ngx_cc](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#%E6%8E%A5%E5%8F%A3ngx_cc%E7%9A%84api---ngx_cc)
    * [ngx_cc:new](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#ngx_ccnew)
    * [ngx_cc.say](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#ngx_ccsay)
    * [ngx_cc.invokes](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#ngx_ccinvokes)
    * [ngx_cc.optionAgain与ngx_cc.optionAgain2](ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(1)#ngx_ccoptionagain%E4%B8%8Engx_ccoptionagain2)

## 快速入门

#### 基本的运行环境

ngx_cc是一个整合到nginx+lua环境的通信框架，在部署nginx+lua（例如OpenResty）环境之后，请参考ngx_cc/nginx.conf来修改你的配置文件。作为测试，你可以直接用该配置文件启动一个nginx实例。
> 注1. 请确认你安装的nginx包含了HttpLuaModule，参考[http://wiki.nginx.org/HttpLuaModule#Installation](http://wiki.nginx.org/HttpLuaModule#Installation)

> 注2. 请确认你安装的nginx已经加入per-worker-listener patch，参考[简介 - ngx_cc所需的运行环境](https://github.com/aimingoo/ngx_cc/wiki/%E7%AE%80%E4%BB%8B#ngx_cc%E6%89%80%E9%9C%80%E7%9A%84%E8%BF%90%E8%A1%8C%E7%8E%AF%E5%A2%83)

> 注3. 如果你在macosx上使用本框架，你可能需要为lua安装lua-process模块，参考[这里](https://github.com/mah0x211/lua-process)

> 注4. 如果本机上已经启动了nginx实例，请先shutdown之，或修改本nginx.conf中pid、listen两个配置项，以避免冲突

例如：
* 下载ngx_cc
```
> cd ~
> git clone https://github.com/aimingoo/ngx_cc
```

* 修改ngx_cc的示例ngx_cc配置
```bash
> cd ~/work/ngx_cc
> grep -n 'aimingoo' nginx.conf # 修改如下配置到你的ngx_cc下载目录的完整路径
26:     lua_package_path '/Users/aimingoo/work/ngx_cc/?.lua;;';
27:     init_worker_by_lua_file '/Users/aimingoo/work/ngx_cc/init_worker.lua';
```

* 启动nginx
```bash
> cd ${NGINX}/sbin                     # 设${NGINX}为nginx安装目录
> sudo ./nginx -c ~/work/ngx_cc/nginx.conf  # 设~/work/ngx_cc为ngx_cc安装目录
> tail ../logs/error.log               # 默认的error.log路径
```

可以看到如下日志信息（共4组，每个worker进程1组，可以通过进程id来识别，例如下面的3162）：
```
2015/02/20 17:28:29 [alert] 3162#0: [lua] init_worker.lua:31: DONE. in init_worker.lua, context: init_worker_by_lua*
2015/02/20 17:28:29 [alert] 3162#0: *1 [lua] ngx_cc.lua:108: cc(): Cast from port 8011 to master, done. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3162%20n*:80%20n*:8011 HTTP/1.0"
2015/02/20 17:28:29 [alert] 3162#0: *1 [lua] ngx_cc_core.lua:185: invoker(): 3162 listen at port 8011, router.port: 8011, and master pid/port: 3160/80. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3162%20n*:80%20n*:8011 HTTP/1.0"
2015/02/20 17:28:29 [alert] 3162#0: *13 [lua] ngx_cc.lua:108: cc(): Cast from port 8011 to master, done. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /kada/invoke?setWorker&lsof=p3162%20n*:80%20n*:8011 HTTP/1.0"
2015/02/20 17:28:29 [alert] 3162#0: *13 [lua] ngx_cc_core.lua:185: invoker(): 3162 listen at port 8011, router.port: 8011, and master pid/port: 3160/80. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /kada/invoke?setWorker&lsof=p3162%20n*:80%20n*:8011 HTTP/1.0"
```
第一行表明init_worker.lua过程已经结束了。这意味着后续的4行日志都是在新的coroutine添加的。这也意味着init_worker.lua中事实上发起了一些http request。
第二行中‘from port 8011 to master’，表明这是一个从worker->master的一个ngx_cc通信。这个通信发生在如下http request中：
> /test/invoke?setWorker&lsof=p3162%20n*:80%20n*:8011

第三行是ngx_cc的worker初始化完成的信息：
> 3162 listen at port 8011, router.port: 8011, and master pid/port: 3160/80.

第四、五行是第2~3行是一样的，只是通信发生在kada这个通道上。

总共4组的信息也基本上一致。检查一下各进程初始化完成时的输出信息：
```bash
> grep '/test/' ../logs/error.log | grep 'listen at port'
2015/02/20 17:28:29 [alert] 3162#0: *1 [lua] ngx_cc_core.lua:185: invoker(): 3162 listen at port 8011, router.port: 8011, and master pid/port: 3160/80. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3162%20n*:80%20n*:8011 HTTP/1.0"
2015/02/20 17:28:29 [alert] 3164#0: *3 [lua] ngx_cc_core.lua:185: invoker(): 3164 listen at port 8013, router.port: 8011, and master pid/port: 3160/80. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3164%20n*:80%20n*:8013 HTTP/1.0"
2015/02/20 17:28:29 [alert] 3161#0: *7 [lua] ngx_cc_core.lua:185: invoker(): 3161 listen at port 8010, router.port: 8011, and master pid/port: 3160/80. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3161%20n*:80%20n*:8010 HTTP/1.0"
2015/02/20 17:28:29 [alert] 3163#0: *10 [lua] ngx_cc_core.lua:185: invoker(): 3163 listen at port 8012, router.port: 8011, and master pid/port: 3160/80. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3163%20n*:80%20n*:8012 HTTP/1.0"
```
请注意各个worker进程所列出的route.port，以及master pid/port都是一样的：
> router.port: 8011, and master pid/port: 3160/80

#### 一个本地测试的集群
接下来，参考如下代码来创建一个本地测试集群：
```bash
> # 复制多份nginx.conf
> cp ~/work/ngx_cc/nginx.conf ~/work/ngx_cc/nginx.conf.1
> cp ~/work/ngx_cc/nginx.conf ~/work/ngx_cc/nginx.conf.2

> # 修改配置(nginx.conf.1和nginx.conf.2)的如下行
> grep -Pne 'pid\t|listen\t' ~/work/ngx_cc/nginx.conf.1
13:pid      logs/nginx.pid.1;
36:             listen      90;
37:             listen      9010 per_worker;
> grep -Pne 'pid\t|listen\t' ~/work/ngx_cc/nginx.conf.2
13:pid      logs/nginx.pid.2;
36:             listen      100;
37:             listen      10010 per_worker;

> # 启动多个nginx实例
> sudo ./nginx -c ~/work/ngx_cc/nginx.conf.1
> sudo ./nginx -c ~/work/ngx_cc/nginx.conf.2
```
查看日志：
```bash
> grep '/test/' ../logs/error.log | grep 'listen at port'
...(参见此前分析中的log片断)
2015/02/20 18:05:41 [alert] 3320#0: *7 [lua] ngx_cc_core.lua:185: invoker(): 3320 listen at port 9013, router.port: 9010, and master pid/port: 3316/90. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3320%20n*:90%20n*:9013 HTTP/1.0"
2015/02/20 18:05:41 [alert] 3319#0: *3 [lua] ngx_cc_core.lua:185: invoker(): 3319 listen at port 9012, router.port: 9010, and master pid/port: 3316/90. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3319%20n*:90%20n*:9012 HTTP/1.0"
2015/02/20 18:05:41 [alert] 3317#0: *1 [lua] ngx_cc_core.lua:185: invoker(): 3317 listen at port 9010, router.port: 9010, and master pid/port: 3316/90. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3317%20n*:90%20n*:9010 HTTP/1.0"
2015/02/20 18:05:41 [alert] 3318#0: *10 [lua] ngx_cc_core.lua:185: invoker(): 3318 listen at port 9011, router.port: 9010, and master pid/port: 3316/90. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3318%20n*:90%20n*:9011 HTTP/1.0"
2015/02/20 18:05:52 [alert] 3363#0: *1 [lua] ngx_cc_core.lua:185: invoker(): 3363 listen at port 10012, router.port: 10012, and master pid/port: 3360/100. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3363%20n*:100%20n*:10012 HTTP/1.0"
2015/02/20 18:05:52 [alert] 3361#0: *5 [lua] ngx_cc_core.lua:185: invoker(): 3361 listen at port 10010, router.port: 10012, and master pid/port: 3360/100. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3361%20n*:100%20n*:10010 HTTP/1.0"
2015/02/20 18:05:52 [alert] 3364#0: *7 [lua] ngx_cc_core.lua:185: invoker(): 3364 listen at port 10013, router.port: 10012, and master pid/port: 3360/100. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3364%20n*:100%20n*:10013 HTTP/1.0"
2015/02/20 18:05:52 [alert] 3362#0: *18 [lua] ngx_cc_core.lua:185: invoker(): 3362 listen at port 10011, router.port: 10012, and master pid/port: 3360/100. while sending to client, client: 127.0.0.1, server: localhost, request: "GET /test/invoke?setWorker&lsof=p3362%20n*:100%20n*:10011 HTTP/1.0"
```
除了前面分析过的在80端口上的日志之外，我们还看到了90和100端口上的nginx实例的日志输出。这两组日志的worker进程所列出的route.port，以及master pid/port类似如下：
> * router.port: 9010, and master pid/port: 3316/90
> * router.port: 10012, and master pid/port: 3360/100

我们可以大致画一下这个集群的结构：
[[images/cluster_arch_4.png]]

注意这里有点小技巧：因为这些clients的super都是127.0.0.1:80，是ngx_cc配置的缺省值，所以不需要修改init_worker.lua中的ngx_cc:new()的配置。但如果你需要将super配置在不同的HOST/PORT上，例如假定你需要给127.0.0.1:90这个实例的后端再加一个client，那么就需要复制并修改init_worker.lua了。如下：
```bash
> # 复制多份nginx.conf
> cp ~/work/ngx_cc/nginx.conf ~/work/ngx_cc/nginx.conf.11

> # 复制多份init_worker.lua
> cp ~/work/ngx_cc/init_worker.lua ~/work/ngx_cc/init_worker_11.lua

> # 修改配置(nginx.conf.11)的如下行
> grep -Pne 'pid\t|listen\t|init_worker_by_lua_file' ~/work/ngx_cc/nginx.conf.11
13:pid      logs/nginx.pid.11;
27:         init_worker_by_lua_file '/Users/aimingoo/work/ngx_cc/init_worker_11.lua';
36:             listen      1100;
37:             listen      11010 per_worker;

> # 修改代码(init_worker_11.lua)，在require('ngx_cc')之后添加一行
> grep -A1 -Fe "require('ngx_cc')" ~/work/ngx_cc/init_worker_11.lua
ngx_cc = require('ngx_cc')
ngx_cc.cluster.super = { host='127.0.0.1', port='90' }

> # 启动nginx实例
> sudo ./nginx -c ~/work/ngx_cc/nginx.conf.11
```

OK. 我们现在来看看这个集群变成怎样了：
```bash
curl -s 'http://127.0.0.1/test/hub?getServiceStat' | python -m json.tool
```
```json
{
    "clients": {
        "127.0.0.1:100": {
            "clients": [],
            "ports": "10011,10013,10010,10012",
            "routePort": "10012",
            "service": "127.0.0.1:100",
            "super": "127.0.0.1:80"
        },
        "127.0.0.1:90": {
            "clients": {
                "127.0.0.1:1100": {
                    "clients": [],
                    "ports": "11011,11012,11010,11013",
                    "routePort": "11013",
                    "service": "127.0.0.1:1100",
                    "super": "127.0.0.1:90"
                }
            },
            "ports": "9011,9013,9012,9010",
            "routePort": "9010",
            "service": "127.0.0.1:90",
            "super": "127.0.0.1:80"
        }
    },
    "ports": "8012,8010,8013,8011",
    "routePort": "8011",
    "service": "127.0.0.1:80"
}
```

#### 添加你自己的代码
需要先了解一点：
> 在lua for nginx中，ngx.location.capture*只能工作在下面这些上下文中（参见: [http://wiki.nginx.org/HttpLuaModule#ngx.location.capture](http://wiki.nginx.org/HttpLuaModule#ngx.location.capture)）：
> * context: rewrite_by_lua*, access_by_lua*, content_by_lua*

所以，最终使用ngx_cc进行通讯的代码必须位于上述context/phase。对于任何一次通讯来说，必须确信所在的通道(channel)能够提供相应的服务/响应(invoke)。建议这些invoke以module的形式保存在
> ngx_cc/module/

目录下。然后在init_worker.lua中用如下代码装入并apply到你所选择的通道：
```lua
-- route = ngx_cc:new('your_channel')
require('module.your_module').apply(route)
```
其它细节请参考ngx_cc默认提供的模块：
> * module/invoke.lua
> * module/heartbeat.lua

以及[架构 - “更复杂的invoke和invokes”](https://github.com/aimingoo/ngx_cc/wiki/ngx_cc%E7%9A%84%E6%9E%B6%E6%9E%84#%E6%9B%B4%E5%A4%8D%E6%9D%82%E7%9A%84invoke%E5%92%8Cinvokes)小节。

## 接口：nginx.conf中的location
nginx.conf中的配置提供了ngx_cc的所有RESTApi的访问接口。这事实上只有三个（三种）location：
```lua
# caster, internal only
location ~ ^/([^/]+)/cast { ...

# invoke at worker listen port
location ~ ^/([^/]+)/invoke { ...

# hub at main listen port(80), will redirect to route listen port
location ~ ^/([^/]+)/hub { ...
```
cast是由ngx_cc内部调用的。正常情况下，用户代码也不应当通过http request来访问/channel_name/invoke。除了上述三个强制约定的接口,用户代码可以添加更多的location来做外部api，并可以是任意的URL规则。

/channel_name/hub是留给节点之间或外部请求的，所以除非你从本机之外发起http请求，也不建议用户代码直接使用/channel_name/hub。

所有使用ngx_cc的通讯，推荐使用文档“[ngx_cc 开发手册(2)](https://github.com/aimingoo/ngx_cc/wiki/ngx_cc-%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(2))”所述的route接口。

## 接口：ngx_cc的API - ngx_cc
ngx_cc的API分成两组，以如下代码为例：
```lua
ngx_cc = require('ngx_cc')
route = ngx_cc:new()
```
第一组API是是ngx_cc上的属性（你可以理解为类方法/成员）：
```
ngx_cc.tasks         : 缺省的任务列表，你需要自已提供tasks management module来驱动它，参见module/heartbeat.lua和文档“ngx_cc的架构”之“集群的健壮性”小节
ngx_cc.channels      : 所有channel的索引表，使用示例见文档“ngx_cc的架构”之“集群的健壮性”小节中的'scanTasksByWork'任务
ngx_cc.cluster       : 全局的/默认的集群配置信息
ngx_cc:new()         : 集群架构设定、初始化以及channel通信route的创建
ngx_cc.optionAgain() : ngx_cc通信的助手/工具函数
ngx_cc.optionAgain2(): （同上）
ngx_cc.say()         : 向http response输出一个ngx_cc通信的返回值，类似ngx.say()
ngx_cc.invokes()     : 使指定channel响应当前http reuest所请求的服务
```
#### ngx_cc:new
> function ngx_cc:new(channel, options)

该函数是整个ngx_cc框架中唯一需要用':'调用的方法，它用于创建一个指定通道(channel)上的可通讯实例，一般称为route。例如：
```lua
route = ngx_cc:new('test')
```
当ngx_cc:new()的options参数省略时，它创建的总是localhost(127.0.0.1)上的通讯实例，并且是基于单服务器来模拟集群的。下面是options的全部配置和缺省值：
```lua
options = {
    host = '127.0.0.1',
    port = '80',
    dict = 'test_dict',     -- 'channel_name' .. '_dict'
    initializer = 'automatic'
}
```
在开始具体的通信操作之前，你总是需要使用ngx_cc:new()来搭建/初始化整个的通信架构。这是ngx_cc:new()的主要作用。关于该函数的更多细节，请参见文档“[ngx_cc的架构](https://github.com/aimingoo/ngx_cc/wiki/ngx_cc%E7%9A%84%E6%9E%B6%E6%9E%84)”。

#### ngx_cc.say
> function ngx_cc.say(r_status, r_resps)

该函数参数中r_status是不用的，它这样设计的原因只是为了与route.cc()等函数的返回值一致。即通常你可以这样使用它：
```lua
ngx_cc.say(route.cc('/_/invoke'))
```
由于ngx_cc.say并不处理r_status参数，所以无论route.cc()是否调用成功，它都尽量输出r_resps中的信息。由于一个r_resps可能包含多个结果，因此事实上ngx_cc.say()只处理这些结果中有返回正确responseBody，即：
```lua
resp.status == ngx.HTTP_OK
```
的那些通信。

#### ngx_cc.invokes
> function ngx_cc.invokes(channel, master_only)

该函数是用户代码中通常不会用到的。它用来选择一个channel处理当前的request，它被用在nginx.conf中的如下配置中：
```conf
# invoke at worker listen port
location ~ ^/([^/]+)/invoke {
    content_by_lua 'ngx_cc.invokes(ngx.var[1])';
}

# hub at main listen port(80), will redirect to route listen port
location ~ ^/([^/]+)/hub {
    content_by_lua 'ngx_cc.invokes(ngx.var[1], true)';
}
```
它的第二个参数'master_only'表明强制当前请求由workers中的router处理。如果该值为true，则ngx_cc.invokes()会调用isInvokeAtMaster()函数来检测当前worker process是否为router，并尝试向正确的router重发当前http request。

请注意上述的location配置中，
> * /channel_name/hub
> * /channel_name/invoke

都是调用ngx_cc.invokes()来处理请求，二者的区别仅在于master_only参数的值。亦即是二者的处理能力相同，区别在于/hub总是由routePort所在进程处理而已。

不同的channel的处理能力并不一样，定制各channel的invoke的方法请见文档[架构 - “更复杂的invoke和invokes”](https://github.com/aimingoo/ngx_cc/wiki/ngx_cc%E7%9A%84%E6%9E%B6%E6%9E%84#%E6%9B%B4%E5%A4%8D%E6%9D%82%E7%9A%84invoke%E5%92%8Cinvokes)小节。

#### ngx_cc.optionAgain与ngx_cc.optionAgain2
> function ngx_cc.optionAgain(direction, opt)

> function ngx_cc.optionAgain2(direction, opt, force_mix_into_current)

是两个相似的函数，后者(optionAgain2)只是在force_mix_into_current为true值时，强制地将opt抄写到当前option上而已。当该参数为false时，它的效果与optionAgain()是一样的。

这个“强制抄写”在某些时候会很有用，比如你想转发一个请求（到新的worker，或改变它的发送方向），那么你肯定想要这个“新的请求”保持跟旧的请求一样的url与body数据。这种情况下，你就需要使用ngx_cc.optionAgain2()。

除此之外，optionAgain2与optionAgain并没有什么不同。因此下面讲一下ngx_cc.optionAgain()的细节。这是ngx_cc框架中的一个很关键的工具函数，你在很多时候会用到它。

ngx_cc.optionAgain中所说的option（即opt参数）指的是与ngx.location.capture*函数调用时的option参数。所有ngx_cc方法在使用opt参数时，都确保这个约定，即：opt参数与ngx.location.capture*的option参数是同义的。

但ngx_cc在opt参数上添加了一个属性：
> * opt.direction

这个属性值为如下四个字符串之一(ngx_cc v1.0.0)：
```
-- support opt.directions:
--  'super'  : 1:1  send to super node, the super is parent node.
--  'master' : 1:1  send to router process from any worker
--  'workers': 1:*  send to all workers
--  'clients': 1:*  send to all clients
```
现在，我们假定一个请求经nginx过来，交由当前worker process处理。但是，我们希望这个请求是必须由multi-workers中的特定一个来处理——为了简便，这种情况下我们总是假设它由router处理，那么我们只需要这样做('master'是opt.direction的缺省值)：
```lua
route.cc('/_/invoke')
```
即可。这种情况下，ngx_cc.cc()内部就会再调一次
> ngx_cc.optionAgain()

来生成一个缺省的opt参数表(table/object)。这意味着上述代码与下面这行是一样的：
```lua
route.cc('/_/invoke', ngx_cc.optionAgain())
-- OR
route.cc('/_/invoke', ngx_cc.optionAgain({ direction = 'master' }))

```
ngx_cc.optionAgain()有几种调用形式：
> * function ngx_cc.optionAgain()
> * function ngx_cc.optionAgain('direction')
> * function ngx_cc.optionAgain(direction_object)
> * function ngx_cc.optionAgain(direction_object, opt)

采用第一种调用形式：
> * function ngx_cc.optionAgain()

时，该函数返回一个完全复制当前request的请求的option，即（请参考[http://wiki.nginx.org/HttpLuaModule#ngx.location.capture](http://wiki.nginx.org/HttpLuaModule#ngx.location.capture)）：
```lua
opt = {
    direction = 'master',  -- default
    method = ngx.req.get_method(),
    args   = ngx.req.get_uri_args(),
    body   = ngx.req.get_body_data()
}
```
如此一来，这个opt被提交给ngx.location.capture()时就相当于重发了一次当前http request。

当采用第二种形式时，你可以为上述这个opt指定方向而不是使用缺省值master。例如：
```lua
ngx_cc.optionAgain('clients')
```

当采用第三种形式时，你可以使用一个对象来指定复杂的options，并将它mix到缺省的option上。例如：
```lua
ngx_cc.optionAgain({
    direction = 'super',
    body = ''
})
```
这样你就可以在通信中忽略掉body数据。或者，假定当前请求是:
> * /channel_name/invoke?tryDoSomething&x=1&y=2

既想保持x=1&y=2这些参数(args)，又想把请求的action_name从tryDoSomething转到doSomething，那么你可以这样做：
```lua
ngx_cc.optionAgain({
    direction = 'super',
    args = {
        tryDoSomething = false,
        doSomething = true
    }
})
```
或者：
```lua
ngx_cc.optionAgain('super', ngx_cc.optionAgain2({
    args = {
        tryDoSomething = false,
        doSomething = true
    }
))
```
又或者（采用第四种调用形式来组织更复杂的option）：
```lua
ngx_cc.optionAgain({
    direction = 'super',
    args = {
        tryDoSomething = false,
        doSomething = true
    }
}, {
    method = 'POST',
    body = ''
})
```