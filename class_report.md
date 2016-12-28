# class report module

1.获取默认日结的列表

>GET http://test.foowala.com/pos/reports/class/list

###请求参数

| 参数名    |  请求范围| 说明 |
| :-------- | --------:| :--: |
| null  | null |  null   |

#### 返回结果
1)成功
```javascript

{
  "status": 1,
  "errorcode": 200,
  "msg": "success",
  "count": 0,
  "data": {
     "work_info": {
      "date": "2016-12-19",
      "startTime": "2016-12-19T03:29:39.883Z"
    },
    "orders": [
      {
        "_id": "2016121482118239",
        "actual_payment": 595,
        "desk_number": [
          4
        ]
      },
      {
        "_id": "2016121482118378",
        "actual_payment": 2816,
        "desk_number": [
          2
        ]
      },
      {
        "_id": "2016121482118590",
        "actual_payment": 993,
        "desk_number": [
          2
        ]
      },
      {
        "_id": "2016121482120517",
        "actual_payment": 991,
        "desk_number": [
          2
        ]
      }
    ]
  }
}

```
2)失败
```javascript
{
  "status": 0,
  "errorcode": 500,
  "msg": "fail",
  "count": 0
}
```