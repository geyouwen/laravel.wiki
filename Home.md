# C端API接口

## 用户接口

| 接口名 | 说明 | 备注 |
| ------------ | ------------- | ------------- | ------------ |
| [banner图片](http://git.corp.com/PHPer/FPH-API/wikis/client_v1.0_advert#banner%E5%9B%BE%E7%89%87) | banner图片 |
| [带有URL链接的banner](| [banner图片](http://git.corp.com/PHPer/FPH-API/wikis/client_v1.0_advert#banner%E5%9B%BE%E7%89%87) | banner图片 |) | banner 带有链接图片 |

***

### banner图片

***

#### 接口调用请求说明

```
http请求方式：POST

http://capi.fangpinhui.com/banner

```

**传入参数说明**

| 参数 | 类型 | 是否必须 | 说明 | 备注 |
| ------------ | ------------- | ------------- | ------------- | ------------ |
| token | String  | 是 | 密钥 |  |

**返回数据**

##### 数据示例

+ 正确

```
{
    "code": 10000,
    "msg": "ok",
    "data": {
        "banner": [
            "http://static.chenli.dev.fangpinhui.com/bannerimg/20150717/1.jpg",
            "http://static.chenli.dev.fangpinhui.com/bannerimg/20150717/2.jpg",
            "http://static.chenli.dev.fangpinhui.com/bannerimg/20150717/3.jpg"
        ]
    }

```

## 带有URL链接的banner

#### 接口调用请求说明

```
http请求方式：POST

http://capi.fangpinhui.com/banner/touch

```

**传入参数说明**

| 参数 | 类型 | 是否必须 | 说明 | 备注 |
| ------------ | ------------- | ------------- | ------------- | ------------ |
| token | String  | 是 | 密钥 |  |

**返回数据**

##### 数据示例

+ 正确

```
{
    "code": 10000,
    "msg": "ok",
    "data": {
        "banner": [
            {
                "img": "http://static.develop.corp.com/bannerimg/20150908/lufei.jpg",
                "url": "http://new.develop.corp.com/banner/touch?type=1"
            },
            {
                "img": "http://static.develop.corp.com/bannerimg/20150908/kanjia.jpg",
                "url": "http://new.develop.corp.com/banner/touch?type=2"
            }
        ]
    }
}

```

###### 参数说明

| 参数 | 类型 | 说明 | 备注 |
| ------------ | ------------- | ------------- | ------------ |
| img | String  | 图片  |  |
| url | String  | 链接地址  |   |

**错误**

```
{
	"code":10001,
	"msg":"invalid token"
}

```




















