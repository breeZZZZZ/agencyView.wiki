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
### 传入参数说明
	无

### 返回的data说明
code：验证码
codeExpire:验证码过期时间，毫秒

返回：
{"code":0,"message":"success","data":{code:"12",codeExpire:1233},"time":1529404409}

2. ## 登陆接口
### 路径：/api/user/login
### 传入参数说明
	username：用户名
	password：用户密码
	code：验证码

### 返回的data说明
token：token码
id：用户id的hash值

返回：
{"code":0,"message":"success","data":{"token":"7114ca5ee92bfc5c500e120db6730cbc","id":"5aa8a5536385b11c628ff741"},"time":1529404409}

3. ## 登出接口
### 路径：/api/user/out
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明
token：token码
id：用户id的hash值

返回：
{"code":0,"message":"success","data":{},"time":1529404409}


3. ## 我的代理统计
### 路径：/api/proxy/myproxy
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明

total: 所有总计
todayAdd: 所有今日新增
yeaterdayAdd ： 所有昨日新增
 
underTotal: 直属总计
underTodayAdd: 直属今日新增
underYeaterdayAdd ： 直属昨日新增

返回：
{"code":0,"message":"success","data":{"total":100,"todayAdd":100,"yeaterdayAdd":100,"underTotal":100,"underTodayAdd":100,"underYeaterdayAdd":100},"time":1529404409}


4. ## 我的玩家统计
### 路径：/api/proxy/myproxy
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明

total: 所有总计
todayAdd: 所有今日新增
yeaterdayAdd ： 所有昨日新增
 
underTotal: 直属总计
underTodayAdd: 直属今日新增
underYeaterdayAdd ： 直属昨日新增

返回：
{"code":0,"message":"success","data":{"total":100,"todayAdd":100,"yeaterdayAdd":100,"underTotal":100,"underTodayAdd":100,"underYeaterdayAdd":100},"time":1529404409}


5. ## 代理列表
### 路径：/api/proxy/getProxyUserList
### 传入参数说明
	token：token码
	id：用户id的hash值
	page：页码，默认为1
	pageCount:每页数量，默认为10
	searchName:代理名称
	seachBegin: 查找开始的日期时间，2018-01-12
	seachEnd: 查找结束的日期时间，2018-01-12

### 返回的data说明

name: 用户名
createTime: 用户创建的时间，时间戳
race: 代理分成比率, 不带百分号 
raceConfig：比例配置
	min：最小比例
	max：最大比例
	total：总数
	existCount:已用

返回：
{"code":0,"message":"success","data":[{"name":"bree","createTime":1009999999,"race":"10","raceConfig":[{min:"10",max:"12",total:"122",existCount:"12"}]}],"time":1529404409}



6. ## 玩家列表
### 路径：/api/proxy/getProxyUserList
### 传入参数说明
	token：token码
	id：用户id的hash值
	page：页码，默认为1
	pageCount:每页数量，默认为10
	searchName:代理名称
	seachBegin: 查找开始的日期时间，2018-01-12
	seachEnd: 查找结束的日期时间，2018-01-12

### 返回的data说明, 数组

name: 用户名
playerType: 玩家类型
lastLoginTime: 用户最后登陆的时间，时间戳
shui: 流水 

返回：
{"code":0,"message":"success","data":[{"name":"bree","playerType":"游客","lastLoginTime":1009999999,"shui":"0.00"}],"time":1529404409}

7. ## （统计图）新增玩家数、新增代理数
### 路径：/api/report/getNewAddCount
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明, 数组
proxyUser: 代理数据
	(其中key 是 时间，value是数量)

gameUser： 玩家数据
	(其中key 是 时间，value是数量)

返回：
{"code":0,"message":"success","data":{"proxyUser":{"2018-01-01":"100","2018-01-01":"100","2018-01-01":"100","2018-01-01":"100","2018-01-01":"100","2018-01-01":"100"},"gameUser":{}},"time":1529404409}


8. ##  财富页面相关数据
### 路径：/api/user/getUserRelateWealth
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明,

