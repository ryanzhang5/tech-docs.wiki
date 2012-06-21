MethodInvocation          MethodInterceptor                       MethodBeforeAdvice                    

    |                            |                                     |
    |                            |                                     | 
Object proceed() ----->Object invoke(MethodInvocation) --->before(method,args,target)   
   
    |                            |                                     |
    |                            |                                     |
    |                            |                                     |
    |                            |                                     |          
     <----------------methodInvocation.proceed()
    |                            |                                     |
    |                            |                                     |
MethodInvocation maintains a list of MethodInterceptor, in method proceed it will call first 

MethodInterceptor's invoke method with itself as parameter,MethodInterceptor which has an advice like 

MethodBeforeAdvice,AfterReturningAdvice as it's field will call before method, after that, it will call 

MethodInvocation's processed method, which will in turn to call next MethodInterceptor!!








