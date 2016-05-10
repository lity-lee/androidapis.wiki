h3. 注册

|标题|注册|
|Key|register|
|请求方式|Post|
|是否需要登录|no|

* 请求参数

|_.参数    |_.类型|_.不为空|_.默认值|_.说明|_.额外|
|username|str|1    ||用户名／手机号||
|code|str|1    ||验证码||
|password|str|1     ||密码|md5加密过|
|password2|str|1     ||密码|md5加密过|

* 返回参数

|_.名字|_.类型|_.不为空|_.默认值|_.说明|_.额外|
|uid|string|1||用户id||
|token|string|1||token||