balance: 总资产
todayIncomePersonal： 今天个人收益
todayStreamPersonal： 今天个人税收
todayStreamTeam： 今天团队税收
todayIncomeTeam： 今天团队流水
amountCashPerson： 提现范围

返回：
{"code":0,"message":"success","data":{"balance":"100.00","todayIncomePersonal":"100.00","todayStreamTeam":"100.00","amountCashPerson":"100.00"},"time":1529404409}


9. ##  收益详情
### 路径：/api/user/relateWealthDetail
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明,
	incomePersonal: 我的收益
	teamStream: 团队流水
	childrenStream： 直属流水
	firstChildrenStream: 直属流水
	teamTax: 团队税收
	childrenTax： 下级税收
	firstChildrenTax： 直属税收
		sum：总额
		today：今日
		yesterday：昨日

返回：
{"code":0,"message":"success","data":{"incomePersonal":{"sum":"100.00","today":"100","yesterday":"11.00"},"teamStream":{"sum":"100.00","today":"100","yesterday":"11.00"},"childrenStream":{"sum":"100.00","today":"100","yesterday":"11.00"},"firstChildrenStream":{"sum":"100.00","today":"100","yesterday":"11.00"},"teamTax":{"sum":"100.00","today":"100","yesterday":"11.00"},"childrenTax":{"sum":"100.00","today":"100","yesterday":"11.00"},"firstChildrenTax":{"sum":"100.00","today":"100","yesterday":"11.00"}},"time":1529404409}


10. ## 获取代理用户规则配置
### 路径：/api/proxy/getProxyConfig
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明, 数组
	max： 当前最大的比例
	min： 当前最小的比例
	max_number：总计 ，如果是-1，代表无限
	existCount：已用
	remainCount： 剩下

返回：
{"code":0,"message":"success","data":[{ "max": 50,"min": 46,"max_number": 15,"remainCount：": 10,"existCount": 5}],"time":1529404409}

11. ## (统计图）获取7天总流水、总税收
### 路径：/api/report/getSumStreamAndTax
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明,
	sumStream: 总流水
	sumTax: 总税收

返回：
{"code":0,"message":"success","data":{"sumStream":{"2018-06-19":"10000","2018-06-18":"10000","2018-06-17":"10000","2018-06-16":"10000","2018-06-15":"10000","2018-06-14":"10000","2018-06-13":"10000"},"sumTax":{"2018-06-19":"1000","2018-06-18":"1000","2018-06-17":"1000","2018-06-16":"1000","2018-06-15":"1000","2018-06-14":"1000","2018-06-13":"1000"}},"time":1529409265}


12. ## 获取代理用户银行卡列表
### 路径：/api/user/getUserBankList
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明,
	setName：设置的名称
		bankNum: 银行卡号
		bankName: 银行名称
		opener: 开户人
		bankChildName: 银行支行
		updateTime: 更新时间, 时间撮

返回：
{"code":0,"message":"success","data":{"vvv":{"bankNum":"123840505","bankName":"中国银行","opener":"bree","bankChildName":"bbzhi",updateTime:788494994}},"time":1529409265}



13. ## 新增用户银行卡
### 路径：/api/user/addUserBank
### 传入参数说明
	token：token码
	id：用户id的hash值
	cardno: 银行卡号
	bankNum: 银行名称
	opener: 开户人
	bankChildName: 银行支行
	setName：设置的名称

### 返回的data说明,

返回：
{"code":0,"message":"success","data":{},"time":1529409265}

14. ## 获取代理结构
### 路径：/api/proxy/getMyProxy
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明,
	text: 代理名称
		children: 下级代理，数组

返回：
{"code":0,"message":"success","data":{text:'刘德华',children:[{text:'刘德华的儿子',children:[{text:'孙子'}]}]},{text:'张学友',},{text:'郭富城'},"time":1529409265}


15. ## 获取代理每日的流水
### 路径：/api/proxy/getMyProxyDay
### 传入参数说明
	token：token码
	id：用户id的hash值
	searchId:查询代理id

