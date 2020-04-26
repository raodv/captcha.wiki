## 2.2 后端接入
### 2.2.1 引入maven依赖
目前已上传maven仓库，源码已分享
```java
<dependency>
   <groupId>com.github.anji-plus</groupId>
   <artifactId>captcha</artifactId>
   <version>1.1.4</version>
</dependency>
```
### 2.2.2 启动类上添加相应注解
```java
@ComponentScan(basePackages = {
      "com.anji.captcha",
      "产品自身对应的包路径…"
})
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