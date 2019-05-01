### **一、BeanFactory的基本类体系结构（接口为主）**：

![img](data:image/png;base64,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)

　　这是我画的BeanFactory基本的类体系结构，这里没有包括强大的ApplicationContext体系，ApplicationContext我准备放到下一篇再分析。

具体：

　　1、BeanFactory作为一个主接口不继承任何接口，暂且称为**一级接口**。

　　2、有3个子接口继承了它，进行功能上的增强。这3个子接口称为**二级接口**。

　　3、ConfigurableBeanFactory可以被称为**三级接口**，对二级接口HierarchicalBeanFactory进行了再次增强，它还继承了另一个外来的接口SingletonBeanRegistry

　　4、ConfigurableListableBeanFactory是一个更强大的接口，继承了上述的所有接口，无所不包，称为**四级接口**。

　　（这4级接口是BeanFactory的基本接口体系。继续，下面是继承关系的2个抽象类和2个实现类：）

　　5、AbstractBeanFactory作为一个抽象类，实现了三级接口ConfigurableBeanFactory大部分功能。

　　6、AbstractAutowireCapableBeanFactory同样是抽象类，继承自AbstractBeanFactory，并额外实现了二级接口AutowireCapableBeanFactory

　　7、DefaultListableBeanFactory继承自AbstractAutowireCapableBeanFactory，实现了最强大的四级接口ConfigurableListableBeanFactory，并实现了一个外来接口BeanDefinitionRegistry，它并非抽象类。

　　8、最后是最强大的XmlBeanFactory，继承自DefaultListableBeanFactory，重写了一些功能，使自己更强大。

总结：

　　BeanFactory的类体系结构看似繁杂混乱，实际上由上而下井井有条，非常容易理解。

 

### **二、IOC的始祖——BeanFactory**

　　来看一下BeanFactory的源码，这么牛逼哄哄的接口就不折叠了吧：

```java
package org.springframework.beans.factory;

public interface BeanFactory {

    /**
     * 用来引用一个实例，或把它和工厂产生的Bean区分开，就是说，如果一个FactoryBean的名字为a，那么，&a会得到那个Factory
     */
    String FACTORY_BEAN_PREFIX = "&";

    /*
     * 四个不同形式的getBean方法，获取实例
     */
    Object getBean(String name) throws BeansException;

    <T> T getBean(String name, Class<T> requiredType) throws BeansException;

    <T> T getBean(Class<T> requiredType) throws BeansException;

    Object getBean(String name, Object... args) throws BeansException;

    boolean containsBean(String name); // 是否存在

    boolean isSingleton(String name) throws NoSuchBeanDefinitionException;// 是否为单实例

    boolean isPrototype(String name) throws NoSuchBeanDefinitionException;// 是否为原型（多实例）

    boolean isTypeMatch(String name, Class<?> targetType)
            throws NoSuchBeanDefinitionException;// 名称、类型是否匹配

    Class<?> getType(String name) throws NoSuchBeanDefinitionException; // 获取类型

    String[] getAliases(String name);// 根据实例的名字获取实例的别名

}
```

 具体：

　　1、4个获取实例的方法。getBean的重载方法。

　　2、4个判断的方法。判断是否存在，是否为单例、原型，名称类型是否匹配。

　　3、1个获取类型的方法、一个获取别名的方法。根据名称获取类型、根据名称获取别名。一目了然！

总结：

　　这10个方法，很明显，这是一个典型的工厂模式的工厂接口。

 

### **三、可将Bean逐一列出的工厂——ListableBeanFactory**

源码：

