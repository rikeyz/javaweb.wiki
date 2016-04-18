Welcome to the javaweb wiki!<br/>
1. 用户权限系统<br/>
   采用开源shiro框架进行鉴权和授权。<br/>
   登录/登出： SecurityUtils.login()和SecurityUtils.logout()。<br/>
   // TODO: 登录登出时，session、cookies的设置<br/>
   用户注册，自己实现注册页面和注册的controller，调用鉴权的相同加密算法计算加密password存储值，写入数据库。<br/>