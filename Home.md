
### 温馨提示：请仔细阅读相关接口规范
**渠道商的技术对接流程：**  <br>   
1. 先申请测试和正式环境的api对接参数如：sourceid（channelid）、Appkey、AppSecret、测试环境地址等。
   [查看详情](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/API%E8%B0%83%E7%94%A8%E6%96%B9%E6%B3%95)     
2. 同步商品： <pre>
   a) 获取商品skuid列表，查询自己渠道下所有的商品skuid列表。[（接口详情）](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E6%89%80%E6%9C%89%E5%95%86%E5%93%81SkuID%E6%9F%A5%E8%AF%A2
注：此接口会返回所有类型的商品，测试环境，要选取大贸商品，即商品详情查询接口里面，importType值为3，代表大贸商品)      
   b). 根据每个skuid来查询该sku信息。 [（单个sku查询接口详情）](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E5%8D%95%E4%B8%AA%E5%95%86%E5%93%81%E8%AF%A6%E6%83%85%E6%9F%A5%E8%AF%A2) [(批量sku查询接口详情)](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E5%95%86%E5%93%81%E8%AF%A6%E6%83%85%E6%89%B9%E9%87%8F%E6%9F%A5%E8%AF%A2)      
   c). 将获取到sku信息，存入渠道商自己的数据库。    </pre>    
3. 订单确认接口，正式下单前预览一下订单的情况，主要包括拆单的信息（详见接口返回）<br>
   下单前渠道商需要进行拆单操作，只能使用拆出的小订单来做同步操作。[（接口详情）](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E8%AE%A2%E5%8D%95%E7%A1%AE%E8%AE%A4%EF%BC%88%E5%88%86%E9%94%802.0%EF%BC%89) 

   （如果对于该功能有疑问，请仔细分析返回的数据结构，packagelist内部是拆分后的各个小订单详情）    
4. 下单流程两种方案： <pre>
      a) 下单支付一次性完成[（接口详情）](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E4%BB%A3%E4%B8%8B%E5%8D%95%E4%BB%A3%E6%94%AF%E4%BB%98%EF%BC%88%E5%88%86%E9%94%802.0%EF%BC%89)  <br>
      b) 先调用下单接口（锁定库存），再调用支付接口完成支付，中间间隔时间自行决定，<br>不超过20min即可,否则可能会以关单处理，释放库存。[(下单接口)](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E4%B8%8B%E5%8D%95%E6%8E%A5%E5%8F%A3(%E5%88%86%E9%94%802.0))[(支付接口)](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3)   </pre>  
5. 使用查询订单状态接口查看订单情况，如是否支付成功，是否发货等信息。[（接口详情）](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E6%9F%A5%E8%AF%A2)  
6. 订单取消接口（作用：已支付成功订单需要关闭）[(接口详情)](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E5%8F%96%E6%B6%88%E8%AE%A2%E5%8D%95%E6%8E%A5%E5%8F%A3)  
7. 订单关闭接口（作用：下单成功未支付订单需要关闭）[(接口详情)](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E5%85%B3%E9%97%AD%E8%AE%A2%E5%8D%95%E6%8E%A5%E5%8F%A3)  
8. 售后流程走线下，具体联系相应对接业务负责人。（目前可根据查询订单售后信息接口，通过三方订单id直接查询订单中售后详情。）[(接口详情)](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/查询订单售后信息接口) 


#### 对接代码示例[查看](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/tree/master/test%E7%A4%BA%E4%BE%8B)

https://github.com/kaola-thirdpart/netease-kaola-thirdpart/blob/master/doc/pic/%E7%B3%BB%E7%BB%9F%E5%AF%B9%E6%8E%A5%E6%B5%81%E7%A8%8B.png 

![](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/blob/master/doc/pic/%E7%B3%BB%E7%BB%9F%E5%AF%B9%E6%8E%A5%E6%B5%81%E7%A8%8B.png) 

<br><br>   
**FAQ:**  [常见问题](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/FAQ)  
**分销2.0:** [订单确认（分销2.0）](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E8%AE%A2%E5%8D%95%E7%A1%AE%E8%AE%A4%EF%BC%88%E5%88%86%E9%94%802.0%EF%BC%89%E6%9C%AA%E4%B8%8A%E7%BA%BF) [代下单代支付（分销2.0）](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E4%BB%A3%E4%B8%8B%E5%8D%95%E4%BB%A3%E6%94%AF%E4%BB%98%EF%BC%88%E5%88%86%E9%94%802.0%EF%BC%89%E6%9C%AA%E4%B8%8A%E7%BA%BF)  



