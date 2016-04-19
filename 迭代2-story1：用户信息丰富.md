当前版本用户只有简单的用户名密码，并且密码是以明文存储。<br/>
需求：<br/>
1.增加用户邮件信息，密码改为更安全的方式，增加salt。_已完成_<br/>
2.shiro的SecurityUtils.getSubject().getPricinpal()获取的内容很单一，只有一个用户名。**由JdbcRealm决定的，当前使用的还是shiro自带的jdbcRealm，下一步改造realm，自定义一个实现。**将用户更多的信息存入进去，包括用户id，在用户登录状态基模板中，加入用户详细信息的链接。_已完成_<br/>
3.将shiro的session迁移出来，实现自定义的session，将session存储在redis等缓存中。<br/>


## **方案**
1. 在用户注册的过程中生成salt，随机生成salt。利用salt跟密码，计算出加密后的密码，写入数据库。<br/>
2. 修改shiro的spring配置，将JdbcRealm改为自己实现的ShiroDbRealm，从用户数据库中读取出用户密码和salt。写入SimpleAuthenticationInfo中，同时将User对象也传递给它。密码CredentialsMatcher改为HashedCredentialsMatcher，该matcher自己会按照hash的方式来校验密码<br/>