http://www.jboss.org/ejb3/docs


## META-INF/persistence.xml



## ejb-jar.xml 


if you want to configure lifecycle methods for your interceptors with xml, you will need to do this in the 
interceptor section of ejb-jar.xml

## META-INF/jboss-services.xml


## META-INF/jboss.xml

You can use the @EJB annotation to inject EJB references and @Resource to access datasources.


## META-INF/application.xml

When a EJB packaged in a jar file is deployed as part of an EAR, the default jndi-name for the business-
remote interface will be of the form EARName/BeanName/remote. Similarly the local business-remote will have 
the default jndi-name of the form EARName/BeanName/local. 