### 返回的data说明,
	key: 时间搓
		total: 总额
		type： 趋势,up上升，down下降


返回：
{"code":0,"message":"success","data":{"1234445":{"total":"122",type:"up"}},"time":1529409265}


16. ## 获取代理某日的详细信息
### 路径：/api/proxy/getMyProxyDayDetail
### 传入参数说明
	token：token码
	id：用户id的hash值
	searchId:查询代理id
	searchTime:查询某天的时间搓
	index:第几个详细信息，默认第一个

### 返回的data说明,
	orderId: 流水订单
	playerNick: 玩家昵称
	playerBalance: 玩家余额
	steamBalance: 流水余额
	taxBlance: 税收余额
	moneyType： 金钱类型
	accountType: 账号类型
	gameName: 游戏名称
	createTime: 创建时间，时间搓
	createIp: 创建ip地址

返回：
{"code":0,"message":"success","data":{"orderId":"1234444","playerNick":"bree","playerBalance":"1.00","taxBlance":"0.00","moneyType":"type","accountType":"","gameName":"niuniu","createTime":123444,createIp:"1.0.0.1"},"time":1529409265}

17. ## 修改用户相关信息
### 路径：/api/user/modifyUserInfo
### 传入参数说明
	token：token码
	id：用户id的hash值
	1.）修改邮箱：{"type":"mail","mailUrl":"234@qq.com"}
    2.）修改登录密码：{"type":"loginPassword","oldPassword":"","newPassword":""}
    3.）修改支付密码：{"type":"payPassword","oldPassword":"","newPassword":""}
    4.）修改银行卡信息：{"type":"bindBankCard","bankNum":"","opener":"","bankName":"","bankChildName":""}

### 返回的data说明,
	

返回：
{"code":0,"message":"success","data":{},"time":1529409265}



17. ## 立即提现
### 路径：/api/user/popMoney
### 传入参数说明
	token：token码
	id：用户id的hash值
	popMoney:体现金额
	bankNum:银行账号

### 返回的data说明,
	

返回：
{"code":0,"message":"success","data":{},"time":1529409265}



18. ## 首页公告
### 路径：/api/user/notice
### 传入参数说明
	token：token码
	id：用户id的hash值
	pageCount:数量
	page:第几页

### 返回的data说明,
	title: 题目
	content: 内容

返回：
{"code":0,"message":"success","data":[{"createTime":12344,"content":"","title":""}],"time":1529409265}

19. ## 推广链接
### 路径：/api/user/getGeneralizeList
### 传入参数说明
	token：token码
	id：用户id的hash值
	pageCount:数量
	page:第几页

### 返回的data说明,

	title: 题目
	url: 链接


返回：
{"code":0,"message":"success","data":[{"url":"","title":""}],"time":1529409265}


20. ## 新增代理
### 路径：/api/user/addAgency
### 传入参数说明
	token：token码
	id：用户id的hash值
	addUsername: 用户名
	addPassword: 密码
	addRace：分成比例
	raceConfig：[
		{
			max:"", // 最大比例范围
			min:"", // 最小比例范围
			count:"", // 配置数量
		}
	]
### 返回的data说明,


返回：
{"code":0,"message":"success","data":{},"time":1529409265}

21. ## 个人信息
### 路径：/api/user/getMyMsg
### 传入参数说明
	token：token码
	id：用户id的hash值

### 返回的data说明,
	race ： 比例
	updateRaceTime：修改比率的 时间搓
	lastLoginTime：最后登陆的时间搓
	lastUpdatePWDTime：修改密码时间

返回：
{"code":0,"message":"success","data":{"race":"10","updateRaceTime":100002,"lastLoginTime":10000,"lastUpdatePWDTime":10000},"time":1529409265}


22. ## 团队报表
### 路径：/api/report/getTeamMsg
### 传入参数说明
	token：token码
	id：用户id的hash值
	pageCount:数量
	page:第几页
	searchAgencyName: 搜索代理名称
	searchDateBegin: 查找开始时间
	searchDateEnd: 查找结束时间

