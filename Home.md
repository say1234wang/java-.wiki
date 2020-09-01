代理模式

代理模式是指，给目标对象提供一个代理对象，并由代理对象控制对目标对象的引用。简单来说，就是设置一个代理对象去完成真实对象的工作，类似于房东和中介的关系。

![代理模式详解](https://imgconvert.csdnimg.cn/aHR0cDovL3VwbG9hZC1pbWFnZXMuamlhbnNodS5pby91cGxvYWRfaW1hZ2VzLzk0NDM2NS0zZTRjYzJmOWMzNGE2NGNjLnBuZz9pbWFnZU1vZ3IyL2F1dG8tb3JpZW50L3N0cmlwJTdDaW1hZ2VWaWV3Mi8yL3cvMTI0MA)

## 1.代理模式分类

代理模式根据，代理的类是否事先写好，分为两类。
静态代理类：由程序员创建编译。在程序运行前，代理类的.class文件就已经存在了，通常静态代理只能代理一个类
动态代理类：在程序运行时，运用反射机制动态创建而成，动态代理是代理一个接口下的多个实现类。
动态代理是实现JDK里的InvocationHandler接口的invoke方法，但注意的是代理的是接口，也就是你的业务类必须要实现接口，通过Proxy里的newProxyInstance得到代理对象。

## 2、静态代理
静态代理中，代理类和真实角色都需要继承同一个接口，然后通过在代理类中注入真实角色，达到调用的目的

角色分析：

*抽象角色：一般会使用接口或者抽象类来解决

*真实角色：被代理的角色

*代理角色：代理真实角色，代理真实角色后，我们一般会做一些附属操作

*客户：访问代理对象的人



代理模式的优点：

1、公共业务交给代理角色，实现了业务的分工

2、公共业务扩展的时候，方便管理

缺点：

一个真实角色就会有一个代理角色，代码量翻倍


## 3、动态代理
1.动态代理和静态代理的角色是一样的，不同的是，动态代理的代码是自动生成的
2.动态代理分为两大类，基于接口的动态代理和基于类的动态代理。
> 基于接口-----JDK动态代理（使用较多）
> 基于类----cglib库

3.在动态代理中，代理类需要继承 InvocationHandler 接口，它处理代理实例上的方法调用并返回结果。
其中这个接口里的方法定义是一个反射函数

public Object invoke(Object proxy, Method method, Object[] args)throws Throwable;
> 第一个参数表示代理对象的引用
> 第二个参数表示调用代理实例里的方法，用于代理类调用接口函数时使用。
> 第三个参数表示调用args一个对象数组，其中包含在代理实例的方法调用中传递的参数的值；即方法中包含的参数

4.关于Proxy类
java.lang.reflect包中有三个类，其中Method、Constructor分别用于描述类的方法和构造器，

    public class Proxy {
    private static final WeakCache<ClassLoader, Class<?>[], Class<?>>
        proxyClassCache = new WeakCache<>(new KeyFactory(), new ProxyClassFactory());
 
 
    protected InvocationHandler h;
 
    // 参数为InvocationHandler的构造方法
    protected Proxy(InvocationHandler h) {
        Objects.requireNonNull(h);
        this.h = h;
    }
    
    // 获取代理类
    public static Class<?> getProxyClass(ClassLoader loader, Class<?>... interfaces){
        final Class<?>[] intfs = interfaces.clone();
        return getProxyClass0(loader, intfs);
    }
    
    // 获取代理类，newProxyInstance 和 getProxyClass都要调用
    private static Class<?> getProxyClass0(ClassLoader loader, Class<?>... interfaces) {
		// 调用ProxyClassFactory 的apply, 并返回一个代理类
    	return proxyClassCache.get(loader, interfaces);
	}
    
    // 直接获取代理对象
    public static Object newProxyInstance(ClassLoader loader,
            Class<?>[] interfaces,
            InvocationHandler h)
    {
        Class<?> cl = getProxyClass0(loader, intfs);
        final Constructor<?> cons = cl.getConstructor(constructorParams);
        // 利用自定义的InvocationHandler 新建一个实例
        return cons.newInstance(new Object[]{h});
    }



5.关于代理模式的模板

    public class Interfaceproxy implements InvocationHandler {
    private Interface interface;//生成接口对象

    //为了一会注入代理的真实角色
    public void setInterface(Interface interface) {
        this.interface = interface;
    }

    //得到真实的代理类
    //里面的三个参数分别是，这个类的类加载器，接口，以及这个实体代理类
    public Object getProxy()
    {
        return Proxy.newProxyInstance(this.getClass().getClassLoader(),interface.getClass().getInterfaces(),this);
        //newProxyInstance 返回得到接口代理的实体类，即真实代理类，

    }

    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {

        //通过method可以得到调用方法的名字
        log(method.getName());//这里log是一个已经声明的函数

        Object result = method.invoke(interface,args);
        return result;
    }


## 4、反射

1. Class类
  1. 在java中，除了int等基本数据类型，其他的类型全都是class，而class是由JVM在执行过程中动态加载的。JVM在第一次读取到一种class类型时，将其加载进内存。
每加载一种class，JVM就为其创建一个Class类型的实例，并关联起来。这里的Class类型是一个名叫Class的class，它只能由JVM创建。
  由于JVM为每个加载的class创建了对应的Class实例，并在实例中保存了该class的所有信息，通过获取了某个Class实例，我们就可以获取到该实例对应的class的所有信息。
  这种通过Class实例获取class信息的方法称为反射（Reflection）。

  2. 关于获取class信息的三种方法：
  * 通过实例获取
    Person person = new Person();
    Class c1 = person.getClass();

  * 通过forname获得
    Class c2 = Class.forname("包名.类名");

  * 通过类名.class获得
    Class c3 = Person.class;

  3. JVM在执行Java程序的时候，并不是一次性把所有用到的class全部加载到内存，而是第一次需要用到class时才加载。

2. 访问字段

  1. 如何通过Class实例获取字段信息。Class类提供了以下几个方法来获取字段：
> Field getField(name)：根据字段名获取某个public的field（包括父类）

> Field getDeclaredField(name)：根据字段名获取当前类的某个field（不包括父类）

> Field[] getFields()：获取所有public的field（包括父类）

> Field[] getDeclaredFields()：获取当前类的所有field（不包括父类）

  2. 利用反射拿到字段的一个Field实例，其中个Field对象包含了一个字段的所有信息：

> getName()：返回字段名称，例如，"name"；

> getType()：返回字段类型，也是一个Class实例，例如，String.class；

> getModifiers()：返回字段的修饰符，它是一个int，不同的bit表示不同的含义。

3. 调用方法
  
  1. 通过Class实例获取所有Method信息。Class类提供了以下几个方法来获取Method：

> Method getMethod(name, Class...)：获取某个public的Method（包括父类）

> Method getDeclaredMethod(name, Class...)：获取当前类的某个Method（不包括父类）,此时可以获取private等method

> Method[] getMethods()：获取所有public的Method（包括父类）

> Method[] getDeclaredMethods()：获取当前类的所有Method（不包括父类）
  
  2. 通过反射，对获得的Method对象进行调用
  例如：
    public class Main {
       public static void main(String[] args) throws Exception {
          // String对象:
          String s = "Hello world";
          // 获取String substring(int)方法，参数为int:
          Method m = String.class.getMethod("substring", int.class);
          // 在s对象上调用该方法并获取结果:
          String r = (String) m.invoke(s, 6);
          // 打印调用结果:
          System.out.println(r);
      }
  }

这里调用了getMethod获取substring函数，并通过反射调用在s字符串上。
值得注意的是，若反射调用的方法是非public类，则需要添加一个 method.setAccessible(true)，之后再调用，其中method是通过getMethod()
函数获取的方法。
 


