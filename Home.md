# DotBank API文档

- 本文档是 技术接入文档

# 数据签名

## 全局传入数据格式

- 每个接口的data不同， 其他的传入数据结构全局不变

```ruby
{
    timestamp: 123123123,
    randstr: '32位随机字符串',
    pid: '商户开户pid',
    data: RAS(加密的data数据),
    signature: 'MD5加密的字符串'
}
```

## 全局加密方式

```ruby
通过对 data 数据加密。
例如 data 原串：
data = {
  order_no: '1213123',
  amount: 990,
}
首先 通过 拼音排序
data = {
  amount: 990,
  order_no: '1213123'
}
然后转化成字符串
data_str = '{"amount":990,"order_no":"1213123"}'
然后base64
data_str = base64('{"amount":990,"order_no":"1213123"}') = "MjMxMlszMjFhc2Rhc2Rhc2RhczMy"
最后通过RSA加密 得到 base64 格式rsa密码. 注意 是 1024位 rsa, 所以加密的时候需要分段加密, 每段最字符长度117.
data = RAS(data_str) = "ab1231ab12313ab"
得到即将传入的数据
params = {
     timestamp: 123123123,
     randstr: '32位随机字符串',
     pid: '商户开户pid',
     data: 'ab1231ab12313ab'
 }
然后对这个进行签名
params转化为json
params_str = '{"timestamp":123123123,"randstr":"32位随机字符串","pid":"商户开户pid","data":"ab1231ab12313ab"}'
加入商户 private_key = 'cbda23432bca'
params_str = '{"timestamp":123123123,"randstr":"32位随机字符串","pid":"商户开户pid","data":"ab1231ab12313ab"}cbda23432bca'
最后得到
signature = MD5(params_str) = '123123123123123123'

至此， 传入的数据为
{
    timestamp: 123123123,
    randstr: "32位随机字符串",
    pid: "商户开户pid",
    data: "ab1231ab12313ab",
    signature: "123123123123123123"
}
```

# 支付

- 

## 扫码支付接口

### 请求URL
`POST /api/v1/payments/direct_pay`

### 传入的data参数
| name     |  是否必填| 描述
| ------------- |-------------|-------------|
| merchant_no   |  true   | 商户号
| order_no      |  true  | 订单号
| amount        |  true | 支付金额 注意:单位为分，即金额为 1 元时应该传 100
| pmt_tag       |  true | 支付类型, 支付宝:alipay
| callback_url  |  true | 回调url
| desc          |  false | 产品描述

### 返回数据

| name     |  是否必填| 描述
| ------------- |-------------|-------------|
| errcode    |  true   | 返回错误码，为 0 表示没有错误
| order_no |  true  | 平台订单号
| merchant_order_no        |  true | 商户订单号
| status       |  true | 订单状态 success 成功 fail 为失败 pending 处理中
| timestamp  |  true | 时间戳
| code_url      |  false | 二维码url

### 回调参数
- 成功请返回success

| name     |  是否必填| 描述
| ------------- |-------------|-------------|
| errcode    |  true   | 返回错误码，为 0 表示没有错误
| order_no |  true  | 平台订单号
| merchant_order_no        |  true | 商户订单号
| status       |  true | 订单状态 success 成功 fail 为失败
| timestamp  |  true | 时间戳
| amount  |  true | 金额
| code_url      |  false | 二维码url


## 银行网关支付接口


### 请求URL
`POST /api/v1/payments/bank_pay`

### 传入的data参数
| name     |  是否必填| 描述
| ------------- |-------------|-------------|
| merchant_no   |  true   | 商户号
| order_no      |  true  | 订单号
| amount        |  true | 支付金额 注意:单位为分，即金额为 1 元时应该传 100
| bank_code     |  true | 银行网关支付, 支持银行见最后
| callback_url  |  true | 回调url
| redirect_success_url  |  true | 支付成功跳转地址
| desc          |  false | 产品描述

### 返回数据

| name     |  是否必填| 描述
| ------------- |-------------|-------------|
| errcode    |  true   | 返回错误码，为 0 表示没有错误
| order_no |  true  | 平台订单号
| merchant_order_no        |  true | 商户订单号
| status       |  true | 订单状态 success 成功 fail 为失败 pending 处理中
| amount  |  true | 金额
| timestamp  |  true | 时间戳
| url |  false | 成功的话， 跳转url

### 回调参数
- 成功请返回success

| name     |  是否必填| 描述
| ------------- |-------------|-------------|
| errcode    |  true   | 返回错误码，为 0 表示没有错误
| order_no |  true  | 平台订单号
| merchant_order_no        |  true | 商户订单号
| status       |  true | 订单状态 success 成功 fail 为失败
| timestamp  |  true | 时间戳
| amount  |  true | 金额

