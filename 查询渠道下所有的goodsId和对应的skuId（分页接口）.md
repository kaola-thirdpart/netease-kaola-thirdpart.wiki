1.  接口说明
2.  请求参数
3.  请求示例
4.  正常响应示例
5.  异常响应示例
6.  响应参数说明
7.  错误码说明
8.  FAQ

**接口说明：**  
渠道下所有商品id和对应的skuId查询，接口地址：queryAllGoodsIdAndSkuIdByPage

**请求参数：**    

参数名称     | 参数类型 | 是否必须 | 描述              |  备注
----        | ---     |----     | ----              |---- 
channelId   | String    | 是      | 渠道商ID	    |    
timestamp   | String  |	是      | 时间戳             |			
v	    | String  |	是	| Api版本	    |
sign_method | String  |	是	| 签名方法	    |
app_key     | String  |	是	| 考拉分发的appKey   |	
sign        | String  |	是      | 签名              |	
pageNum     | Integer |	否	| 默认为0  |	
pageSize    | Integer |	否      | 默认为10          |

**请求示例：**   
正常传入参数即可。

**正常响应示例：**   
<pre>
{“recCode”： 200，“recMeg” :“同步成功”， “goodsInfo” : [
      {"369498" : [                                                            -- goodsId
                   "369498-4ac07b52cf3a55e6a84a9e15c624b2da",                  -- skuId
                   "369498-3ac07b52cf3a55e6a84a9e15c624dcfr"                   -- skuId
                   ...
                  ]
      },
      {"5246"  : [                                                             -- goodsId
                  "5246-ecc4090b639c47f89b453980923afb8e",                     -- skuId
                  "5246-fcc4090b639c47f89b453980923afb8f"                      -- skuId
                   ...
                  ]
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
-102 |	渠道id不存在
-200 |	其它错误

**FAQ：**
