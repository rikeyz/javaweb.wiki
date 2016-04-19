当前版本用户只有简单的用户名密码，并且密码是以明文存储。<br/>
需求：<br/>
1.增加用户邮件信息，密码改为更安全的方式，增加salt。_已完成_<br/>
2.shiro的SecurityUtils.getSubject().getPricinpal()获取的内容很单一，只有一个用户名。**由JdbcRealm决定的，当前使用的还是shiro自带的jdbcRealm，下一步改造realm，自定义一个实现。**将用户更多的信息存入进去，包括用户id，在用户登录状态基模板中，加入用户详细信息的链接。_已完成_<br/>
3.将shiro的session迁移出来，实现自定义的session，将session存储在redis等缓存中。<br/>
