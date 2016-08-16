# 东陆一卡通与贵州海誉数据对接文档说明
==================================

> #### 本接口基于【数据对接文档 v1.3】、【数据安全交互文档 v1.2】两份文档整理而成。

***

#### 添加修改用户
* 接口地址：http://ip:port/remote/addUserInfo.html
* 请求方式：http + json + post
* 接口说明：东陆一卡通添加新用户或修改用户时，向海誉通知新的用户数据。
* 接口传递参数：

| 序号	          | 字段名	        | 数据类型| 备注 |
| -------------|:-------------:| -----:|-----:|
|1|	 identifier 	| string        |	 用户编号
|2| 	name	       | string        | 	用户名称
|3| sex        | 	int           | 	性别 |0女  1男
|4| 	idCard     | 	string        | 	身份证号
|5| 	birthday   | 	string        | 	出生日期,格式：yyyy-MM-dd
|6| 	mobilePhone| 	string        | 	移动联系电话
|7| 	telephone  | 	string        | 	座机联系电话
|8| 	nation	int  | string        | 	民族(来源数据字典)
|9| 	livePlace  | 	string	        | 现居住地址
|10| 	address	   | string        |	户籍地址

* 东陆一卡通post请求json格式：
```javascript
{
    "head": {
        "username": "donglu",								//用户名
        "password": "donglu123456",    						//密码
        "sequenceid": "12345678123456781234567812345678"	//请求序列码
    },
    "body": {
        "total": 2,
        "rows": [
            {
                "identifier": "A1001",
                "name": "周为民",
                "sex": "男",
                "idCard": "421222198908150178",
                "birthday": "1989-05-15",
                "mobilePhone": "19888521145",
                "telephone": "0755-4226017",
                "nation": "汉族",
                "livePlace": "江苏省苏州市东三路一巷二号109室",
                "address": "江苏省苏州市"
            },
            {
                "identifier": "A1002",
                "name": "李小霞",
                "sex": "女",
                "idCard": "421222197801020145",
                "birthday": "1987-01-02",
                "mobilePhone": "19887244493",
                "telephone": "0755-4226018",
                "nation": "士家族",
                "livePlace": "湖北省宜昌市流塘路三巷11号101室",
                "address": "湖北省宜昌市"
            }
        ]
    }
}
```
* 海誉post返加json格式：
