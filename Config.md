# 配置文件说明

```
[captcha]
#词典
word_dict=../../data/en_char
#验证码生成后到验证的有效期
life_time=5m
#刷新图片时是否更新验证码内容
change_text_on_refresh=true

[service]
#服务绑定端口
port=8089
#日志文件
logfile=logs/gocaptcha-server.log

[store]
#验证码内容的存储引擎，可选memcache/redis/buildin
engine=memcache
#engine=memcache/redis时的memcache/redis服务器地址，可添加多个
@servers=127.0.0.1:11211
@servers=127.0.0.1:11211
@servers=127.0.0.1:11211
@servers=127.0.0.1:11211
#engine=build时的内存回收策略
gc_probability=1
gc_divisor=100

[image]
#验证码图片宽度
width=120
#验证码图片高度
height=40
#验证码图片字号
font_size=24
#验证码图片的字体，支持多个
@font_files=../../data/zpix.ttf

[filter]
#开启的filter列表
@open_filter=ImageFilterNoiseLine
@open_filter=ImageFilterNoisePoint
@open_filter=ImageFilterStrike

[ImageFilterNoiseLine]
#干扰线配置
Num=10
[ImageFilterNoisePoint]
#噪点配置
Num=10
```