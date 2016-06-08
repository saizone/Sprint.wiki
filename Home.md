# Sprint 接口协议1
  
## 1. 文档信息
Sprint项目的接口协议内容，包括请求方式，参数说明，返回值说明，调用样例等内容    
<br />
## 2. 修改记录
| 版本 | 作者 | 日期      | 描述              |
| --- | --- | --------- | ----------------- |
| 1.0 | T   | 2016/5/25 | 创建              |

<br />

## 3. 接口通用信息
1. 接口基于`HTTP RESTful规范`请求调用
2. 接口URL统一使用 `http://域名:端口/版本/资源/接口名称` 形式 
   通过HTTP Verb（GET,POST,PUT,PATCH,DELETE等）传递参数
   有两种传递方式,URL和Html Body,一般GET动作的接口使用URL传递  
   URL传递参数如：  
	`http://api.sprintweb.com/v1/users/{userId}`  
	'http://api.sprintweb.com/v1/users?username={username}'
   Html Body传递参数如:  
	{"access_token":"abcdef12345"}
3. 响应内容默认`JSON格式`返回
4. 除部分公共信息接口外，其余接口需先进行身份验证才能与服务端交互  
   客户端`通过API_KEY获取TOKEN`用于调用接口时进行身份验证（具体获取方式稍后提供）

<br />

## 4. 返回值
   返回值基于RESTful规范，常见返回值说明如下：

|HTTP返回信息			    |说明					|
|---------------------------|-----------------------|
|HTTP/1.1 200 OK			|请求成功，返回正确的数据	|
|HTTP/1.1 400 Bad Request	|参数错误				|
|HTTP/1.1 401 Unauthorized	|未验证 没有登陆			|
|HTTP/1.1 403 Forbidden		|已登陆但没有权限			|
|HTTP/1.1 404 Not Found		|访问的资源不存在			|
|HTTP/1.1 405 Method Not Allowed	|HTTP错误 方法不允许|
|HTTP/1.1 500 Internal Server Error	|非业务类异常		|
|HTTP/1.1 503 Service Unavailable	|服务器不可用		|

根据HTTP返回状态码，除了返回状态码是`200`并返回正确数据的情况下，其他返回状态码都返回如下格式的数据：

    {"error":{"code":"错误码","msg":"错误码信息"}}

    
## 5. 接口列表
<span id="导航链接" />

