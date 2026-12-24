# OpenFrp OPENAPI 使用指南

**欢迎使用 OpenFrp开放映射 API，本指南会帮助您使用我们所提供的API及相关内容。**

>## 阅读前请注意
>
>1. **注意：** OpenFrp OPENAPI 均以`POST`/`GET`方式请求，请求格式为`JSON`。
>
>2. 本文将采用 Postman 工具做请求示例，您可自行前往 Postman 官网下载参照。
>
>3. 除本文所列出的 API 以外，您可自行使用网络抓包工具抓取 OpenFrp 相关的 API 请求，这不会违反用户协议、服务条款等。在传输时，我们采用明文方式传输数据，使用HTTPS保持安全加密。
>
>4. 本文中所显示的大多数密钥、会话ID、用户账户与密码均为虚构，不可用于登录等操作。一般情况下，我们会使用演示账户（test@test.com）来进行操作。本文将尽可能保证获取的量一致。
>
>5. 我们没有义务为您解决您在开发过程中所遇到的错误问题，在使用过程中所遇到的**大多数**问题都可能与我们**无关**！
>
>6. 本文列出的 API *某些地方*可能过时或者有误了，所以欢迎您在使用的同时，帮助我们更新修订本文档。（您可通过提交pr或issue等方式来帮助我们）:-)
>

***

## OpenFrp OPENAPI 使用条款

在您使用 OpenFrp OPENAPI 时，您 **必须** 在项目的 **明显可见位置** 注明使用 OpenFrp OPENAPI ，若要出于美观考虑可尝试降低饱和色，不应恶意隐藏相关内容！若您违反本约定，**我们保留撤销对您使用 OpenFrp OPENAPI 的一切权利**！在使用 OpenFrp OPENAPI 进行商业活动时，必须获得 OpenFrp Project 项目组的**书面协议**授权！

需要在项目有关位置中添加 “此项目由社区开发，OpenFrp 官方不负责除节点问题以外的技术支持” 并尽可能附加技术支持方式。

您必须在请求 OpenFrp OPENAPI 或是有关资源站点时携带应用程序 UA （User Agent）,否则 可能被视为无效请求而被防火墙拦截。您亦可加入第三方开发者交流群（421531763）向我们提交您的应用程序UA。

***

传输 JSON 数据时的 ``content-type`` 均使用 ``application/json``，
如登录等API请直接传输 ``body``

**全局键值说明:**

```json
{
    ...
    "flag": true,
    "msg": "Message"
}
```

 \* OpenFrp API 所有API均包含 ``flag``、``msg`` 两个键值，``flag`` 键值用于确定请求是否成功，返回值为 ``true``，``msg`` 键值用于返回API的消息，例如“登录成功”、“OK”等。需要您注意。

***

**目前, OpenFrp API地址为：**
>**<https://api.openfrp.net>**

您可通过在地址后添加路径来访问API，下文仅向您提供相关API路径以供您参考。

***

## 1. Remote Login 远程安全登录

### (1) 请求授权

请求类型：``POST``

请求地址：``https://api.openfrp.net/argoAccess/requestLogin``

**注意：请务必定义退出逻辑，超出请求阈值将全部返回429**

