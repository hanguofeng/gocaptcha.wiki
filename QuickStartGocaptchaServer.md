# Gocaptcha自带服务说明

## 地址

https://github.com/hanguofeng/gocaptcha/tree/master/samples/gocaptcha-server

## 编译方式

```
go get github.com/hanguofeng/gocaptcha/samples/gocaptcha-server
```

## 运行方式

```
cd $GOPATH/bin
./gocaptcha-server -c gocaptcha.conf
```

## 配置文件解释

[配置说明文档](/Config)

## 接口

### /getkey 获取一个验证码key

$HOST/getkey?callback=cb

#### 参数
callback 可选 jsonp可用的回调函数名

#### 返回

```
{
    "error_no": 0,
    "error_msg": "",
    "key": "69617779656e367a6a77697237746a6b"
}
```

### /showimage 展现验证码图片

$HOST/showimage?key=6d6b76636b326a367a78336e76786267

#### 参数
key 必选 getkey中获取的key

#### 返回

image/png格式的二进制

### /verify 验证用户输入

$HOST/verify?callback=cb&key=6d6b76636b326a367a78336e76786267&code=mkvc

#### 参数
callback 可选 jsonp可用的回调函数名
key 必选 getkey中获取的key
code 必选 用户输入的验证码

#### 返回

```
{
"error_no": 0,
"error_msg": "",
"key": "6d6b76636b326a367a78336e76786267"
}
```

如输入错误，error_no不为0，error_msg为错误原因

*每个key在verify后失效，无论是否验证正确*

## 安全说明和建议

建议gocaptcha服务部署在nginx后，并通过nginx来控制访问权限

仅有showimage接口需要对公网开放，其他接口仅应允许内网访问

## 生产环境性能建议

建议gocaptcha服务在生产环境中使用时，使用memcache的store模式，原因有二：
* 此时gocaptcha服务是无状态模块，可任意伸缩，只要配置中store/server一节配置的memcache服务ip一样即可
* 性能更好，使用buildin模式的存储在并发高时会产生GC问题