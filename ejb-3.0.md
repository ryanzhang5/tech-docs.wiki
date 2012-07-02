http://www.jboss.org/ejb3/docs


## META-INF/persistence.xml

you might have multiple instances of persistence-unit defined in the same application, you typically need to explicitly tell the @PersistenceContext annotation which unit you want to inject. For instance, @PersistenceContext(name="myapp") injects the EntityManager from the persistence-unit named "myapp".
However, if you deploy your EAR application in its own scoped classloader and have only one persistence-unit defined in the whole application, you can omit the "name" on @PersistenceContext.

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


@Stateless
public class MyStatelessBean implements MyStatelessLocal, MyStatelessRemote {
    @PersistenceContext(unitName="myPC")
    private EntityManager mgr;

    @TransationAttribute(TransactionAttributeType.SUPPORTED)
    public void processObjects(List<Object> objs) {
        // this method just processes the data; no need for a transaction
        for(Object obj : objs) {
            this.process(obj);
        }
    }

    @TransationAttribute(TransactionAttributeType.REQUIRES_NEW)
    public void process(Object obj) {
        // do some work with obj that must be in the scope of a transaction

        this.mgr.merge(obj);
        // ...
        this.mgr.merge(obj);
        // ...
        this.mgr.flush();
    }
}

get TransactionRequiredException every time merge() is called.

--->TransactionAttributeTypes are only taken into consideration when crossing Bean boundaries. When calling methods within the same bean TransactionAttributeTypes have no effect, no matter what Types are put on the methods.