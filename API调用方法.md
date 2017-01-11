1. 调用介绍
2. 调用流程
3. 调用URL
4. 系统参数
5. 签名Api使用说明

**权限申请：**
申请测试环境和正式环境内容，每个渠道商申请自己的Appkey和AppSecret。  
  <pre>
申请请注明是【测试环境】or【正式环境】
测试环境请提供收件邮箱至赵娟娟 hzzhaojuanjuan@corp.netease.com
如需正式环境请联系相关市场对接人，由对接人提出申请
技术申请人：赵娟娟 hzzhaojuanjuan@corp.netease.com
如果不在，可以联系：司徒诚颢 situchenghao@corp.netease.com  
</pre>
测试环境地址：（两个环境，当一个环境不能用的时候切换到另外一个，当两个都不能用的时候再给相关对接人反馈） 
 http://test1.thirdpart.kaolatest.netease.com/api/接口  
 http://inte.thirdpart.kaolatest.netease.com/api/接口  
线上环境地址：  
http://thirdpart.kaola.com/api/接口  
<pre>
测试环境有两个地址：
</pre>


**调用介绍：**

  开放平台（TOP）API 调用为HTTP 方式，开发者可以按一定格式拼装HTTP请求进行API 调用。

**调用流程：**

   只要用户按照规范拼装一个正确的URL，通过HTTP请求到考拉，就能够拿到用户自己需要的数据。调用原理示意图如下：

![](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/blob/master/doc/pic/call-api.png)


**调用URL：**

  调用入口即调用接口（API）的请求访问该地址。
其中正式环境对应考拉线上数据，沙箱则是对应沙箱数据，两者分开，相应的对应的AppKey、AppSecret 等参数也各自不同。沙箱环境测试使用沙箱环境的入口网关、AppKey、AppSecret及沙箱的测试账号等；正式环境测试则直接用正式环境的入口网关、AppKey、AppSecret及正式账号。   


**系统参数：**

  名称         | 类型    | 是否必须  | 描述 
  -----       | ------ | -------- | ---
 timestamp    | string |   Y	  |  时间戳，格式为yyyy-mm-dd HH:mm:ss，例如：2013-05-06 13:52:03。考拉API服务端允许客户端请求时间误差为6分钟。
 app_key      | string |   Y	  |  分配给应用的AppKey ，创建应用时可获得 
  v	      | string |   Y	  |  API协议版本，可选值:1.0。 
 sign	      | string |   Y	  |  对 API 调用参数（除sign外）进行 md5 加密获得。获取方法参考如下1.4.1 
 sign_method  |	string |   Y   	  |  参数的加密方法选择，可选值是：md5 

**签名Api使用说明：**

调用API 时需要对请求参数进行签名验证，TOP服务器也会对该请求参数进行验证是否合法的。方法如下：

1.	根据参数名称（除签名和图片）将所有请求参数按照字母先后顺序排序:key + value .... key + value例如：将foo=1,bar=2,baz=3 排序为bar=2,baz=3,foo=1，参数名和参数值链接后，得到拼装字符串bar2baz3foo1

2.	系统同时支持MD5加密方式:
md5：将secretKey 拼接到参数字符串头、尾进行md5加密后，再转化成大写，格式是：byte2hex(md5(secretKeykey1value1key2value2...secretKey))
注：hex为自定义方法，JAVA中MD5是对字节数组加密，加密结果是16字节，我们需要的是32位的大写字符串
  
