# Known issues list

## GET 数据返回问题

### 跨域请求问题

#### 问题描述

​	由于存在跨域问题，获取的数据被浏览器拒绝

#### 解决方案

​	暂时通过注解解决

![image-20191102115038837](https://tva1.sinaimg.cn/large/006y8mN6gy1g8jjxlthyvj30hk0240su.jpg)



### 获取到的初始化数据并不是最新的

#### 问题描述：

​	现在初始化数据返回的是最旧的数据

#### 解决方案

![image-20191102114153825](https://tva1.sinaimg.cn/large/006y8mN6gy1g8jjojfhlgj30zl03waaq.jpg)



### 当数据库中存在的 Older 数据少于 Count 个时报错

#### 问题描述

​	请求较早数据时，若数据库存在 $0$ 个或 $1$ 个数据，而请求返回 $Count=5$ 个数据，前端报错：

​	![image-20191102114617178](https://tva1.sinaimg.cn/large/006y8mN6gy1g8jjt2i5qlj30ve05e3zw.jpg)

​	后端报错：

​	![image-20191102114722829](https://tva1.sinaimg.cn/large/006y8mN6gy1g8jju7m7jkj31ws049dhd.jpg)

### 解决方案

​	暂无