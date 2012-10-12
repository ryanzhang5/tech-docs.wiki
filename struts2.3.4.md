 1)To integrate Struts 2 and Spring, get and include the **_struts2-spring-plugin-xxx.jar_** library into your project classpath.

2)web.xml

>    <filter>
> 	   <filter-name>struts2</filter-name>
> 	   <filter-class>
>             org.apache.struts2.dispatcher.ng.filter.StrutsPrepareAndExecuteFilter
>            </filter-class>
>      </filter>
>  
>     <filter-mapping>
> 	  <filter-name>struts2</filter-name>
> 	   <url-pattern>/*</url-pattern>
>      </filter-mapping>
>    
>     <listener>
>        <listener-class>
>          org.springframework.web.context.ContextLoaderListener
>        </listener-class>
>      </listener>


3)Register all the Spring’s Beans in the applicationContext.xml file, the Spring listener will locate this xml file automatically.

>     <bean id="userSpringAction" class="com.mkyong.user.action.UserSpringAction">
>  		<property name="userBo" ref="userBo" />	
>      </bean>

4)struts.xml

>      <package name="default" namespace="/" extends="struts-default">
>  
> 		<action name="userAction" class="com.mkyong.user.action.UserAction" >
> 			<result name="success">pages/user.jsp</result>
> 		</action>
>  
> 		<action name="userSpringAction" 
> 			class="userSpringAction" >
> 			<result name="success">pages/user.jsp</result>
> 		</action>
>  
>      </package>
 