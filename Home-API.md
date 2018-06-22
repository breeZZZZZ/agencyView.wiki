# 重要说明
## 网站:www....
## 所有的方式：post

code != 0 传入的参数有误等
     message：返回错误的提示

code == 0 传入的参数正确，返回的数据再data的参数中。
     message：success

time：返回的时间戳


# 接口
1. ## 获取验证码
### 路径：/api/user/getCheckCode
### 返回的data说明
code：验证码

返回：
{"code":0,"message":"success","data":{code:"12"},"time":1529404409}

2. ## 登陆接口
### 路径：/api/user/login
### 返回的data说明
token：token码
id：其他接口使用的参数

返回：
{"code":0,"message":"success","data":{"token":"7114ca5ee92bfc5c500e120db6730cbc","id":"5aa8a5536385b11c628ff741"},"time":1529404409}

id：其他接口使用的参数