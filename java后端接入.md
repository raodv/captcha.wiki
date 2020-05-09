### SpringBoot项目
示例：service\springboot。引入jar，已上传至maven中央仓库。
```java
<dependency>
   <groupId>com.github.anji-plus</groupId>
   <artifactId>captcha</artifactId>
   <version>1.1.5</version>
</dependency>
```
修改application.properties，自定义底图和水印，启动后前端就可以请求接口了。
```properties
spring.redis.host=127.0.0.1
....

#滑动验证，底图路径，不配置将使用默认图片
#captcha.captchaOriginalPath.jigsaw=/app/product/dist/captchabg
#滑动验证，底图路径，不配置将使用默认图片
#captcha.captchaOriginalPath.pic-click=/app/product/dist/captchabg

#右下角水印
captcha.water.mark=\u81ea\u5b9a\u4e49\u6c34\u5370
#水印字体(宋体)
captcha.water.font=\u5b8b\u4f53
#汉字字体(隶书)
captcha.font.type=\u96b6\u4e66
#校验滑动拼图偏移量(默认5)
captcha.slip.offset=5
```


### 2.2.3 二次校验接口
登录为例，用户在提交表单到产品应用后台，会携带一个验证码相关的参数。产品应用会在登录接口login中将该参数传给集成jar包中相关接口做二次校验。
接口地址：https://****/captcha/verify
### 2.2.4 请求方式
HTTP POST, 接口仅支持POST请求, 且仅接受 application/json 编码的参数
### 2.2.5 请求参数
| 参数  |  类型 | 必填  |  备注 |
| ------------ | ------------ | ------------ | ------------ |
| captchaVerification  | String  |  Y | 验证数据，aes加密，数据在前端success函数回调参数中获取  |


### 2.2.6 响应参数
| 参数  |  类型 | 必填  |  备注 |
| ------------ | ------------ | ------------ | ------------ |
| repCode  | String  | Y  | 异常代号  |
| success  | Boolean  |  Y | 成功或者失败  |
| error  | Boolean  | Y  | 接口报错  |
| repMsg  | String  | Y  | 错误信息  |


### 2.2.7 异常代号

| error  |  说明 |
| ------------ | ------------ |
|  0000 |  无异常，代表成功 |
| 9999  | 服务器内部异常  |
|  0011 | 参数不能为空  |
| 6110  | 验证码已失效，请重新获取  |
| 6111  | 验证失败  |
| 6112  | 获取验证码失败,请联系管理员  |