考拉提供签名生成api，[API工具包](http://haitao.nos.netease.com/haitao-thirdpart-sdk-1.0.0.jar)  
调用APIUtil createSign(String secretKey, TreeMap<String, String> parameterMap)即可生成签名。

**签名参数：**  

名称         |	类型    | 描述	   |  
 -----       | ------    | -------- | 
secretKey    |	string	| 考拉提供的secretKey 
parameterMap |	TreeMap | url中的参数排序生成的treemap 

签名示例:  
SecretKey : 3cf1a3ed8**** 
parameterMap : {app_key=0dd1a2b****, sign_method=md5, timestamp=2015-05-21 20:35:03, v=1.0}
			
**签名返回值：**   
1）参数校验错误返回response code 403以及以下错误描述

错误描述 |	类型 |   描述
  -----       | ------ | -------- 
timestamp incorrect	| string   |	 timestamp参数不正确
app_key incorrect	| string   |	app_key参数不正确
v incorrect	        | string   |	v参数不正确
sign_method incorrect	| string   |	sign_method参数不正确
sign incorrect	        | string   |	sign参数不正确
channelId or source incorrect| string   |    渠道商ID与appkey不匹配

2）新增错误返回码response code 503以及以下错误描述

错误描述 |	类型 |   描述
  -----       | ------ | -------- 
Service unavailable	| string   |	 服务降级不可用


3）参数校验成功则返回接口查询结果

JAVA代码调用示例：
<pre>
  xxx的地方需要替换参数

  public static void main(String[] args) throws JSONException {
        String url = "http://xxx/api/queryAllGoodsId";
        HttpPost httpRequst = new HttpPost(url);// 创建HttpPost对象

        long time = System.currentTimeMillis();
        String source = "xxx";
        String sign_method = "md5";
        String appKey = "xxx";
        String appSecret = "xxxx";

        TreeMap<String, String> parameterMap = new TreeMap<String, String>();
        parameterMap.put("timestamp", new Timestamp(time).toString());
        parameterMap.put("v", "1.0");
        parameterMap.put("sign_method", sign_method);
        parameterMap.put("app_key", appKey);
        parameterMap.put("channelId", source);

        String sign = APIUtil.createSign(appSecret, parameterMap);
        List<NameValuePair> params = new ArrayList<NameValuePair>();
        params.add(new BasicNameValuePair("timestamp", new Timestamp(time).toString()));
        params.add(new BasicNameValuePair("v", "1.0"));
        params.add(new BasicNameValuePair("sign_method", sign_method));
        params.add(new BasicNameValuePair("app_key", appKey));
        params.add(new BasicNameValuePair("sign", sign));
        params.add(new BasicNameValuePair("channelId", source));

        try {
            httpRequst.setEntity(new UrlEncodedFormEntity(params, "UTF-8"));
            CloseableHttpClient httpclient = HttpClients.createDefault();
            CloseableHttpResponse httpResponse = httpclient.execute(httpRequst);
            System.out.println(httpResponse.getStatusLine().getStatusCode());
            HttpEntity httpEntity = httpResponse.getEntity();
            String result = EntityUtils.toString(httpEntity);// 取出应答字符串
            System.out.println("[Thirdpart CallAPIDemo][result] " + result);

        } catch (UnsupportedEncodingException e) {
            System.out.println("[Thirdpart Order][result] "+ e);
        } catch (ClientProtocolException e) {
            System.out.println("[[Thirdpart Order][result] "+ e);
        } catch (IOException e) {
            System.out.println("[[Thirdpart Order][result] "+ e);
        } catch (Exception e) {
            System.out.println("[[Thirdpart Order][result] "+ e);
        }
    }
</pre>

.NET代码调用示例：
<pre>
xxx的地方需要替换参数

//  通过skuId获取商品信息
public static GoodsInfo QueryGoodsInfoById(string id)
{
    try
    {
        var url = baseServiceUrl + "queryGoodsInfoById";
        Uri address = new Uri(url);
        // Create the web request  
        HttpWebRequest request = WebRequest.Create(address) as HttpWebRequest;
        request.Method = "POST";
        request.ContentType = "application/x-www-form-urlencoded";
        String queryType = "0";
        String timestamp = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss");

        StringBuilder data = new StringBuilder();
        data.Append("channelId=" + channelId);
        data.Append("&skuId=" + id);
        data.Append("&queryType=" + queryType);
        data.Append("&timestamp=" + timestamp);
        data.Append("&v=" + v);
        data.Append("&sign_method=" + sign_method);
        data.Append("&app_key=" + app_key);

        IDictionary<string, string> map = new Dictionary<string, string>();
        map.Add("channelId", channelId);
        map.Add("skuId", id);
        map.Add("queryType", queryType);
        map.Add("timestamp", timestamp);
        map.Add("v", v);
        map.Add("sign_method", sign_method);
        map.Add("app_key", app_key);
        string sign = getSignature(map, secretkey);
        data.Append("&sign=" + HttpUtility.UrlEncode(sign));
        byte[] byteData = UTF8Encoding.UTF8.GetBytes(data.ToString());
        request.ContentLength = byteData.Length;
        using (Stream postStream = request.GetRequestStream())
        {
            postStream.Write(byteData, 0, byteData.Length);
        }

        String strValue = ""; //strValue为http响应所返回的字符流
        HttpWebResponse response;
        try
        {
            //获得响应流
            response = (HttpWebResponse)request.GetResponse();
        }
        catch (WebException ex)
        {
            response = ex.Response as HttpWebResponse;
        }

        Stream s = response.GetResponseStream();
        StringBuilder str = new StringBuilder();
        if (response.StatusCode == HttpStatusCode.OK)
        {
            Encoding encode = System.Text.Encoding.GetEncoding("utf-8");
            StreamReader readStream = new StreamReader(s, encode);
            Char[] read = new Char[256];
            int count = readStream.Read(read, 0, 256);
            while (count > 0)
            {
                str.Append(new String(read, 0, count));
                count = readStream.Read(read, 0, 256);
            }
            s.Close();
            readStream.Close();
        }
        string json = str.ToString();
        var obj = JsonConvert.DeserializeObject<GoodsInfoById>(json);
        if (obj.recCode == 200)
            return obj.goodsInfo;
        else
            return null;
    }
    catch (Exception ex)
    {
        HC.BLL.ExceptionLog.Write(ex, null,null);
        return null;
    }
}	

// 根据参数和签名密钥回去签名值
// parameters:参数字典
// secret:签名密钥
// 返回签名值（16进制、大写）
public static string getSignature(IDictionary<string, string> parameters, string secret)
{
    // 先将参数以其参数名的字典序升序进行排序
    IDictionary<string, string> sortedParams = new SortedDictionary<string, string>(parameters);
    IEnumerator<KeyValuePair<string, string>> iterator = sortedParams.GetEnumerator();

    // 遍历排序后的字典，将所有参数按"key=value"格式拼接在一起
    StringBuilder basestring = new StringBuilder(secret);
    while (iterator.MoveNext())
    {
        string key = iterator.Current.Key;
        string value = iterator.Current.Value;
        //if (!string.IsNullOrEmpty(key) && !string.IsNullOrEmpty(value))
        if (!string.IsNullOrEmpty(key))
        {
            basestring.Append(key).Append(value);
        }
    }
    basestring.Append(secret);
    // 使用MD5对待签名串求签
    MD5 md5 = MD5.Create();
    byte[] bytes = md5.ComputeHash(Encoding.UTF8.GetBytes(basestring.ToString()));
    
    // 将MD5输出的二进制结果转换为小写的十六进制
    StringBuilder result = new StringBuilder();
    for (int i = 0; i &lt; bytes.Length; i++)
    {
        string hex = = bytes[i].ToString("x");
        if (hex.Length == 1)
        {
            result.Append("0");
        }
        result.Append(hex);
    }
    return result.ToString().ToUpper();
}


</pre>


PHP代码调用示例：
<pre>
class Demo {
       function stock_index(){
            $Api_list = $this->config->item('kaola’);
            $app_key = $Api_list['appkey'];
            $app_secret = $Api_list['appsecret'];
            $channel_id = $Api_list['channel_id'];
            $timestamp = (string)date('Y-m-d H:i:s', time());
            $header = [];
            $params = [
                'app_key' => $app_key,
                'channelId' => $channel_id,
                'sign_method' => 'md5',
                'timestamp' => $timestamp,
                'v' => '1.0',
                'skuId' => "1632507-e5a3cb9c992b1dcc125862aad0942800",
                'queryType' => 0
            ];

            //调用下面的方法按要求生成签名
            $params['sign'] = $this->getSignSort($app_secret, $params);
            $stockList = $this-> getCurl($header, $params);
            print_r($stockList);
            exit;
	}

	private function getSignSort($secret, $params) {
	    ksort($params);
	    $result = "";
            if (count($params)) {
	        foreach ($params as $key => $param) {
	            $result .= $key . $param;
	        }
	    }
	    return strtoupper(md5($secret . $result . $secret));
        }

	private function getCurl($header, $params) {
	    $params = http_build_query((array)$params); 
	    $ch = curl_init();
	    curl_setopt($ch, CURLOPT_URL, $uri);
	    curl_setopt($ch, CURLOPT_USERAGENT, 'Meilishuo Snake Connect'); 
	    curl_setopt($ch, CURLOPT_RETURNTRANSFER, TRUE);
	    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, FALSE); 
	    curl_setopt($ch, CURLOPT_FOLLOWLOCATION, 1);
	    curl_setopt($ch, CURLOPT_POST, TRUE); 
	    curl_setopt($ch, CURLOPT_POSTFIELDS, $params);
	    curl_setopt($ch, CURLOPT_TIMEOUT, 60);
	    $response = curl_exec($ch);
            $res = array(); 
	    $res['httpcode'] = curl_getinfo($ch, CURLINFO_HTTP_CODE); 
	    $res['content'] = json_decode($response, TRUE);
	    return $res;
	}
}


</pre>