## 余额代付接口

- 用商户的余额进行转账。

### 请求URL
`POST /api/v1/payments/withdraw`

### 传入的data参数
| name     |  是否必填| 描述
| ------------- |-------------|-------------|
| merchant_no   |  true   | 商户号
| order_no      |  true  | 订单号
| amount        |  true | 支付金额 注意:单位为分，即金额为 1 元时应该传 100
| callback_url  |  true | 回调url
| account_no       |  true | 收款账号
| account_name          |  true | 收款人姓名
| id_card_no          |  true | 身份证号
| receive_bank          |  false | 收款银行
| receive_branch_bank          |  false | 收款支行
| receive_branch_bank_code          |  false | 收款支行联行号
| desc          |  false | 产品描述
| phone          |  true | 收款人手机号(银行预留手机号)

### 返回数据

| name     |  是否必填| 描述
| ------------- |-------------|-------------|
| errcode    |  true   | 返回错误码，为 0 表示没有错误
| order_no |  true  | 平台订单号
| merchant_order_no        |  true | 商户订单号
| status       |  true | 订单状态 success 成功 fail 为失败 pending 处理中
| amount  |  true | 金额
| timestamp  |  true | 时间戳

### 回调参数
- 成功请返回success

| name     |  是否必填| 描述
| ------------- |-------------|-------------|
| errcode    |  true   | 返回错误码，为 0 表示没有错误
| order_no |  true  | 平台订单号
| merchant_order_no        |  true | 商户订单号
| status       |  true | 订单状态 success 成功 fail 为失败
| timestamp  |  true | 时间戳
| signature  |  false | 签名

# ERROR CODES
- 目的是为了 统一错误校验

## Http status 为 2XX
-  当返回参数code不是 0 的时候 进行错误处理。

> 返回参数
```ruby
{
    errcode: '-1',
    status: "403",
    errors: [
      {
        code: 'asdasd',
        kind: '',
        message: ''
      }
    ]
}
```
- code 码 ：

| code     |  描述
| ------------- |:-------------:|
| 0             |   正常返回
| 200500        |   普通错误信息返回
| 200401        |   参数校验等校验失败


## Http status 不为2XX的

- 参考http 标准

# 网关支付支持银行
'POST'       => '中国邮政储蓄银行'

'ICBC'       => '中国工商银行',

'ECITIC'     => '中信银行',

'CCB'        => '中国建设银行',

'BOC'        => '中国银行',

'ABC'        => '中国农业银行',

'CEB'        => '中国光大银行',

'CGB'        => '广发银行',

'HXB'        => '华夏银行',

'SHB'        => '上海银行',

'BOCO'       => '交通银行',

'CMBC'       => '中国民生银行',

'BCCB'       => '北京银行',

'NBB'        => '宁波银行',

'SPDB'       => '浦发银行',

'HZB'        => '杭州银行'
        
# 余额代付参考银行
中国建设银行	CCB

中国工商银行	ICBC

中国银行	BOC

中国农业银行	ABC

交通银行	BOCO

北京银行	BCCB

中国光大银行	CEB

兴业银行	CIB

中信银行	ECITIC

招商银行	CMB

中国民生银行	CMBC

广东发展银行	CGB

华夏银行	HXB

平安银行	PINGANBANK

中国邮政储蓄	PSBC

上海银行	SHB

上海浦东发展银行	SPDB

北京农商银行	BJRCB

宁波银行	NBB

南京银行	NJC

上海农商银行	SRCB


东亚银行	BEA

城市商业银行	CITYBANK

广州银行	GZCB

汉口银行	HKBCHINA

杭州银行	HCCB

晋城银行	SXJS

温州银行	WZCB

长沙银行	CSCB

浙江稠州商业银行	CZCB

广州农村商业银行	GNXS

农村商业银行	RCB

顺德农村商业银行	SDE

恒丰银行	EGBANK

浙商银行	CZB

农村合作银行	URCB

渤海银行	CBHB

徽商银行	HSBANK

村镇银行	COUNTYBANK

重庆三峡银行	CCQTGB

上海农村商业银行	SHRCB

城市信用合作社	UCC

湖南农村信用合作社	HNNXS

农村信用合作社	RCC

深圳农村商业银行	SNXS

尧都信用合作联社	YDXH

珠海市农村信用合作社	ZHNX

集友银行	CYB

渣打银行	SCB

深圳发展银行	SDB

台州银行	TZB

东莞农村商业银行	DRCB

东莞银行	DGCB

苏州银行	SZB

贵阳银行	GYB

杭州联合银行	HZUB

宁夏银行股份有限公司	NXB

廊坊银行	LFB

珠海农村商业银行	ZRCB

葫芦岛银行	LLDB

浙江泰隆商业银行	ZJTLCB

锦州银行	JZB