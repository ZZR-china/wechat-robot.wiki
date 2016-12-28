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
  "statusCode": 200,
  "msg": "success",
  "count": 0,
  "data": {
    "work_info": {
      "date": "2016-12-19",
      "startTime": "2016-12-19T03:29:39.883Z"
    },
    "order_list": [
      {
        "_id": "2016121482118239",
        "people_number": 2,
        "format_time": "2016-12-19",
        "actual_payment": 595,
        "pay": 0,
        "desk_number": [
          4
        ]
      },
      {
        "_id": "2016121482118378",
        "people_number": 2,
        "format_time": "2016-12-19",
        "actual_payment": 2816,
        "pay": 0,
        "desk_number": [
          2
        ]
      },
      {
        "_id": "2016121482118590",
        "people_number": 2,
        "format_time": "2016-12-19",
        "actual_payment": 993,
        "pay": 0,
        "desk_number": [
          2
        ]
      },
      {
        "_id": "2016121482120517",
        "people_number": 2,
        "format_time": "2016-12-19",
        "actual_payment": 991,
        "pay": 0,
        "desk_number": [
          2
        ]
      }
    ],
    "order_count": 4,
    "people_number": 8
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