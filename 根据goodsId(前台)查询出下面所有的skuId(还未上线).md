1.  接口说明
2.  请求参数
3.  请求示例
4.  正常响应示例
5.  异常响应示例
6.  响应参数说明
7.  错误码说明
8.  FAQ

**接口说明：**  
查询goodsId下面所有的skuId，接口地址：querySkuIdsByGoodsIds

**请求参数：**    

参数名称     | 参数类型 | 是否必须 | 描述              |  备注
----        | ---     |----     | ----              |---- 
goodsIds     | String    | 是      | 渠道商ID	    | 包含多个goodsId的json字符串   
timestamp   | String  |	是      | 时间戳             |			
v	    | String  |	是	| Api版本	    |
sign_method | String  |	是	| 签名方法	    |
app_key     | String  |	是	| 考拉分发的appKey   |	
sign        | String  |	是      | 签名              |	

**请求示例：**   
正常传入参数即可。

**正常响应示例：**   
<pre>
{“recCode”： 200，“recMeg” :“同步成功”， “goodsInfo” : [
      {
         "goodsId" : "1234"                                                    ------前台goodsId
         "skuIds"  : ["1234-23213123","1234-4564564566"...]                    ------skuId数组
      },
      {
         "goodsId" : "5678"
         "skuIds"  : ["5678-32442342","5678-6776876876"...]
      }
      ...
   ]
}  
</pre>

**异常响应示例：**
<pre>
{
   “recCode”： -200，
   “recMeg”:“同步失败”
}
</pre>

**响应参数说明：**  



**错误码说明：**

状态码 |	描述
----  | --- 
200  |	查询成功
-100 |	参数类型错误
-101 |	参数非法值
-200 |	其它错误

**FAQ：**
