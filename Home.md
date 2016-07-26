## 文档说明
    - 版本：0.1
    - 更新说明：
        - 20160725-版本0.1:

##  1. 注册接口(获取token) ###
    - URL：http://211.149.229.223:1086/api/user/register
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>password</td><td>密码</td><td> N </td><td></td>
</tr>
<tr>
<td>password_repeat</td><td>重复输入密码</td><td> N </td><td></td>
</tr>
<tr>
<td>real_name</td><td>姓名</td><td> N </td><td></td>
</tr>
<tr>
<td>gender</td><td>性别</td><td> N </td><td></td>
</tr>
<tr>
<td>verify_code</td><td>短信验证码</td><td> N </td><td>通过发送短信接口获取</td>
</tr>
<tr>
<td>agree_terms</td><td>同意条款</td><td> N </td><td>值为1</td>
</tr>
</tbody>
</table>

### - URL样例
    http://121.40.76.214:1118/api/user/register

### - 参数格式
  {
      "phone": "18811881188", 
      "password": "123456", 
      "password_repeat": "123456", 
      "real_name": "奥巴马", 
      "gender": "1", 
      "verify_code": "8866", 
      "agree_terms": "1"
  }

### - 请求响应数据格式
{
  "success":1,
  "code":200,
  "msg":"\u6ce8\u518c\u5e76\u767b\u9646\u6210\u529f",
  "uid":"9",
  "real_name":"\u5965\u5df4\u9a6c",
  "phone":"18980891101",
  "gender":1,
  "session_token":
  "rabr7qm5vr7xyt6v08wr0vi7w"
}

##  2. 发送短信接口（目前是假发送，自己在返回结果里找） ###
    - URL：http://121.40.76.214:1118/api/user/sendVerfiyCode
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://121.40.76.214:1118/api/user/sendVerfiyCode

### - 参数格式
  {
      "phone": "18811881188"
  }

### - 请求响应数据格式
{
  "success":1,
  "code":"4361",
  "msg":"\u53d1\u9001\u6210\u529f"
}

##  3. 用户登陆(获取token) ###
    - URL：http://121.40.76.214:1118/api/user/login
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>password</td><td>密码</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://121.40.76.214:1118/api/user/login

### - 参数格式
  {
      "phone": "18811881188",
      "phone": "123456"
  }

### - 请求响应数据格式
{
  "success":1,
  "code":200,
  "msg":"\u767b\u9646\u6210\u529f",
  "uid":"9",
  "real_name":"\u5965\u5df4\u9a6c",
  "phone":"18980891101",
  "gender":"1",
  "session_token":"rabr7qm5vr7xyt6v08wr0vi7w"
}