```java
public interface ListableBeanFactory extends BeanFactory {

    boolean containsBeanDefinition(String beanName); // 对于给定的名字是否含有BeanDefinition

    int getBeanDefinitionCount(); // 返回工厂的BeanDefinition总数

    String[] getBeanDefinitionNames(); // 返回工厂中所有Bean的名字

    String[] getBeanNamesForType(Class<?> type); // 返回对于指定类型Bean（包括子类）的所有名字

    /*
     * 返回指定类型的名字 includeNonSingletons为false表示只取单例Bean，true则不是
     * allowEagerInit为true表示立刻加载，false表示延迟加载。 注意：FactoryBeans都是立刻加载的。
     */
    String[] getBeanNamesForType(Class<?> type, boolean includeNonSingletons,
            boolean allowEagerInit);

    <T> Map<String, T> getBeansOfType(Class<T> type) throws BeansException; // 根据类型（包括子类）返回指定Bean名和Bean的Map

    <T> Map<String, T> getBeansOfType(Class<T> type,
            boolean includeNonSingletons, boolean allowEagerInit)
            throws BeansException;

    Map<String, Object> getBeansWithAnnotation(
            Class<? extends Annotation> annotationType) throws BeansException; // 根据注解类型，查找所有有这个注解的Bean名和Bean的Map

    <A extends Annotation> A findAnnotationOnBean(String beanName,
            Class<A> annotationType);// 根据指定Bean名和注解类型查找指定的Bean

}
```



 

具体：

　　1、3个跟BeanDefinition有关的总体操作。包括BeanDefinition的总数、名字的集合、指定类型的名字的集合。

　　（这里指出，BeanDefinition是Spring中非常重要的一个类，每个BeanDefinition实例都包含一个类在Spring工厂中所有属性。）

　　2、2个getBeanNamesForType重载方法。根据指定类型（包括子类）获取其对应的所有Bean名字。

　　3、2个getBeansOfType重载方法。根据类型（包括子类）返回指定Bean名和Bean的Map。

　　4、2个跟注解查找有关的方法。根据注解类型，查找Bean名和Bean的Map。以及根据指定Bean名和注解类型查找指定的Bean。

总结：

　　正如这个工厂接口的名字所示，这个工厂接口最大的特点就是可以列出工厂可以生产的所有实例。当然，工厂并没有直接提供返回所有实例的方法，也没这个必要。它可以返回指定类型的所有的实例。而且你可以通过getBeanDefinitionNames()得到工厂所有bean的名字，然后根据这些名字得到所有的Bean。这个工厂接口扩展了BeanFactory的功能，作为上文指出的BeanFactory二级接口，有9个独有的方法，扩展了跟BeanDefinition的功能，提供了BeanDefinition、BeanName、注解有关的各种操作。它可以根据条件返回Bean的集合，这就是它名字的由来——ListableBeanFactory。

 

### **四、分层的Bean工厂——HierarchicalBeanFactory**

源码：

```java
public interface HierarchicalBeanFactory extends BeanFactory {

    BeanFactory getParentBeanFactory();    //  返回本Bean工厂的父工厂

    boolean containsLocalBean(String name);    //  本地工厂是否包含这个Bean

}
```



 具体：

　　1、第一个方法返回本Bean工厂的父工厂。这个方法实现了工厂的分层。

　　2、第二个方法判断本地工厂是否包含这个Bean（忽略其他所有父工厂）。这也是分层思想的体现。

总结：这个工厂接口非常简单，实现了Bean工厂的分层。这个工厂接口也是继承自BeanFacotory，也是一个二级接口，相对于父接口，它只扩展了一个重要的功能——工厂分层。

 

### **五、自动装配的Bean工厂——AutowireCapableBeanFactory**

源码：

