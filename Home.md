Welcome to the javaweb wiki!<br/>
1. 用户权限系统<br/>
   采用开源shiro框架进行鉴权和授权。<br/>
   登录/登出： SecurityUtils.login()和SecurityUtils.logout()。<br/>
   // TODO: 登录登出时，session、cookies的设置<br/>
   用户注册，自己实现注册页面和注册的controller，调用鉴权的相同加密算法计算加密password存储值，写入数据库。<br/>

2. 国际化：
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