### 返回的data说明,
	teamTotalSteam: 团队总流水
	taxTotalpersonl： 个人税收收益
	list：[  代理信息
		{
			name： 代理名称
			teamTotalSteam: 团队总流水
			taxTotalpersonl： 个人税收收益
		}
	]

返回：
{"code":0,"message":"success","data":{"teamTotalSteam":"100.00","taxTotalpersonl":"100",list:[{name:'bree',"teamTotalSteam":"100","taxTotalpersonl":""}]},"time":1529409265}


22. ## 团队报表 -- 详细信息
### 路径：/api/report/getTeamDetailMsg
### 传入参数说明
	token：token码
	id：用户id的hash值

	agencyName: 代理名称

### 返回的data说明,
	teamTotalSteam: 团队总流水
	teamTotalTax: 团队税收收益
	taxTotalPersonal： 个人税收收益
	lossTotal: 亏损总额
	pushMoney： 总充值
	popMoney：总体现
	agency:{
		sum: 下级代理数量
		addTotal： 今日新增
	}
	player：{
		sum：玩家数量
		addTotal：今日新增
	}
	

返回：
{"code":0,"message":"success","data":{"teamTotalSteam":"100","taxTotalPersonal":"100","lossTotal":"100","pushMoney":"100","popMoney":"100","agency":{"sum":"100","addTotal":100},"player":{"sum":"100","addTotal":100}},"time":1529409265}

22. ## 日度报表
### 路径：/api/report/getDayMsg
### 传入参数说明
	token：token码
	id：用户id的hash值
	pageCount:数量
	page:第几页
	searchDateBegin: 查找开始时间
	searchDateEnd: 查找结束时间

### 返回的data说明,
	key: 时间搓, 
	{
		teamTotalSteam: 团队总流水
		taxTotalpersonl： 个人税收收益
	}
		
	

返回：
{"code":0,"message":"success","data":{"1234324":{"teamTotalSteam":"100","taxTotalpersonl":"100"}},"time":1529409265}


23. ## 日度报表 -- 详细信息
### 路径：/api/report/getDayDetailMsg
### 传入参数说明
	token：token码
	id：用户id的hash值

	agencyDay: 代理时间

### 返回的data说明,
	teamTotalSteam: 团队总流水
	teamTotalTax: 团队税收收益
	taxTotalPersonal： 个人税收收益
	lossTotal: 亏损总额
	pushMoney： 总充值
	popMoney：总体现
	agency:{
		sum: 下级代理数量
		addTotal： 今日新增
	}
	player：{
		sum：玩家数量
		addTotal：今日新增
	}
	


22. ## 玩家报表
### 路径：/api/report/getPlayerMsg
### 传入参数说明
	token：token码
	id：用户id的hash值
	pageCount:数量
	page:第几页
	searchDateBegin: 查找开始时间
	searchDateEnd: 查找结束时间

### 返回的data说明,

	teamPlayerTotal: 团队玩家
	playerSteam：玩家流水
	list：[  代理信息
		{
			name： 代理名称
			playerCount: 玩家数量
			teamSteam: 团队流水
		}
	]

返回：
{"code":0,"message":"success","data":{"teamPlayerTotal":"100","playerSteam":"100.00",list:[{"name":"bree","playerCount":"100","teamSteam":"100"}]},"time":1529409265}



16. ## 游戏记录 && 充值记录
### 路径：/api/proxy/getMyProxyDayDetail
### 传入参数说明
	token：token码
	id：用户id的hash值
	searchId:查询代理id
	searchTime:查询某天的时间搓
	index:第几个详细信息，默认第一个

### 返回的data说明,
	orderId: 流水订单
	playerId: 玩家id
	steam: 流水
	tax: 税
	gameName: 游戏名称
	roomId： 房间id
	createTime: 创建时间，时间搓

返回：
{"code":0,"message":"success","data":{"orderId":"1234444","playerNick":"bree","playerBlance":"1.00","taxBlance":"0.00","moneyType":"type","accountType":"","gameName":"niuniu","createTime":123444,createIp:"1.0.0.1"},"time":1529409265}