```java
public interface AutowireCapableBeanFactory extends BeanFactory {

    int AUTOWIRE_NO = 0;   //  这个常量表明工厂没有自动装配的Bean

    int AUTOWIRE_BY_NAME = 1;  //表明根据名称自动装配

    int AUTOWIRE_BY_TYPE = 2;  //表明根据类型自动装配

    int AUTOWIRE_CONSTRUCTOR = 3;  //表明根据构造方法快速装配

    @Deprecated
    int AUTOWIRE_AUTODETECT = 4;   //表明通过Bean的class的内部来自动装配（有没翻译错...）Spring3.0被弃用。

    <T> T createBean(Class<T> beanClass) throws BeansException;    //  根据指定Class创建一个全新的Bean实例

    void autowireBean(Object existingBean) throws BeansException;  //  给定对象，根据注释、后处理器等，进行自动装配

    /*
     * 根据Bean名的BeanDefinition装配这个未加工的Object，执行回调和各种后处理器。
     */
    Object configureBean(Object existingBean, String beanName) throws BeansException;

    /*
     * 分解Bean在工厂中定义的这个指定的依赖descriptor
     */
    Object resolveDependency(DependencyDescriptor descriptor, String beanName) throws BeansException;

    /*
     * 根据给定的类型和指定的装配策略，创建一个新的Bean实例
     */
    Object createBean(Class<?> beanClass, int autowireMode, boolean dependencyCheck) throws BeansException;

    /*
     * 与上面类似，不过稍有不同。
     */
    Object autowire(Class<?> beanClass, int autowireMode, boolean dependencyCheck) throws BeansException;

    /*
     * 根据名称或类型自动装配
     */
    void autowireBeanProperties(Object existingBean, int autowireMode, boolean dependencyCheck)
            throws BeansException;

    /*
     * 也是自动装配
     */
    void applyBeanPropertyValues(Object existingBean, String beanName) throws BeansException;

    /*
     * 初始化一个Bean...
     */
    Object initializeBean(Object existingBean, String beanName) throws BeansException;

    /*
     * 初始化之前执行BeanPostProcessors
     */
    Object applyBeanPostProcessorsBeforeInitialization(Object existingBean, String beanName)
            throws BeansException;
    /*
     * 初始化之后执行BeanPostProcessors
     */
    Object applyBeanPostProcessorsAfterInitialization(Object existingBean, String beanName)
            throws BeansException;

    /*
     * 分解指定的依赖
     */
    Object resolveDependency(DependencyDescriptor descriptor, String beanName,
            Set<String> autowiredBeanNames, TypeConverter typeConverter) throws BeansException;

}
```



 具体：

　　1、总共5个静态不可变常量来指明装配策略，其中一个常量被Spring3.0废弃、一个常量表示没有自动装配，另外3个常量指明不同的装配策略——根据名称、根据类型、根据构造方法。

　　2、8个跟自动装配有关的方法，实在是繁杂，具体的意义我们研究类的时候再分辨吧。

　　3、2个执行BeanPostProcessors的方法。

　　4、2个分解指定依赖的方法

总结：这个工厂接口继承自BeanFacotory，它扩展了自动装配的功能，根据类定义BeanDefinition装配Bean、执行前、后处理器等。

 

### **六、复杂的配置Bean工厂——ConfigurableBeanFactory**

源码：