|接口导航链接|
|----------|
|[账号接口](#账号接口) / [用户接口](#用户接口) / [收藏接口](#收藏接口) / [产品接口](#产品接口) / [订单接口](#订单接口) <br />
|[评论接口](#评论接口) / [搜索接口](#搜索接口) / [积分接口](#积分接口) / [消息接口](#消息接口) / [公用接口](#公用接口) /|

<span id="账号接口" />
**账号接口**

|URI	               |Http Verb|Description					|
|----------------------|---------|------------------------------|
|/accounts/code		   |GET		 |获取code用于请求access_token信息|
|/accounts/access-token|POST		 |获取access_token信息			|
|/accounts/access-token|DELETE	 |销毁授权						|
|/accounts/password	   |PUT		 |修改密码						|
|/accounts?username={username}	 |GET	|检查用户名是否存在|

<span id="用户接口" />
**用户接口**

|URI	               |Http Verb		|Description			|
|----------------------|----------------|-----------------------|
|[/users/{user_id}](#GET_users)			|GET	|获取用户信息		|
|[/users](#POST_users)					|POST	|创建新用户		|
|[/users/{user_id}](#PUT_users)			|PUT	|修改用户信息		|
|/users/{user_id}/cellphone				|PUT	|验证手机		|
|/users/{user_id}/email					|PUT	|验证邮箱		|

<span id="收藏接口" />
**收藏接口**

|URI	               	|Http Verb		|Description			|
|-----------------------|---------------|-----------------------|
|/favorites/{user_id}	|GET			|获取收藏夹列表			|
|/favorites/{user_id}/products|POST		|添加收藏产品				|
|/favorites/{user_id}/products/{favorite_product_id}|DELETE|删除收藏产品		|
|/favorites/{user_id}/users|POST			|添加收藏用户				|
|/favorites/{user_id}/users/{favorite_user_id}|DELETE|删除收藏用户			|

<span id="产品接口" />
**产品接口**

|URI	               	|Http Verb			|Description			|
|----------------------	|-------------------|-----------------------|
|/products				|GET				|获取产品列表				|
|/products				|POST				|发布产品				|
|/products/{productId}	|GET				|获取产品信息				|
|/products/{productId}	|PUT				|修改产品信息				|
|/products/{productId}/status|PUT			|修改产品状态 待定/上架/下架|
|/products/{productId}	|DELETE				|删除产品				|

<span id="订单接口" />
**订单接口**

|URI	               	|Http Verb			|Description			|
|----------------------	|-------------------|-----------------------|
|orders					|GET				|获取订单列表				|
|orders/{orderId}		|GET				|获取订单信息				|
|orders					|POST				|预订产品				|
|orders/{orderId}		|PUT				|修改订单内容				|
|orders/{orderId}/status|PUT				|修改订单状态				|
|orders/{orderId}		|DELETE				|删除订单				|

<span id="评论接口" />
**评论接口**

|URI	               	|Http Verb			|Description			|
|----------------------	|-------------------|-----------------------|
|comments				|GET				|获取评论列表				|
|comments/{commentId}	|GET				|获取评论内容				|
|comments				|POST				|发表评论信息				|
|comments/{commentId}	|PUT				|修改评论				|
|comments/{commentId}	|PATCH				|回复评论				|
|comments/{commentId}	|DELETE				|删除评论				|
|comments/{userId}/rate	|GET				|获取商户评分				|
|comments/{productId}/rate|GET				|获取产品评分				|

<span id="搜索接口" />
**搜索接口**

|URI	               	|Http Verb			|Description			|
|----------------------	|-------------------|-----------------------|
|search/{products}		|GET				|搜索产品				|
|search/{users}			|GET				|搜索用户				|

<span id="积分接口" />
**积分接口**

|URI	               	|Http Verb			|Description			|
|----------------------	|-------------------|-----------------------|
|payments/{userId}/point|GET				|获取剩余积分				|
|payments/{userId}/point_histories|GET		|获取积分使用记录列表		|


<span id="消息接口" />
**消息接口**

|URI	               	|Http Verb			|Description			|
|----------------------	|-------------------|-----------------------|
|messages				|GET				|获取消息列表 所有/未读	|
|messages/{msgId}		|GET				|获取消息内容				|

<span id="公用接口" />
**公用接口**

|URI	               	|Http Verb			|Description			|
|----------------------	|-------------------|-----------------------|
|/commons/home-menu		|GET				|首页菜单信息				|

<br/>

## 6. 接口详细信息

<span id="GET_users" />
### • GET /users/{userId} 
---

#### 功能

* 获取用户信息

#### URL

* /users/{userId}

#### 支持格式

* JSON

#### HTTP请求方式

* GET

#### 请求参数

|参数|必选|类型|说明|
|:----- |:-------|:-----|----- |
|access_token |true |string|授权的Token |

#### 返回内容

* 用户信息

#### 接口示例

    请求URL：
    http://api.sprintweb.com/v1/users/12345?access_token=abcdef12312123
    
	成功返回：
    {
      "userid":"用户ID 12345",
	  "name":"姓名 Jerry",
      "gender":"性别 0-未设置 1-男 2-女",
      "birthday": "出生日期 1990-01-09",
      "photo_url":"头像地址 http://www.abc.com/50_152082706_1.jpg",
      "email":"邮箱 abc@hotmail.com",
      "phone:"电话 +1(909)3213212",
      "is_verify": 是否验证 true,
      "address": "地址 USA"   
    }

[返回导航链接](#导航链接) | [返回用户接口](#用户接口)
<br />
<br />
<br />


<span id="POST_users" />
### • POST /users/
---

#### 功能

* 创建新用户

#### 接口样式

* /users

#### 支持格式

* JSON

#### HTTP请求方式

* POST

#### 请求参数

|参数|必选|类型|说明|
|:----- |:-------|:-----|----- |
|access_token |ture |string|授权的Token |
|name |false |string |姓名|
|gender |false |int |性别|
|birthday |false |string |生日|
|user_pic_url |false |string |头像地址|
|address |false |string |地址|

#### 返回内容

* 用户信息

#### 接口示例

    请求地址：
    http://api.sprintweb.com/v1/users
    
    请求参数：
    {
      "access_token":"abcdef12313123"
      "userid":"用户ID 12345",
	  "name":"姓名 Jerry",
      "gender":"性别 0-未设置 1-男 2-女",
      "birthday": "出生日期 1990-01-09",
      "photo_url":"头像地址 http://www.abc.com/50_152082706_1.jpg",
      "email":"邮箱 abc@hotmail.com",
      "phone:"电话 +1(909)3213212",
      "is_verify": 是否验证 true,
      "address": "地址 USA"   
    }
    
	成功返回：
     {
      "userid":"用户ID",
	  "name":"姓名",
      "gender":"性别 0-未设置 1-男 2-女",
      "birthday": "出生日期",
      "photo_url":"头像地址",
      "email":"邮箱",
      "phone:"电话",
      "is_verify": 是否验证,
      "address": "地址"   
    }

[返回导航链接](#导航链接) | [返回用户接口](#用户接口)

<br />
<br />
<br />

<span id="PUT_users" />
### • PUT /users/
---

#### 功能

* 修改用户信息

#### 接口样式

* /users/{userid}

#### 支持格式

* JSON

#### HTTP请求方式

* PUT

#### 请求参数

|参数|必选|类型|说明|
|:----- |:-------|:-----|----- |
|access_token |ture |string|授权的Token |
|name |false |string |姓名|
|gender |false |int |性别|
|birthday |false |string |生日|
|user_pic_url |false |string |头像地址|
|address |false |string |地址|


#### 返回内容

* 用户信息

#### 接口示例

    请求地址：
    http://api.sprintweb.com/v1/users/12345
    
    请求参数：
    {
      "access_token":"abcdef12313123"
      "userid":"用户ID 12345",
	  "name":"姓名 Jerry",
      "gender":"性别 0-未设置 1-男 2-女",
      "birthday": "出生日期 1990-01-09",
      "photo_url":"头像地址 http://www.abc.com/50_152082706_1.jpg",
      "email":"邮箱 abc@hotmail.com",
      "phone:"电话 +1(909)3213212",
      "is_verify": 是否验证 true,
      "address": "地址 USA"   
    }

    成功返回：
     {
      "userid":"用户ID",
	  "name":"姓名",
      "gender":"性别 0-未设置 1-男 2-女",
      "birthday": "出生日期",
      "photo_url":"头像地址",
      "email":"邮箱",
      "phone:"电话",
      "is_verify": 是否验证,
      "address": "地址"   
    }

[返回导航链接](#导航链接) | [返回用户接口](#用户接口)

<br />
<br />
<br />