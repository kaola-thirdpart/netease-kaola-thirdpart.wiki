

**渠道商的技术对接流程：**  
1. 先申请测试和正式环境的api对接参数如：Appkey、AppSecret、测试环境地址等。
   [查看详情](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/API%E8%B0%83%E7%94%A8%E6%96%B9%E6%B3%95)     
2. 获取商品ID列表，查询自己渠道下所有的商品skuid[（接口详情）](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E6%89%80%E6%9C%89%E5%95%86%E5%93%81SkuID%E6%9F%A5%E8%AF%A2)      
3. 根据每个skuid来查询商品信息 [（接口详情）](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E5%8D%95%E4%B8%AA%E5%95%86%E5%93%81%E8%AF%A6%E6%83%85%E6%9F%A5%E8%AF%A2)       
4. 将获取到商品信息，存入渠道商自己的数据库。        
3. 订单确认接口，也就是正式下单前预览一下订单的情况，这是非必须的使用的接口。  
4. 代下单代支付接口完成下单整个流程  
5. 使用查询订单状态接口查看各订单情况  





[**版本修改记录**](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/%E7%89%88%E6%9C%AC%E5%8E%86%E5%8F%B2)

[**1.api调用方法**](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/wiki/API%E8%B0%83%E7%94%A8%E6%96%B9%E6%B3%95)