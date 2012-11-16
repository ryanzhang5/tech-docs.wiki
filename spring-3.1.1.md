## xml validation
[validating with xml schema](http://docs.oracle.com/javaee/1.4/tutorial/doc/JAXPDOM8.html)

The noNamespaceSchemaLocation attribute references an XML Schema document that does not have a target namespace.

`<xsi:noNamespaceSchemaLocation="anyURI" >`

Attributes

anyURI

The location of a schema that contains unqualified (a schema without a namespace) schema constructs.

Remarks
An XML Schema is not required to have a namespace. To specify the location for an XML Schema that does not have a target namespace, use the noNamespaceSchemaLocation attribute. The XML Schema referenced in this attribute cannot have a target namespace. Because this attribute does not take a list of URLs, you can only specify one schema location.

According to the World Wide Web Consortium (W3C) XML Schema Recommendation, XML instance documents can have both xsi:schemaLocation and xsi:noNamespaceSchemaLocation attributes specified.

Example
The following example shows the use of the xsi:noNamespaceSchemaLocation attribute on an instance document that contains unqualified elements.

```<person xmlns:xsi= "http://www.w3.org/2001/XMLSchema-instance"
   xsi:noNamespaceSchemaLocation="http://adventure-works.com/schemas/person.xsd">
   <name>John</name>
   <height>59</height>
</person>
```











## Logging
Logging it is the only mandatory external dependency

To make Log4j work ,all you need to do is put commons-logging.jar and log4j.jar on the classpath, and provide 

it with a configuration file (log4j.properties or log4j.xml)

## AOP
_**note:**_
Due to the proxy-based nature of Spring's AOP framework, protected methods are by
definition not intercepted, neither for JDK proxies (where this isn't applicable) nor for CGLIB
proxies (where this is technically possible but not recommendable for AOP purposes). As a
consequence, any given pointcut will be matched against public methods only!
If your interception needs include protected/private methods or even constructors, consider
the use of Spring-driven native AspectJ weaving instead of Spring's proxy-based AOP
framework.

public class SimplePojo implements Pojo {

public void foo() {

// this next method invocation is a direct call on the 'this' reference

this.bar();

}

public void bar() {

// some logic...

}

}


public class Main {

public static void main(String[] args) {

ProxyFactory factory = new ProxyFactory(new SimplePojo());

factory.addInterface(Pojo.class);

factory.addAdvice(new RetryAdvice());

Pojo pojo = (Pojo) factory.getProxy();

// this is a method call on the proxy!

pojo.foo();

}

}

The key thing to understand here is that the client code inside the main(..) of the Main class has a

reference to the proxy. This means that method calls on that object reference will be calls on the proxy,

and as such the proxy will be able to delegate to all of the interceptors (advice) that are relevant to that

particular method call. However, once the call has finally reached the target object, the SimplePojo

reference in this case, any method calls that it may make on itself, such as this.bar() or this.foo(), are

 going to be invoked against the this reference, and not the proxy. This has important implications. It 

means that self-invocation is not going to result in the advice associated with a

method invocation getting a chance to execute.

[Aop Mechanism](https://github.com/ryanzhang5/multi-test/wiki/AOP-Mechanism)

##Pointcut Expressions
```
execution(modifiers-pattern? ret-type-pattern declaring-type-pattern? name-pattern(param-pattern) throws-pattern?)
```

All parts except the _**returning type pattern**_ , **_name pattern_**, and _**parameters pattern**_ are optional. 

The returning type pattern determines what the return type of the method must be in order for a join point to be matched. Most frequently you will use * as the returning type pattern, which matches any return type. A fully-qualified type name will match only when the method returns the given type. 

The name pattern matches the method name. You can use the * wildcard as all or part of a name pattern. 

The parameters pattern is slightly more complex: 

1. () matches a method that takes no parameters
2. (..) matches any number of parameters (zero or more). 
3. (*) matches a method taking one parameter of any type, (*,String) matches a method taking two
parameters, the first can be of any type, the second must be a String.


1) the execution of any public method:
```
execution(public * *(..))
```
2) the execution of any method with a name beginning with "set":
```
execution(* set*(..))
```
3) the execution of any method defined by the AccountService interface:
```
execution(* com.xyz.service.AccountService.*(..))
```
4) the execution of any method defined in the service package:
```
execution(* com.xyz.service.*.*(..))
```
5) the execution of any method defined in the service package or a sub-package:
```
execution(* com.xyz.service..*.*(..))
```

##Access to the current JoinPoint
Any advice method may declare as its first parameter, a parameter of type _**org.aspectj.lang.JoinPoint**_

_**around advice**_ is required to declare a first parameter of type _**ProceedingJoinPoint**_, which is a subclass of JoinPoint.


## Advisor

An advisor is like a small self-contained aspect that has a single piece
of advice._** The advice itself is represented by a bean, and must implement one of the advice interfaces**_
_**described in the section called "Advice types in Spring"**_. For example, it can be used with a MethodInterceptor, BeforeAdvice or ThrowsAdvice.

```
<bean id="helloWorldAdvice" class="coreservlets.helloworld.HelloWorldAdvice" />

	<aop:config>
		<aop:pointcut id="customerQueryPointcut" expression="target(coreservlets.CustomerQuery)" />
		<aop:advisor advice-ref="helloWorldAdvice" pointcut-ref="customerQueryPointcut" />
	</aop:config>

```

##Advice types in Spring

1.Interception around advice

```
public interface MethodInterceptor extends Interceptor {
Object invoke(MethodInvocation invocation) throws Throwable;
}

public class DebugInterceptor implements MethodInterceptor {
public Object invoke(MethodInvocation invocation) throws Throwable {
System.out.println("Before: invocation=[" + invocation + "]");
Object rval = invocation.proceed();
System.out.println("Invocation returned");
return rval;
}
}
```

2.Before advice
```
public interface MethodBeforeAdvice extends BeforeAdvice {
void before(Method m, Object[] args, Object target) throws Throwable;
}
```
3.After Returning advice
```
public interface AfterReturningAdvice extends Advice {
void afterReturning(Object returnValue, Method m, Object[] args, Object target)
throws Throwable;
}

```

## Propagation

REQUIRED(TransactionDefinition.PROPAGATION_REQUIRED)

        ---------Support a current transaction, create a new one if none exists.
SUPPORTS(TransactionDefinition.PROPAGATION_SUPPORTS)

        ---------Support a current transaction, execute non-transactionally if none exists.
MANDATORY(TransactionDefinition.PROPAGATION_MANDATORY)
      
        --------Support a current transaction, throw an exception if none exists.

REQUIRES_NEW(TransactionDefinition.PROPAGATION_REQUIRES_NEW)

        ------Create a new transaction, suspend the current transaction if one exists.
NOT_SUPPORTED(TransactionDefinition.PROPAGATION_NOT_SUPPORTED)

         ----- Execute non-transactionally, suspend the current transaction if one exists.
NEVER(TransactionDefinition.PROPAGATION_NEVER)

          ---------- Execute non-transactionally, throw an exception if a transaction exists.
NESTED(TransactionDefinition.PROPAGATION_NESTED)

	  --------------Execute within a nested transaction if a current transaction exists,
	
	

	
	
	
	
	
	
	
	