```java
public interface ConfigurableBeanFactory extends HierarchicalBeanFactory, SingletonBeanRegistry {

    String SCOPE_SINGLETON = "singleton";  //  单例

    String SCOPE_PROTOTYPE = "prototype";  //  原型

    /*
     * 搭配HierarchicalBeanFactory接口的getParentBeanFactory方法
     */
    void setParentBeanFactory(BeanFactory parentBeanFactory) throws IllegalStateException;

    /*
     * 设置、返回工厂的类加载器
     */
    void setBeanClassLoader(ClassLoader beanClassLoader);

    ClassLoader getBeanClassLoader();

    /*
     * 设置、返回一个临时的类加载器
     */
    void setTempClassLoader(ClassLoader tempClassLoader);

    ClassLoader getTempClassLoader();

    /*
     * 设置、是否缓存元数据，如果false，那么每次请求实例，都会从类加载器重新加载（热加载）

     */
    void setCacheBeanMetadata(boolean cacheBeanMetadata);
    
    boolean isCacheBeanMetadata();//是否缓存元数据

    /*
     * Bean表达式分解器
     */
    void setBeanExpressionResolver(BeanExpressionResolver resolver);
    
    BeanExpressionResolver getBeanExpressionResolver();

    /*
     * 设置、返回一个转换服务
     */
    void setConversionService(ConversionService conversionService);

    ConversionService getConversionService();

    /*
     * 设置属性编辑登记员...
     */
    void addPropertyEditorRegistrar(PropertyEditorRegistrar registrar);

    /*
     * 注册常用属性编辑器
     */
    void registerCustomEditor(Class<?> requiredType, Class<? extends PropertyEditor> propertyEditorClass);

    /*
     * 用工厂中注册的通用的编辑器初始化指定的属性编辑注册器
     */
    void copyRegisteredEditorsTo(PropertyEditorRegistry registry);

    /*
     * 设置、得到一个类型转换器
     */
    void setTypeConverter(TypeConverter typeConverter);

    TypeConverter getTypeConverter();

    /*
     * 增加一个嵌入式的StringValueResolver
     */
    void addEmbeddedValueResolver(StringValueResolver valueResolver);

    String resolveEmbeddedValue(String value);//分解指定的嵌入式的值

    void addBeanPostProcessor(BeanPostProcessor beanPostProcessor);//设置一个Bean后处理器

    int getBeanPostProcessorCount();//返回Bean后处理器的数量

    void registerScope(String scopeName, Scope scope);//注册范围

    String[] getRegisteredScopeNames();//返回注册的范围名

    Scope getRegisteredScope(String scopeName);//返回指定的范围

    AccessControlContext getAccessControlContext();//返回本工厂的一个安全访问上下文

    void copyConfigurationFrom(ConfigurableBeanFactory otherFactory);//从其他的工厂复制相关的所有配置

    /*
     * 给指定的Bean注册别名
     */
    void registerAlias(String beanName, String alias) throws BeanDefinitionStoreException;

    void resolveAliases(StringValueResolver valueResolver);//根据指定的StringValueResolver移除所有的别名

    /*
     * 返回指定Bean合并后的Bean定义
     */
    BeanDefinition getMergedBeanDefinition(String beanName) throws NoSuchBeanDefinitionException;

    boolean isFactoryBean(String name) throws NoSuchBeanDefinitionException;//判断指定Bean是否为一个工厂Bean

    void setCurrentlyInCreation(String beanName, boolean inCreation);//设置一个Bean是否正在创建

    boolean isCurrentlyInCreation(String beanName);//返回指定Bean是否已经成功创建

    void registerDependentBean(String beanName, String dependentBeanName);//注册一个依赖于指定bean的Bean

    String[] getDependentBeans(String beanName);//返回依赖于指定Bean的所欲Bean名

    String[] getDependenciesForBean(String beanName);//返回指定Bean依赖的所有Bean名

    void destroyBean(String beanName, Object beanInstance);//销毁指定的Bean

    void destroyScopedBean(String beanName);//销毁指定的范围Bean

    void destroySingletons();  //销毁所有的单例类

}
```



在具体介绍之前，先看一下接口SingletonBeanRegistry的源码：

```java
public interface SingletonBeanRegistry {

    void registerSingleton(String beanName, Object singletonObject); //在容器内注册一个单例类  
    
    Object getSingleton(String beanName);//返回给定名称对应的单例类

    boolean containsSingleton(String beanName);//给定名称是否对应单例类

    String[] getSingletonNames();//返回容器内所有单例类的名字

    int getSingletonCount();//返回容器内注册的单例类数量

}
```



 可以看到，SingletonBeanRegistry这个接口非常简单，5个方法，实现了单例类注册的功能。

ConfigurableBeanFactory同时继承了HierarchicalBeanFactory 和 SingletonBeanRegistry 这两个接口，即同时继承了分层和单例类注册的功能。

具体：

　　1、2个静态不可变常量分别代表单例类和原型类。

　　2、1个设置父工厂的方法，跟HierarchicalBeanFactory接口的getParentBeanFactory方法互补。

　　3、4个跟类加载器有关的方法：get/set工厂类加载器和get/set临时类加载器。

　　4、2个设置、是否缓存元数据的方法（热加载开关）。

　　5、11个处理Bean注册、加载等细节的方法，包括：Bean表达式分解器、转换服务、属性编辑登记员、属性编辑器、属性编辑注册器、类型转换器、嵌入式的字符串分解器

　　6、2个处理Bean后处理器的方法。

　　7、3个跟注册范围相关的方法。

　　8、1个返回安全访问上下文的方法、1个从其他的工厂复制相关的所有配置的方法。

　　9、2个跟Bean别名相关的方法、1个返回合并后的Bean定义的方法。

　　10、1个判断是否为工厂Bean的方法、2个跟当前Bean创建时机相关的方法。

　　11、3个跟Bean依赖相关的方法、3个销毁Bean相关的方法。

