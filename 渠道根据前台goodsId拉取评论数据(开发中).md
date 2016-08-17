1.  接口说明
2.  请求参数
3.  请求示例
4.  正常响应示例
5.  异常响应示例
6.  响应参数说明
7.  错误码说明
8.  FAQ

**接口说明：**  
查询goodsId下面指定时间段内所有的评论信息；默认查询间隔不得大于三个月(90天)

**请求参数：**    

参数名称     | 参数类型 | 是否必须 | 描述         |  备注
----        | ---     |----     | ----         |---- 
goodsId     | String    | 是      | 商品前台ID   |
startTime   | Long    | 是      | 开始时间      |
endTime     | Long    | 是      | 结束时间      |  
timestamp   | String  |	是      | 时间戳        |			
v	    | String  |	是	| Api版本|
sign_method | String  |	是	| 签名方法	|
app_key     | String  |	是	| 考拉分发的appKey|	
sign        | String  |	是      | 签名           |	

**请求示例：**   
正常传入参数即可。

**正常响应示例：**   
<pre>
{“recCode”： 200，“recMeg” :“同步成功”， “commentInfo” : [
      {
         "name":"zhangsan",                                          ------用户昵称
         "comment":"很好",                                           ------评论内容
         "appendComment":"很好"                                      ------追评
      },
      {
         "name":"lisi",
         "comment":"很好",
         "appendComment":"很好"
      }
      ...
   ]
}  
</pre>

**异常响应示例：**
<pre>
{
   “recCode”： -200，
   “recMeg”:“查询失败”
}
</pre>

**响应参数说明：**  



**错误码说明：**

状态码 |	描述
----  | --- 
200  |	查询成功
-100 |	参数类型错误
-101 |	查询间隔时间超过三个月
-200 |	其它错误

**FAQ：**
