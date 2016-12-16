
**简要描述：蜜蜂发送数据对接给用户信息表** 

- 蜜蜂对接用户信息接口

**请求URL：** 
- ` http://biphp.jucaicat.net/api/bee_user_info/post `

**请求方式：**
- POST 

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|token    |是  |string | 令牌  md5('秘钥' . '生成令牌的时间戳') 秘钥='JUCAICAT'|
|timestamp|是  |int |生成令牌的时间戳|
|data|是  |array |要发送的数据|


**data数据结构：** 


```php 
  [
    0 => [
      'bee_user_id' => 1, // int|蜜蜂用户ID
      'user_code' => '30000000000000000000000000036132', // string|闪电猫用户编码
      'full_name' => '张三', // string|full_name
      'tel' => '1234567890', // string|手机号
      'id_card_no' => '370503198807250913', // string|身份证号
      'taobao' => 1, // int|淘宝
      'telcos' => 1, // int|运营商
      'credit_card' => 1, // int|邮箱上传
      'user_info' => 1, // int|用户基本信息
      'id_card' => 1, // int|身份证上传
      'order_no' => 21337, // int|订单号
      'rule_status' => 1, // int|是否通过蜜蜂规则 
      'created_time' => 21312312, // int|创建时间
      'email_is_have_data' => 1, // int|邮箱是否有账单
      'first_status' => 2, // int|初审状态,数字 需要协商
      'order_status' => 2, //int|终审状态
      'is_valid' => 1, // int|资料是否过期
      'rule_list' => '无账单记录,无淘宝记录,无运营商记录,欺诈', // string|规则列表，（英文逗号分隔各个规则）
      'audit_time' => 1212233334, // int|核审时间
      'request_time' => 234234324, // int|最后申请时间
    ]
  ]

  
```

**请求示例**

```php
  [
    'token' => 'ADFEREAFAEAEREAAFEREAREAFREAREARE',
    'timestamp' => 1232434234324,
    'data' => [
      0 => [
        'bee_user_id' => 1,
        'user_code' => '30000000000000000000000000036132',
        'full_name' => '张三',
        'tel' => '1234567890',
        'id_card_no' => '370503198807250913',
        'taobao' => 1,
        'telcos' => 1,
        'credit_card' => 1,
        'user_info' => 1,
        'id_card' => 1,
        'order_no' => 21337,
        'rule_status' => 1,
        'created_time' => 21312312,
        'email_is_have_data' => 1,
        'first_status' => 2,
        'order_status' => 2,
        'is_valid' => 1,
        'rule_list' => '无账单记录,无淘宝记录,无运营商记录,欺诈',
        'audit_time' => 1212233334,
        'request_time' => 234234324,
      ],
      1 => [
          ...
      ],
      ...
    ]
  ]

```





 **返回示例**

``` 
  {
    "error_code": 0,
    "message" : "success",
  }
  
  {
    "error_code": 1,
    "message" : "fail",
  }

```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|error_code |int   |0:成功，1：失败 |
|message |string   |返回消息 |

 **备注** 

- 有问题请联系