Welcome to the javaweb wiki!<br/>
1. 用户权限系统<br/>
   采用开源shiro框架进行鉴权和授权。<br/>
   登录/登出： SecurityUtils.login()和SecurityUtils.logout()。<br/>
   // TODO: 登录登出时，session、cookies的设置<br/>
   用户注册，自己实现注册页面和注册的controller，调用鉴权的相同加密算法计算加密password存储值，写入数据库。<br/>

2. 国际化：
   2.1
   只需要在springmvc的配置文件中加上国际化的配置就可以了
   <bean id="messageSource" class="org.springframework.context.support.ReloadableResourceBundleMessageSource">
        <property name="basenames">
            <ref bean="resourcelist"/>
        </property>
        <property name="useCodeAsDefaultMessage" value="true"/>
        <property name="defaultEncoding" value="UTF-8"/>
        <property name="cacheSeconds" value="3"/>
    </bean>
    <util:list id="resourcelist">
        <value>classpath:/i18n/messages</value>
    </util:list>
    <mvc:interceptors>
        <bean class="org.springframework.web.servlet.i18n.LocaleChangeInterceptor"/>
    </mvc:interceptors>
    <bean id="localeResolver" class="org.springframework.web.servlet.i18n.SessionLocaleResolver"/>
   在Velocity的模板中使用#springMessage('code')来获取对应的国际化字符串。
   2.2 国际化资源文件
       在配置中的resourcelist中指定的value是个前缀，国际化的管理工具去找资源时，会以这个前缀，加上"_",再加上语言名去寻找文件。
       如上例中是classpath:/i18n/messages， 假如是以中文访问，则语言名为zh_CN，则会到类路径下去寻找/i18n/messages_zh_CN.properties的文件，如果没找到，会去找/i18n/messages_zh_CN.xml。（先properties后xml）

3. 文件上传：
   3.1 在spring配置文件中添加multipartResolver：
   <bean id="multipartResolver" class="org.springframework.web.multipart.commons.CommonsMultipartResolver">
        <property name="defaultEncoding" value="UTF-8"/>
        <property name="maxUploadSize" value="102400000"/>
    </bean>
    3.2 代码中
        @RequestMapping(value = "/uploadImage", method = RequestMethod.POST)
    @ResponseBody
    public Map<String, String> uploadImage(@RequestParam("imageFile")MultipartFile file, HttpServletRequest request,
                              HttpServletResponse response, HttpSession session) {
        Map<String, String> result = new HashMap<String, String>();
        if (file != null) {
            String fileName = file.getOriginalFilename();
            File storedFile = new File("C:\\Users\\cmcc\\Documents\\personal\\dingchangbao\\javaweb\\src\\main\\webapp\\WEB-INF\\image\\" + fileName);
            try {
                file.transferTo(storedFile);
            } catch (Exception e) {
                result.put("code", "0");
                result.put("msg", "server error");
                return result;
            }

            result.put("code", "1");
            result.put("file", fileName);
            return result;
        }

        result.put("code", "0");
        result.put("msg", "no file uploaded");
        return result;
    }
    
    3.3 前端页面
        function ajaxFileUpload() {
            var formData = new FormData($( "#uploadForm" )[0]);
            var fileInfo = $("#btnFile").val();

            jQuery.ajax({
                url: '/file/uploadImage',
                data: formData,
                async: false,
                cache: false,
                contentType: false,
                processData: false,
                contentType: false,
                dataType: 'json',
                type: 'POST',
                success: function(data) {
                    if (data.code=='0') {
                        alert(data.msg);
                    } else  {
                        $("#resultImg").attr('src','/image/'+data.file);
                        $("#result").show();
                        alert("上传成功!");
                    }
                }
            });
        }

4. 自定义错误页面
   web.xml中定义
   <error-page>
        <error-code>404</error-code>
        <location>/404.html</location>
    </error-page>

   注意： location后面跟的是url，是重定向的地址，所以还要在contoller中实现一个url为/404.html的controller。
  
5. 图片下载
   设置contentType image/jpeg，这样浏览器就只展示，而不是下载了
   @PathVariable 需要加上正则表达式，才能够将文件名中的其他字符获取出来，否则springmvc会将特殊字符后面的字符截断
   @RequestMapping(value = "/getImage/{filename:[a-zA-Z0-9_\\\\.]+}", method = RequestMethod.GET)
    public void getImage(@PathVariable("filename")String fileName, HttpServletResponse response) 