总结：这个巨大的工厂接口，继承自HierarchicalBeanFactory 和 SingletonBeanRegistry 这两个接口，并额外独有37个方法！！！（看的我都快疯了...）这37个方法包含了工厂创建、注册一个Bean的众多细节。这个工厂名为ConfigurableBeanFactory，真是名不虚传！统计一下此时的ConfigurableBeanFactory的方法数吧。自有的37个方法、HierarchicalBeanFactory的2个方法、SingletonBeanRegistry的5个方法、爷爷接口BeanFactory的10个方法，共有54个方法！虽然方法繁多，还算井井有条！

 

### **七、BeanFactory的集大成者——ConfigurableListableBeanFactory**

源码：　　

```java
public interface ConfigurableListableBeanFactory
        extends ListableBeanFactory, AutowireCapableBeanFactory, ConfigurableBeanFactory {

    void ignoreDependencyType(Class<?> type);//忽略自动装配的依赖类型

    void ignoreDependencyInterface(Class<?> ifc);//忽略自动装配的接口

    /*
     * 注册一个可分解的依赖
     */
    void registerResolvableDependency(Class<?> dependencyType, Object autowiredValue);

    /*
     * 判断指定的Bean是否有资格作为自动装配的候选者
     */
    boolean isAutowireCandidate(String beanName, DependencyDescriptor descriptor)
            throws NoSuchBeanDefinitionException;

    /*
     * 返回注册的Bean定义
     */
    BeanDefinition getBeanDefinition(String beanName) throws NoSuchBeanDefinitionException;

    void freezeConfiguration();//暂时冻结所有的Bean配置

    boolean isConfigurationFrozen();//判断本工厂配置是否被冻结

    void preInstantiateSingletons() throws BeansException;//使所有的非延迟加载的单例类都实例化。

}
```



 具体：

　　1、2个忽略自动装配的的方法。

　　2、1个注册一个可分解依赖的方法。

　　3、1个判断指定的Bean是否有资格作为自动装配的候选者的方法。

　　4、1个根据指定bean名，返回注册的Bean定义的方法。

　　5、2个冻结所有的Bean配置相关的方法。

　　6、1个使所有的非延迟加载的单例类都实例化的方法。

总结：工厂接口ConfigurableListableBeanFactory同时继承了3个接口，ListableBeanFactory、AutowireCapableBeanFactory 和 ConfigurableBeanFactory，扩展之后，加上自有的这8个方法，这个工厂接口总共有83个方法，实在是巨大到不行了。这个工厂接口的自有方法总体上只是对父类接口功能的补充，包含了BeanFactory体系目前的所有方法，可以说是接口的集大成者。

 

**8、额外的接口——BeanDefinitionRegistry**

这个接口基本用来操作定义在工厂内部的BeanDefinition的。我们先来看一下这个接口的父接口：

```java
public interface AliasRegistry {

    void registerAlias(String name, String alias);//对指定的名称注册别名

    void removeAlias(String alias);//从当前容器移除指定别名

    boolean isAlias(String beanName);//判断指定名称是否为别名

    String[] getAliases(String name);//返回指定名称的所有别名

}
```



 可以看到这4个方法都非常简单，都是用来操作别名的。

再来看一下BeanDefinitionRegistry的源码：

```java
public interface BeanDefinitionRegistry extends AliasRegistry {

    void registerBeanDefinition(String beanName, BeanDefinition beanDefinition)
            throws BeanDefinitionStoreException;//给定bean名称，注册一个新的bean定义

    /*
     * 根据指定Bean名移除对应的Bean定义
     */
    void removeBeanDefinition(String beanName) throws NoSuchBeanDefinitionException;

    /*
     * 根据指定bean名得到对应的Bean定义
     */
    BeanDefinition getBeanDefinition(String beanName) throws NoSuchBeanDefinitionException;

    /*
     * 查找，指定的Bean名是否包含Bean定义
     */
    boolean containsBeanDefinition(String beanName);

    String[] getBeanDefinitionNames();//返回本容器内所有注册的Bean定义名称

    int getBeanDefinitionCount();//返回本容器内注册的Bean定义数目

    boolean isBeanNameInUse(String beanName);//指定Bean名是否被注册过。

}
```

 这7个方法都是用来操作容器内的BeanDefinition的。