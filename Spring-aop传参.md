把这几天对aop入参的心得记录一下，备查
抽了点时间简单分析了一下spring aop的入参
　　使用示例
```
                    /.......
                    public class SpringAopAdvice{
                             @Before("args(name,age,...)", argNames="name,age")
                              public void before(JoinPoint jp, String name, int age){
                               /.....................
                               }
                             @Before("args(name,age,...)")
                              public void before1(JoinPoint jp, int age, String name){
                               /.....................
                               }
                    }
                 
                ......
                 service(String name, int age){}
                  ....
                 main(){
                service("username", 25);
                 }
```
两个poincut都可以拦截到，根据java编译后的class，反射是无法获取到参数名的，而spring这个入参是乍实现，这个是正是去研究spring实现的源动力啦
下面是个人通过源码分析总结：
第一种： @Before("args(name,age,...)", argNames="name,age")，其实spring利用aspectj来处理，把args(name,age)与argNames=name,age做一个参数排序，
实现过程：把public void before(JoinPoint jp, String name, int age)方法里的通过反射获取入参class type, 记为aopType,把target对应方法的service(String name, int age)参数也能过反射获取，记为targetType
　　然后args(name,age)对应targetType排序，　argnames对应aopType排序，　argnames与args里定义的字符串值是做为这两个排序对应的桥（联接），所以这里定义时的时候，argname里的值必须与args里的对应（除了joinpoint等非入参参数），　根据这两个类型排序后，spring会把由
target里获取的实际入参列表args,根据排列，太aopType列表组装一个供切点方法调用的参数列表

当然spring会把jp这个classType过滤掉的，
　　
第二种： @Before("args(name,age,...)")
这个最神奇了，刚开始时一时搞不明白，这个参数排序是乍来的，就做了一个假设，不定义argnams时，就默认跟args里一值　，也就是说，argsName="name, age"; 也就是跟第一种一样了后来，但看看示例的public void before1(JoinPoint jp, int age, String name）这个切点如何拦截，所以，这个假设是不成立的

继续源码看了下，原来spring对于没有定义argnames的切点，利用org.springframework.asm.ClassReader
这个类的源码暂没有搞到，不过去另外一个asm doc文档里看了一下，这个类基本是加入class文件，然后进行类似对class文件的解析，然后简单看了下class文件，居然字节码里其实也还是可以获取到参数名字的

这个基本明朗了，当argnames=""时，通过解析字节码文件获取argsnames,然后作为排序对象，接下一就跟第一种一样了，所以这种实现，args里的字符串必须与实际参数一致，如name,age,而不能是n,a之类的

最后总结，无论从性能以及灵活度上讲，第一种肯定比较第二种好，第二种从性能上至少多出一个分析字节码的开销，第二种args里的名字基本是字死的，而第一种，只是要args与argsname对应即可

refered http://88caihui.blog.163.com/blog/static/4115038720099281627649/