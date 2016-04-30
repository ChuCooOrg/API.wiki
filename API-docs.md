## API 結構
- Base_url：https://richegg.top/


| Route One  | HTTP Verb| Description      |
| :--------- | :------- | :--------------- |
| /lists     | `POST`   | 驗證清單（cookie） |
| /tasks     | `GET`    | 取得所有的 Tasks   |
| /tasks     | `POST`   | 新增一個 Task     |
| /tasks/:id | `PATCH`  | 更新一個 Task     |
| /tasks/:id | `DELETE` | 刪除一個 Task     |

## POST /lists

驗證清單（cookie）

### Parameters
```javascript
{
  listName: (String)
}
```

### Responsive
- 201
```javascript
{
  tasks: [
    {
      id: (Number),
      text: (String), 
      isDone: (Boolean) 
    }, 
    { ... }
  ]
}
```


## GET /tasks

取得所有的 Tasks

### Parameters
```javascript
{

}
```

### Responsive
- 200
```javascript
{
  tasks: [
    {
      id: (Number),
      text: (String), 
      isDone: (Boolean) 
    }, 
    { ... }
  ]
}
```

- 401
```javascript
{
  message: (String)
}
```

- 404
```javascript
{
  message: (String)
}
```



## POST /tasks

新增一個 task

### Parameters
```javascript
{
  text: (String)
}
```

### Responsive
- 201
```javascript
{
  id: (Number),
  text: (String),
  isDone: (Boolean)
}
```

## PATCH /tasks/:id

更新一個 task

### Parameters
```javascript
{
  isDone: (Boolean)
}
```

### Responsive
- 200
```javascript
{
  id: (Number),
  text: (String),
  isDone: (Boolean)
}
```

- 404
```javascript
{
  message: (String)
}
```


## DELETE /tasks/:id

刪除一個 task

### Parameters
```javascript
{

}
```

### Responsive
- 200
```javascript
{
  
}
```

- 404
```javascript
{
  message: (String)
}
```