个人建议和各个地方都推荐的API设计模式。
主要目的是为了防止出现过多的路由项，同时增强可读性和可维护性。
举个例子，比如有一个物流管理系统：

首先设计URL，因为要同时兼顾网页和API，故API统一用API开头。
定为 `/api/:controller/:id` 。

对于其他更复杂的逻辑，可能需要 `/api/:area/:controller/:id` 。

所以路由设计如下：（/api省略）

METHOD | PATH | PARAM | FUNCTION
-------|------|-------|--------
GET|`/order`||获取`order`列表
GET|`/order/:id`||获取特定`order`
POST|`/order`|`id=sth&state=sth&...`|新建一个`order`
POST|`/order/:id`|`id=sth&state=sth&...`|更新特定`order`（整体更新）
PUT|`/order/:id`|`state=sth`|更新特定`order`（部分更新）
DELETE|`/order/:id`||删除特定`order`
GET|`/account`||获取帐号信息
POST|`/account`|`name=sth&phone=sth&...`|更新帐号信息

对于需要选择性的部分，有两种方式：

`/uncoped_order` 

或者 

`/order?state=uncoped`

对于后台来说，如果使用正则表达式路由，前者在匹配项中取出，后者在request参数中取出，复杂度差别不大。
对于前端来说，采用后者只需要定义一个方法（Angular等框架）或只需要一个函数（jQuery等库），较为方便。