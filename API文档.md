Welcome to the 1906open wiki!
## 获取access_token  请求方式:GET
**1. 接收appid和secret**  

**2. 判断参数是否存在,根据接收到的appid从数据库查询一条,判断参数是否有误**  

**3. 为用户生成access_token**  

**4. $appid . $secret . 当前时间戳time() . 随机数mt_rand . 随机生成的一个实数random()**  

**5. 然后将access_token存入redis中,并设置过期时间**  