* 此方法需要使用 curve25519 密钥，有关其生成方法，您可参考参考 [cloudflared/encrypt.go](https://github.com/cloudflare/cloudflared/blob/master/token/encrypt.go)

请求内容：[Body] (注意，以下内容用于实例，不可实际应用)

```json
{
    "public_key": "v6rrxUpQ3-M1VFbs8q-pD2eQe84mmps_5kXneuQq5Bk="
}
```

返回响应：

```json
{
	"code":200,
	"msg":"query ok",
	"data":{
		"authorization_url":"https://console.openfrp.net/usercenter?argoaccess=9a23ed00-07e6-4f11-bcfd-b0216e3bcacf", # 切勿在您的应用中固定该授权URL
		"request_uuid":"9a23ed00-07e6-4f11-bcfd-b0216e3bcacf"
	}
}
```

> *返回值解释：*
> 键名        | 值内容意
> ----------- | ----------------------------  
> code    | 状态码(200:成功/204:未授权/400:参数错误/404:授权不存在) *使用HTTP状态码
> msg        | 消息
> data       | 数据(null或者有数据)
> data.authorization_url    | 授权URL,要求用户拉起浏览器打开
> data.request_uuid     | 本次登录请求的UUID

**uuid全局有效期5分钟，5分钟后任何操作都不会有效**


### (2)轮询授权

**请注意：此接口需要以轮询方式请求返回结果。**

**轮询配置：推荐速率 1次/5s 请求最大时长 5分钟 超出5分钟后的请求将无效**

请求类型：``GET``

请求地址：``https://api.openfrp.net/argoAccess/pollLogin``

**注意：请务必定义退出逻辑，超出请求阈值将全部返回429**

* 此方法需要使用 Curve25519 密钥，有关其方法，您可参考参考 [cloudflared/encrypt.go](https://github.com/cloudflare/cloudflared/blob/master/token/encrypt.go)

请求内容：[Body] (注意，以下内容用于实例，不可实际应用)

```json
{
    "request_uuid": "9a23ed00-07e6-4f11-bcfd-b0216e3bcacf"
}
```

返回响应：

[header] (注意，以下内容用于实例，不可实际应用)
```
x-request-public-key: I9E_WWIGsvz1c_FDo_awTFIMAFR7r_tvKAe90iVKJGk=
```

**header中将返回服务器公钥，用于解密下方的 authorization_data**

[body] (注意，以下内容用于实例，不可实际应用)
```json 

{
	"code":200,
	"msg":"query ok",
	"data":{
		"authorization_data":"CqWR/qmS9j2VHXpKVjU4Tee/Rguubdi+cY81KKALgf/WPT+LIM6txOXsg20QAYgKdSmxveDF1ZeRwCR7HS4idKxI4kj2bDyWAl0hxWRUDph30AMPLA+T3z/aQOdDrZ5+",
		"request_uuid":"9a23ed00-07e6-4f11-bcfd-b0216e3bcacf"
	}
}
```

> *返回值解释：*
> 键名        | 值内容意
> ----------- | ----------------------------  
> code    | 状态码(200/400) *使用HTTP状态码
> msg        | 消息
> data       | 数据(null或者有数据)
> data.authorization_data    | Authorization 加密结果，需要经过解密
> data.request_uuid     | 本次登录请求的UUID

解密完成后，您将获得 Authorization 的明文值，请将其保存。

**uuid全局有效期5分钟，5分钟后任何操作都不会有效**

## 2. 获取用户信息API *``Header``*

>API路径：
>/frp/api/getUserInfo

* 此 API 可帮助您获取用户账户的所有信息，非常有用。

本 API 需要用户已登录，程序已获取用户的会话ID和Authorization验证，并将Authorization写入到header中。

### 请求示例

请求类型：``POST``

请求地址：``https://api.openfrp.net/frp/api/getUserInfo``

请求内容：无，仅需要您POST时附带Authorization即可。  

在请求正常的情况下，您会得到以下返回值：

```json
{
    "data": {
        "outLimit": 1536,
        "used": 0,
        "token": "e900d8f2498202114ec2e9b0597dfb66",
        "realname": false,
        "regTime": "2022-04-06 11:39:01",
        "inLimit": 1536,
        "friendlyGroup": "普通用户",
        "proxies": 4,
        "id": 4,
        "email": "test@test.com",
        "username": "test",
        "group": "normal",
        "traffic": 2171
    },
    "flag": true,
    "msg": "ok"
}
```

> *返回值解释：*
> ``data`` 下的键值
> 键名        | 值内容意
> ----------- | ----------------------------  
> outLimit    | 上行带宽（Kbps）
> used        | 已用隧道（条）
> token       | 用户密钥（32位字符）
> realname    | 是否已进行实名认证（已认证为 ``true`` ，未认证为 ``false`` 。）
> regTime     | 注册时间
> inLimit     | 下行带宽（Kbps）
> friendlyGroup | 用户组名称（文字格式友好名称，可直接输出显示。）
> proxies     | 总共隧道条数（条）
> id          | 用户注册ID
> email       | 用户注册邮箱
> username    | 用户名（用户账户）
> group       | 用户组（系统识别标识）（``normal`` 为普通用户）
>traffic      | ~~红绿灯~~ 剩余流量（Mib）

***

## 3. 获取用户隧道列表 *``Header``*

>API路径：/frp/api/getUserProxies

* 此 API 可帮助您获取用户当前账户下的所有隧道信息（隧道列表）。

本 API 需要用户已登录，程序已获取用户的会话ID和Authorization验证，并将Authorization写入到header中。


### 请求示例

请求类型：``POST``

请求地址：``https://api.openfrp.net/frp/api/getUserProxies``

请求内容：无，仅需要您POST时附带Authorization即可。  

在请求正常的情况下，您会得到以下类似返回值：

```json
{
    "data": {
        "total": 2,
        "list": [{
            "connectAddress": "homoaddr.com",
            "custom": "homo=true",
            "domain": "[\"homoaddr.com\"]",
            "forceHttps": false,
            "friendlyNode": "日本-1",
            "id": 32933,
            "lastLogin": 1687449600000,
            "lastUpdate": 1687449600100,
            "localIp": "19.19.81.0",
            "localPort": 5173,
            "nid": 6,
            "online": false,
            "proxyName": "homo_web",
            "proxyProtocolVersion": false,
            "proxyType": "https",
            "status": true,
            "uid": 19198,
            "useCompression": true,
            "useEncryption": true
        },
        {
            "autoTls": "false",
            "connectAddress": "cn-cq-plc-1.of-7af93c01.shop:51607",
            "forceHttps": false,
            "friendlyNode": "重庆联通-2",
            "id": 120623,
            "lastUpdate": 1687449600900,
            "localIp": "11.45.1.4",
            "localPort": 11451,
            "nid": 41,
            "online": false,
            "proxyName": "foo",
            "proxyProtocolVersion": false,
            "proxyType": "tcp",
            "remotePort": 1892,
            "status": true,
            "uid": 19198,
            "useCompression": false,
            "useEncryption": false,
            "lastLogin": null
        },
        ...
        ]
    },
    "flag": true,
    "msg": "ok"
}
```

> ***返回值解释：***
> `data` 数组的每一个组都代表着一条隧道，键值均可使用本表参考。 `total` 值为该用户的隧道总数。`list` 既该用户账户下的隧道列表
> 键名        | 值内容意 |
> ----------- | ---------------------------- |
> autoTls | 自动TLS（仅较新的隧道，`"true"` `"false"` `"对应目录下证书名称"`） |
> connectAddress | 由服务端自动生成的连接地址（返回`域名:端口`，IP需自行解析获取） |
> custom | 用户隧道的自定义配置文件（仅设置了的隧道） |
> domain | 此绑定的域名（仅HTTP/S） |
> forceHttps | 此隧道是否强制使用HTTPS（`true`/`false`） |
> friendlyNode | 此隧道所属的节点名称（文本） |
> id | 此隧道ID（数字） |
> nid | 此隧道所属的节点号（数字） |
> uid | 此隧道拥有者的注册ID（数字） |
> proxyName | 此隧道名称（文本） |
> proxyProtocolVersion | 此隧道是否启用 proxy协议（`true`/`false`） |
> proxyType | 此隧道类型（`tcp` `udp` `http` `https` `stcp` `xtcp` 等） |
> remotePort | 此隧道远程端口（仅非HTTP/S隧道，数字） |
> lastUpdate | 此隧道最后一次修改的时间（Unix时间戳） |
> lastLogin | 此隧道最后一次启动的时间（Unix时间戳，从未启动则返回`null`） |
> localIp | 此隧道的本地IP地址 |
> localPort | 此隧道的本地端口 |
> online | 此隧道当前在线状态（请求时刷新状态，状态由服务端返回数据） |
> status | 此隧道是否被启用（`true`/`false`） |
> useEncryption | 此隧道是否启用数据加密（`true`/`false`） |
> useCompression | 此隧道是否启用数据压缩（`true`/`false`） |


***

## 4. 新建隧道 *``Header``*

>API路径：/frp/api/newProxy

* 此 API 可帮助您为用户当前账户新建一条新的隧道。**您需要搭配获取节点列表API使用，因为这样您才可以获取到节点ID**

本 API 需要用户已登录，程序已获取用户的会话ID和Authorization验证，并将Authorization写入到header中。


### 请求示例

请求类型：``POST``

请求地址：``https://api.openfrp.net/frp/api/newProxy``

请求内容：

```json
{
    "autoTls": "false",
    "custom": "",
    "dataEncrypt": false,
    "dataGzip": false,
    "domain_bind": "",
    "forceHttps": false,
    "local_addr": "127.0.0.1",
    "local_port": "25565",
    "name": "test",
    "node_id": 44,
    "proxyProtocolVersion": false,
    "remote_port": 27388,
    "type": "tcp",
}
```

> *提交值解释：*
> ``data`` 下的键值
> 键名        | 值内容意 |
> ----------- | ---------------------------- |
> autoTls | 自动TLS（字符串，`"true"` `"false"` `"对应目录下证书名称"`） |
> custom | 用户隧道的自定义配置文件（有关自定义配置文件请参考 [OpenFrp用户文档](https://docs.openfrp.net/use) 与 [gofrp官方文档](https://gofrp.org/docs)） |
> dataEncrypt | 是否启用数据加密（``true``/``false``） |
> dataGzip | 是否启用数据压缩（``true``/``false``） |
> domain_bind | 绑定的域名（非HTTP/S隧道可留空不填，仅HTTP/S隧道有效） |
> forceHttps | 是否强制使用HTTPS（``true``/``false``） |
> local_addr | 本地地址(默认可使用 ``127.0.0.1``) |
> local_port | 本地端口 |
> name | 隧道名称(不支持中文) |
> node_id | 节点ID(纯数字，整数型) |
> proxyProtocolVersion | 是否启用 proxy 协议（``true``/``false``） |
> remote_port | 远程端口 |
> type | 隧道类型（包括: ``tcp udp http https stcp xtcp``） |

在请求正常的情况下，您会得到以下返回值：

```json
{
 "data": null,
 "flag": true,
 "msg": "创建成功",
}
```

> *注意：此API返回值的 ``msg`` 项包含多种信息，其包括隧道创建是否成功的信息内容，需要注意。此API的 ``flag`` 项返回为是否创建成功，成功为 ``true``。*
* 建议在新建隧道操作完成后，重新请求获取用户隧道列表。

***

## 5. 删除隧道 *``Header``*

>API路径：/frp/api/removeProxy

* 此 API 可帮助您将用户的选定隧道从账户中删除。**建议您搭配获取用户隧道列表API使用，因为这样您才可以获取到隧道ID**

本 API 需要用户已登录，程序已获取用户的会话ID和Authorization验证，并将Authorization写入到header中。

### 请求示例

请求类型：``POST``

请求地址：``https://api.openfrp.net/frp/api/removeProxy``

请求内容：

```json
{
    "proxy_id": 11451,
}
```

> *提交值解释：*
> 键名        | 值内容意
> ----------- |----------------------  
> proxy_id        | 隧道ID(纯数字，整数型)

在请求正常的情况下，您会得到以下返回值：

```json
{
 "data": null,
 "flag": true,
 "msg": "操作成功"
}
```

> *注意：此API返回值的 ``msg`` 项包含多种信息，其包括隧道删除操作是否成功的信息内容，需要注意。此API的 ``flag`` 项返回为是否操作成功，成功为 ``true``。*

## 6. **``GET``** 获取节点列表 *``Header``*

>API路径：/frp/api/getNodeList

* 此 API 可帮助您将用户的选定隧道从账户中删除。**建议您搭配获取用户隧道列表API使用，因为这样您才可以获取到隧道ID**

本 API 需要用户已登录，程序已获取用户的会话ID和Authorization验证，并将Authorization写入到header中。

### 请求示例

请求类型：``POST``

请求地址：``https://api.openfrp.net/frp/api/getNodeList``

请求内容：无，仅需要您POST时附带Authorization即可。  

> *``Authorization`` 值请填写登录时获取的会话Authorization，Authorization有效期不明确，可能需要每4小时获取一次，用于进行API鉴权。*

在请求正常的情况下，您会得到以下返回值：

```json
{
	"data": {
		"total": 39,
		"list": [
			{
				"allowEc": false,
				"bandwidth": 50,
				"bandwidthMagnification": 1,
				"classify": 2,
				"comments": "双程CN2GIA CUVIP CMI",
				"enableDefaultTls": true,
				"group": "vip;svip;admin;dev",
				"hostname": "您无权查询此节点的地址",
				"id": 1,
				"maxOnlineMagnification": 1,
				"name": "香港-1「CN2」",
				"needRealname": true,
				"port": "您无权查询此节点的地址",
				"status": 200,
				"unitcostEc": 1,
				"description": "香港-1「CN2」双程CN2GIA CUVIP CMI",
				"protocolSupport": {
					"tcp": true,
					"udp": true,
					"xtcp": false,
					"stcp": false,
					"http": true,
					"https": true
				},
				"allowPort": null,
				"fullyLoaded": false
			},
			{
				"allowEc": false,
				"bandwidth": 100,
				"bandwidthMagnification": 1,
				"classify": 2,
				"comments": "去程HKBN 回程HKIX|CERA->CMI",
				"enableDefaultTls": true,
				"group": "vip;svip;admin;dev",
				"hostname": "您无权查询此节点的地址",
				"id": 2,
				"maxOnlineMagnification": 0.4,
				"name": "香港-2「BGP」",
				"needRealname": true,
				"port": "您无权查询此节点的地址",
				"status": 200,
				"unitcostEc": 1,
				"description": "香港-2「BGP」去程HKBN 回程HKIX|CERA->CMI",
				"protocolSupport": {
					"tcp": true,
					"udp": true,
					"xtcp": false,
					"stcp": false,
					"http": true,
					"https": true
				},
				"allowPort": null,
				"fullyLoaded": false
			},
            ...
		]
	},
	"flag": true,
	"msg": "OK"
}
```

**因实际节点列表JSON信息过长，本文仅截取前两个节点作演示**

> *返回值解释：*
> ``data`` 数组的每一个组都代表一个节点的信息，键值均可使用本表参考。 ``total`` 值为OpenFrp当前节点总数。``list`` 既所有节点的详细信息
> 键名        | 值内容意
> ----------- | ----------------------------  
> allowEc | 是否允许弹性隧道* （尚未启用）
> bandwidth | 节点的带宽数
> bandwidthMagnification | 节点设计的带宽倍率（换算公式：用户速率*带宽倍率 = 实际获得速率）
> classify | 节点所属区域（``1`` 中国大陆、``2`` 港澳台地区、``3``海外地区 ）
> comments | 节点的标签（如：推荐建站 等）
> enableDefaultTls | 节点是否默认启用TLS
> group | 当前节点所允许使用的用户组（normal即普通用户若用户的用户组不存在于此内容内，创建隧道会被服务器拒绝）
> hostname | 节点所属主机名（节点域名）    或者    “您无权查询此节点的地址”
> id | 节点ID
> maxOnlineMagnification | 在线倍率
> name | 节点名称
> needRealname | 节点运行端口    或者    “您无权查询此节点的地址”
> port | 节点运行端口
> status | 节点状态（可参考[HTTP状态码](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Status)）（200为正常）
> unitcostEc |   隧道单价
> description | 节点介绍
> protocolSupport | 节点所支持的隧道类型，更新为子元素单独显示(包括 ``tcp udp http https stcp xtcp`` 使用 ``true`` / ``false``作为区分是否准许，此处不再做详细解释)
> allowPort |  允许的端口（为null或者""则为无端口段限制，例如"``(50000,60000)``"则为远程端口限制在50000-60000之间均可使用）
> fullyLoaded | 节点负载状态（ ``true`` / ``false`` ，状态为 ``true`` 时节点满载不可新建隧道）

***

## 7. 编辑隧道 *``Header``*

>API路径：/frp/api/editProxy

* 此 API 可能并不能帮助您为用户当前账户新建一条新的隧道。因为请求需要提供`proxy_id`，即隧道ID。

本 API 需要用户已登录，程序已获取用户的会话ID和Authorization验证，并将Authorization写入到header中。

### 请求示例

请求类型：``POST``

请求地址：``https://api.openfrp.net/frp/api/editProxy``

请求内容：

```json
{
    "autoTls": "false",
    "custom": "",
    "dataEncrypt": false,
    "dataGzip": false,
    "domain_bind": "",
    "forceHttps": false,
    "local_addr": "127.0.0.1",
    "local_port": "25565",
    "name": "test",
    "node_id": 44,
    "proxyProtocolVersion": false,
    "proxy_id":19198,
    "remote_port": 27388,
    "type": "tcp",
}
```

> *提交值解释：*
> ``data`` 下的键值
> 键名        | 值内容意 |
> ----------- | ---------------------------- |
> autoTls | 自动TLS（字符串，`"true"` `"false"` `"对应目录下证书名称"`） |
> custom | 用户隧道的自定义配置文件（有关自定义配置文件请参考 [OpenFrp用户文档](https://docs.openfrp.net/use) 与 [gofrp官方文档](https://gofrp.org/docs)） |
> dataEncrypt | 是否启用数据加密（``true``/``false``） |
> dataGzip | 是否启用数据压缩（``true``/``false``） |
> domain_bind | 绑定的域名（非HTTP/S隧道可留空不填，仅HTTP/S隧道有效） |
> forceHttps | 是否强制使用HTTPS（``true``/``false``） |
> local_addr | 本地地址(默认可使用 ``127.0.0.1``) |
> local_port | 本地端口 |
> name | 隧道名称(不支持中文) |
> node_id | 节点ID(纯数字，整数型) |
> proxyProtocolVersion | 是否启用 proxy 协议（``true``/``false``） |
> proxy_id | 隧道ID(纯数字，整数型) |
> remote_port | 远程端口(HTTP/S隧道可留空不填) |
> type | 隧道类型（包括: ``tcp udp http https``） |

在请求正常的情况下，您会得到以下返回值：

```json
{
 "data": null,
 "flag": true,
 "msg": "保存成功",
}
```

> *注意：此API返回值的 ``msg`` 项包含多种信息，其包括隧道创建是否成功的信息内容，需要注意。此API的 ``flag`` 项返回为是否创建成功，成功为 ``true``。*

## 8.通过 token 获取隧道列表

>API路径：/api?action=getallproxies&user=<用户密钥,token>

* 此 API 仅可用于获取用户的 全部隧道 列表（JSON），可以以最简单方式使您的应用程式（Applications）接入到 OpenFrp。

* 此 API 仅需 token 鉴权，仅可获取隧道基本信息。由于这个 API 曾经是给 TUI 设计的，故规范有所不同。

>**此 API 已被我们应用于 Frpc 的 Terminal UI，可用于为您参考。相关原理为：**
>
>Frpc 发送请求获取隧道列表 -> 取要启动的隧道的 Proxy_id -> 通过 ez_startup(简易启动)直接启动隧道
>
>*有关简易启动，可参考[用户使用文档](https://openfrp.wiki/use/frpc.html#windows)。*
>
>*即 ``.\<frpc文件名> -u <用户密钥,token> -p <隧道ID>,<隧道ID>(若有多个可使用","分开，最后不要有",")``*


### 请求示例

请求类型：``GET``

请求地址：``https://api.openfrp.net/api?action=getallproxies&user=e900d8f2498202114ec2e9b0597dfb66``

~~请求内容：~~ 此API为GET请求，无需提交 body。

在请求正常的情况下，您会得到以下返回值：

```json
{
    "status": 200,
    "success": true,
    "message": "上午好！Test",
    "data": [
        {
            "node": "114514 # 演示节点1",
            "proxies": [
                {
                    "name": "example1",
                    "id": 11451,
                    "type": "tcp",
                    "remote": "1.example.com:11451",
                    "local": "127.0.0.1:11451"
                }
            ]
        },
        {
            "node": "114514 # 演示节点2",
            "proxies": [
                {
                    "name": "example2",
                    "id": 56456,
                    "type": "udp",
                    "remote": 2.example.com:11451",
                    "local": "127.0.0.1:1"
                },
                {
                    "name": "example3",
                    "id": 494853,
                    "type": "tcp",
                    "remote": "2.example.com:61438",
                    "local": "127.0.0.1:9797"
                }
            ]
        },
        {
            "node": "114514 # 演示节点3",
            "proxies": [
                {
                    "name": "example4",
                    "id": 45645,
                    "type": "tcp",
                    "remote": "3.example.com:11451",
                    "local": "127.0.0.1:1154"
                }
            ]
        }
    ]
}
```

**因实际隧道列表JSON信息过长，本文仅截取部分作演示，并做修改**

> *返回值解释：*
>  ``status`` HTTP状态码
> ``success`` 请求状态
> ``message``代表登录日志信息
> ``data`` 数组的每一个组都代表一个节点下的隧道，此API通过节点分类，将单个节点下的隧道分类列出。
> 键值均可使用本表参考。``proxies`` 既此节点下的全部隧道列表。
> 键名        | 值内容意
> ----------- | ----------------------------
> node | 节点名称
> proxies | 此**节点名称**下的隧道列表
> name | 隧道名称
> id | 隧道ID ( proxy_id )
> typc | 隧道类型（包括: ``tcp udp http https``）
> remote | 远程地址（域名化） 也就是链接地址（譬如 cn-hk-bgp-4.of-7af93c01.shop:11451）
> local | 本地地址（譬如 127.0.0.1:25565）

***


## 9. 签到 *``Header``*

>API路径：/frp/api/userSign

* 此 API 可帮助用户调用签到API签到获取流量。**注意：您不应该设计任何有关自动签到的相关功能，因为这是违反服务条款的行为，自动签到为滥用行为行为之一。**
* **建议您在签到执行并获得回调后搭配获取用户信息API使用，以探测流量更新。**

本 API 需要用户已登录，程序已获取用户的会话ID和Authorization验证，并将Authorization写入到header中。

> [!IMPORTANT] 
> 由于我们近期为签到功能加入了人机验证，此处内容暂不可供参考。

## 10.获取 OpenFrpc 软件资源

>API路径：/commonQuery/get?key=software

* 此 API 可集成到软件以便调用 OPENFRP 的自发行 FRPC 资源服务，亦可用于下载 Frpc。

### 请求示例

请求类型：``GET``

请求地址：``https://api.openfrp.net/commonQuery/get?key=software``

~~请求内容：~~ 此API为GET请求，无需提交 body。

在请求正常的情况下，您会得到以下返回值：

```json
{
  "data": {
    "latest": "/OF_0.61.1_4df06100_250122/",
    "latest_full": "OF_0.61.1_4df06100_250122",
    "latest_ver": "0.61.1",
    "latest_msg": "您当前使用的版本不受支持, 请尽快更新您的客户端",
    "common_details": "更新日志懒得写了, 反正更新就行了...",
    "launcherUpdate": {
     ...
    },
    "launcher_inf": {
     ...
    },
    "source": [
      {
        "label": "CDN/Starshield",
        "value": "https://staticassets.naids.com/client"
      },
      {
        "label": "CDN/ZGIT 高速下载源",
        "value": "https://r.zyghit.cn/download/client"
      }
    ],
    "soft": [
      { ... },
    ],
   }
  "flag": true,
  "msg": "OK",
  "detail": null
}
```

**因实际隧道列表JSON信息过长，本文仅截取部分作演示，并隐藏您不需要的数据**

> * data 返回值解释：*
>  ``flag`` 是否成功
> ``detail`` 返回信息
> ``detail``报错的详细信息
> ``data`` 即主要数据，以下是参考，如 res.data.latest
> 键名        | 值内容意
> ----------- | ----------------------------
> latest | 最新的Frpc的完整版本（目录）
> latest_full | Frpc完整版本号，可用于本地比对版本
> latest_ver | frpc最新版本(纯数字，用于Frpc本体的版本检查)
> latest_msg | 最后一次更新信息(🥕zhou没好好写过)
> common_details | 更新日志（🥕zhou没好好写过）
> launcherUpdate | 官方启动器更新数据(第三方开发者不用管)
> launcher_inf | 官方启动器预览版更新数据（第三方开发者不用管）
> source | 软件下载源，一般直接接 latest_full，例如：https://r.zyghit.cn/download/client/{latest_full}/{file}
> source.label | 下载源名称
> source.value | 下载源 URL
> soft | 用于面板前端的数据，无需注意

***

在您获取到 frpc 的最新版本后，可通过下载请求直接下载 frpc 可执行文件。

例如：OF_0.61.1_4df06100_250122  -> {latest_full}

您获取到了下载镜像的 URL ,可版本拼接与URL后。

例如：https://r.zyghit.cn/download/client/{latest_full}

接下来是操作系统架构，您可以获取用户本机设备的操作系统及系统架构，并于一下结构方式一一对应：

构建方法： frpc_windows_{arch}.zip / frpc_{system}_{arch}.tar.gz -> {file_name}

完整构建：https://r.zyghit.cn/download/client/{latest_full}/{file_name}

其中，windows 发行版使用zip打包，其他操作系统均使用tar.gz格式打包

操作系统 | 应当用于拼接文件名的名称
--------| -------------------
Windows | windows
Linux | linux
macOS | drawin
FreeBSD | freebsd
Android | android （frpc 0.61以后的版本才有）/ **arm64 ONLY**

设备架构 | 应当用于拼接的架构名
-------| ---------------
x64/amd64/64位操作系统 | amd64
x86/i386/32位操作系统 | 386
armv7/arm32 | arm
armv8/arm64 | arm64
arm6| arm6
arm5 | arm5
mips | mips
mips64 | mips64
mipsle/mipsel | mipsle
mips64le/mips64el | mips64le
s390x | s390x

例如，这是一台搭载 linux 操作系统的 x64 架构设备：frpc_linux_amd64.tar.gz

完整下载拼接链接如：https://r.zyghit.cn/download/client/OF_0.61.1_4df06100_250122/frpc_linux_amd64.tar.gz

**必须注意：由于部分下载源存在禁止空UA请求，在任何方式请求OPENFRP的任何有关URL/API时，必须携带您的应用程序UA，否则可能会被防火墙拦截。**
