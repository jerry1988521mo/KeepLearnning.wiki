
https://blog.51cto.com/u_15437298/4689843

# 一、java基础
## 1. JVM
## 1.1 jvm组成
- 程序计数器  
    当前线程执行的字节码的行号指示器，记录当前线程执行到程序的那个位置，通过改变寄出去的值，可以选取下一条需要执行的字节码指令，该区域是私有的，且是唯一一个不会发生OOM的区域
- 虚拟机栈 
    描述java方法执行的内存模型。每个方法都会创建一个栈帧，每个方法从调用到完成都对应着虚拟机栈中的一个栈帧从入栈到出栈的过程，用于存储局部变量，操作数栈，动态链接，方法出口灯信息。该区域是线程私有的，生命周期和线程的生命周期一致。
- 本地方法栈
    本地方法栈和java虚拟机栈的功能类似，不同点是本地方法栈为native方法服务，而虚拟机栈是为java方法服务的，该区域也是线程私有的。
- java堆 
    用于java对象的存储，是占用内存最大的一块区域，可分为新生代和老年代。新生代又可以分为Edon区，From Survivor区和To Survivor区。新生代和老年代的比例是1:2，新生代中Edon：Survivor0:Survivor1= 8:1:1
    *扩展*：在hotSpot虚拟机中，对象在堆中分布分为三部分：对象头，实例数据，对齐填充。（如果是数组还会有数组长度）
    对象头：包括两部分数据：
    - 运行时数据：存储对象自身的运行数据，如哈希码，GC代年龄，锁状态，线程持有的锁，偏向线程ID
    - 类型指针：即对象指向它的类型数据的指针，虚拟机通过这个指针确定该对象是哪个类的实例。如果对象是数组，那对象头中还包括记录数据长度的一部分数据。
    这部分可参考：https://blog.csdn.net/qq_26000415/article/details/88061403
    ![](./images/1674957088919_image.png)
    实例数据：是对象真正存储的有效数据
    对齐填充：仅起占位符作用
- 方法区
    该区域被所有线程共享，用于存储已被虚拟机加载的类信息、常量、静态变量、即时编译后的代码等数据。同时方法区中有一个运行时常量池，用于存放静态编译产生的字面量和符号引用。该区域不需要连续的内存，可以动态扩展，动态扩展失败会抛出OOM异常，对该区域的垃圾回收的主要目标就是对常量池的回收和对类型的卸载，但一般比较难实现。
    方法区是JVM的一种规范，永久代和预案空间都是对其的一种实现方式。
## 1.2 垃圾回收
### 1.2.1 技术背景
### 1.2.2 哪些内存需要回收
    在JVM内存结构中，本地方法栈，虚拟机栈和程序计数器都是线程私有的，伴随着线程的创建分配内存，线程结束这部分内存就会被回收，这几部分的内存的分配和回收都具有确定性。而java堆和方法区不一样，这部分的内存分配是动态的，所以垃圾收集主要关注着两部分。
    在对java堆和方法区内存回收前需要判断哪些内存是可以回收的，这就需要判断对象是否存活。可以使用以下几种算法：
    - 引用计数算法 对象创建时配置一个变量，该变量的数值为1，每增加一个对象引用，该变量加1。
    - 可达性分析算法 从一个节点GC ROOT开始寻找对应的引用节点。GC Root对象包括以下几种： 
    1）虚拟机栈中的引用对象
    2）方法区中的静态属性引用的对象
    3）方法区中常量引用的对象
    4）本地方法栈中JNI引用的对象
    扩展：java中的引用了解多少
    1）强引用 new对象时产生的引用，只要强引用还在，垃圾收集器永远不会回收掉被引用的对象
    2）软引用 有用但不必须的对象，在发生内存溢出之前，会把这些对象列入下次回收的范围中，如果下次回收还没有足够内存，抛出内存溢出异常。
    3）弱引用 非必须的对象，下次触发垃圾回收必定被回收
    4）虚引用 一个对象是否有虚引用完全不会对其生存时间构成影响。它的作用是在这个对象被回收时收到一个系统通知。
    * 对象的两次标记 
        第一次标记：可达性分析后发现没有与GC Root相连的引用链，会被第一次标记
        第二次标记：在第一次标记后会进行一次筛选，筛选的条件是此对象是否有必要执行finalize()方法，在此方法执行前，会进行第二次标记，第二次标记成功后会被真正回收。
    * 方法区如何判断是否需要回收
    方法区主要回收的内容：废弃常量和无用的类。对于废弃常量可以采用可达性分析判断，对于无用的类，需要同时满足以下三个条件：
    1）该类的实例都被回收，即java堆上不存在该类的任何实例。
    2）加载该类的ClassLoader已经被回收,即该类的类加载器已被回收。
    3）该类的Class对象没有在任何地方被引用，无法在任何地方通过反射来访问该类的方法。
### 1.2.3 常用的垃圾收集算法
1. 标记-清除算法 从根集合进行扫描，对存活的对象进行标记，标记完毕再整体扫描，未标记的对象进行回收。在活跃对象较多的情况下极为高效，但是造成内存碎片。
2. 复制算法 将堆分为一个对象面和对个空闲面，当对象面满了时，基于copying算法的垃圾回收就从GC Root开始扫描活动的对象，并将活动的对象复制到空闲面，这样对象面就变成了空闲面，空闲面就变成对象面
3. 标记-整理算法 标记过程和标记-清除算法一致，在清除时，在回收不存活的对象占用的空间后，会将所有存活的对象忘左移动，并更新对应指针。时间成本高，但解决了内存碎片问题。
4. 分代收集算法
    分代收集算法是目前大部分JVM的垃圾收集器采用的算法。它的核心思想是根据对象存活的生命周期将内存划分为若干个不同的区域。一般情况下将堆区划分为老年代（Tenured Generation）和新生代（Young Generation），在堆区之外还有一个代就是永久代（Permanet Generation）。老年代的特点是每次垃圾收集时只有少量对象需要被回收，而新生代的特点是每次垃圾回收时都有大量的对象需要被回收，那么就可以根据不同代的特点采取最适合的收集算法。
    1）年轻代（Young Generation）的回收算法
    a) 所有新生成的对象首先都是放在年轻代的。年轻代的目标就是尽可能快速的收集掉那些生命周期短的对象。

    b) 新生代内存按照8:1:1的比例分为一个eden区和两个survivor(survivor0,survivor1)区。一个Eden区，两个 Survivor区(一般而言)。大部分对象在Eden区中生成。回收时先将eden区存活对象复制到一个survivor0区，然后清空eden区，当这个survivor0区也存放满了时，则将eden区和survivor0区存活对象复制到另一个survivor1区，然后清空eden和这个survivor0区，此时survivor0区是空的，然后将survivor0区和survivor1区交换，即保持survivor1区为空， 如此往复。

    c) 当survivor1区不足以存放 eden和survivor0的存活对象时，就将存活对象直接存放到老年代。若是老年代也满了就会触发一次Full GC，也就是新生代、老年代都进行回收。

    d) 新生代发生的GC也叫做Minor GC，MinorGC发生频率比较高(不一定等Eden区满了才触发)。

    2）年老代（Old Generation）的回收算法
    a) 在年轻代中经历了N次垃圾回收后仍然存活的对象，就会被放到年老代中。因此，可以认为年老代中存放的都是一些生命周期较长的对象。

    b) 内存比新生代也大很多(大概比例是1:2)，当老年代内存满时触发Major GC即Full GC，Full GC发生频率比较低，老年代对象存活时间比较长，存活率标记高。

    3）持久代（Permanent Generation）的回收算法
    用于存放静态文件，如Java类、方法等。持久代对垃圾回收没有显著影响，但是有些应用可能动态生成或者调用一些class，例如Hibernate 等，在这种时候需要设置一个比较大的持久代空间来存放这些运行过程中新增的类。持久代也称方法区。
### 1.2.4 常用的垃圾收集器及比较
![](./images/image.png)
- Serial收集器（复制算法）新生代单线程收集器
- Serial Old(标记-整理算法) 老年代单线程收集器
- ParNew(停止-复制算法) 新生代收集器，可以认为是Serial的收集器的多线程版本
- Parallel Scavenge收集器(停止-复制算法) 并行收集器，追求高吞吐量，高效CPU效率 
- Parallel Old Parallel Scavenage的老年代版本
- CMS(Concurrent Mark Sweep)收集器（标记-清除）
- CMS与G1对比：
    CMS对cpu资源非常敏感
    CMS无法处理浮动垃圾（CMS并发清理期间，程序产生的垃圾）
    CMS是标记-清除，产生内存碎片
    G1是标记-整理，不产生内存碎片
    G1精确控制停顿时间，在不牺牲吞吐量前提下实现低停顿垃圾回收
### 1.2.5 GC是什么时候触发的
    由于对象进行了分代处理，因此垃圾回收区域、时间也不一样。GC有两种类型：Scavenge GC和Full GC。

    1）Scavenge GC 
    一般情况下，当新对象生成，并且在Eden申请空间失败时，就会触发Scavenge GC，对Eden区域进行GC，清除非存活对象，并且把尚且存活的对象移动到Survivor区。然后整理Survivor的两个区。这种方式的GC是对年轻代的Eden区进行，不会影响到年老代。因为大部分对象都是从Eden区开始的，同时Eden区不会分配的很大，所以Eden区的GC会频繁进行。因而，一般在这里需要使用速度快、效率高的算法，使Eden去能尽快空闲出来。
    2）Full GC
    对整个堆进行整理，包括Young、Tenured和Perm。Full GC因为需要对整个堆进行回收，所以比Scavenge GC要慢，因此应该尽可能减少Full GC的次数。在对JVM调优的过程中，很大一部分工作就是对于Full GC的调节。有如下原因可能导致Full GC：
    a) 年老代（Tenured）被写满；
    b) 持久代（Perm）被写满；
    c) System.gc()被显示调用；
    d) 上一次GC之后Heap的各域分配策略动态变化；
## 2.集合类
### 2.1 ArrayList
#### 2.1.1 概述
    ArrayList是实现了List接口的动态数组。除了实现List接口的方法，还提供了一些方法来操作内部的数组。
    ArrayList默认的容量是10，随着ArrayList中元素的增长，会不断扩容。ArrayList的实现不是同步的，所以在多线程环境下应使用以下方式创建：
    List list = Collections.synchronizedLisr(new ArrayList(...));
#### 2.1.2 源码分析

#### 2.1.3 常用方法
- 构造函数：
    ArrayList()
    ArrayList(int capacity)
    ArrayList(Collection<? extends E> c)



```java
Object[] elementData;
public ArrayList(int capacity){
    if(capacity > 0){
        this.elementData = new Object[capacity];
    }else if(capacity == 0){
        this.elementData = {};
    }else{
        throw new IllegalArgumentException("Illegal Capacity: "+
                                               initialCapacity);
    }
}

public ArrayList(){
    this.elementData = {};
}

public ArrayList(Collection<? extends E> c){
    Object[] a = c.toArray();
    if((size = a.length) != 0){
        if(a.getClass() == ArrayList.class){
            this.elementData = a;
        }else{
            Arrays.copyof(a,size,Object[].class);
        }
    }else{
        this.elementData = {};
    }
}
```
- 
### 2.2 linkedList
### 2.3 HashMap
 组成，寻找算法，扩容算法，put get 过程，红黑树二叉树 B+树的区别
## 3.锁
### 3.1 AQS
#### 3.1.1 AQS概述
    AQS(AbstractQueuedSynchronizer)中外文抽象队列同步器，是除了java自带的sybchronized之外的锁机制，相关产物有ReentrantLock、CountDownLock、Semaphore、ReadWriteLock等。
    - 设计思想：AbstractQueuedSynchronizer维护了一个state变量，代表共享资源。state=0,代表资源空闲，当前线程将state置为1，表示上锁，将当前线程置为工作线程。当state不为0时，当前线程依然会acquire()一个资源，如果恰好是当前线程，那么state会累加；如果当前线程不是当前线程，当前线程会被加入到等待资源队列。AQS队列会让第一个线程Node自旋获取资源，后边的线程会通过LockSupport.park(this)方式置为waiting状态等待被唤醒。
    AQS的另一个特点就是自旋+CAS,可以有效提供获取资源的效率

![](./images/1674977460032_image.png)
### 3.2 公平锁和非公平锁
    1）非公平锁在调用lock()后就会进行CAS进行一次抢锁，如果这时恰好锁没被占用，就直接获取到锁
    2）非公平锁在第一次CAS失败后，和公平锁一样进入tryAcquire方法，这自旋时发现锁被释放了（state=0），非公平锁直接进行抢锁；对于公平锁来说，会判断等待队列中是否有线程处于等待状态，如果有就不会去抢锁。
### 3.3 synchronized、lock、LockSupport区别
https://blog.csdn.net/qq_40820563/article/details/118309113?spm=1001.2101.3001.6661.1&utm_medium=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-118309113-blog-118946900.pc_relevant_3mothn_strategy_recovery&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-118309113-blog-118946900.pc_relevant_3mothn_strategy_recovery&utm_relevant_index=1
### 3.4 synchronized锁演化过程
https://blog.csdn.net/the_one_and_only/article/details/121198810
### 3.5 countDownLatch_CyclicBarrier_Semaphire使用场景
https://segmentfault.com/a/1190000037558761
### 3.6 ThreadLocal
https://www.cnblogs.com/wupeixuan/p/12638203.html
https://blog.csdn.net/u010445301/article/details/111322569
### 3.7 线程池
https://www.cnblogs.com/chiangchou/p/thread-pool.html
- 7大参数 ：
ThreadPoolExecutoer(int corePoolSize,int maxinumPoolSize, long keepAliveTime,TimeUnit uint, BlockingQueueue<Runnable> workQueue, ThreadFactory threadFactory, RejectExecutionHandler handler) 核心线程数，最大线程数，超过核心线程的线程等待时长，时间单位，任务排队队列，线程产生方式，拒绝策略
- 4种拒绝策略：
 1）AbortPolicy -抛出异常
 2）DiscardPolicy - 什么也不做，直接忽略
 3）DiscardOldPolicy - 丢弃队列中最老的任务，为新任务腾地
 4）CallerRunsPolicy - 直接由提交任务者执行这个任务
- 执行的顺序为：corePool->任务队列->maximunPool->rejectPolicy
- 线程任务的提交方式： execute和submit
    区别：
    execute提交的是Runnable类型任务，submit提交的是Runnable或Callable类型任务；execute没有返回值，submit会返回一个Future对象；
    execute有异常会直接抛出，并重启一个新线程，submit不会直接抛出异常，会保存在Future.get()方法中；如果设置了UncaughtExceptionHander对submit提交不生效。
- 线程数设置多少合适？
 1）cpu密集型计算 cpu核数+1
 2）I/O密集型计算 （cpu和IO耗时大者 + 1）* 核数


#  二、Spring
https://www.cnblogs.com/hellovoyager1/p/9316633.html
IOC的实现：
1） 初始化 IoC 容器。
2） 读取配置文件。
3）将配置文件转换为容器识别对的数据结构（这个数据结构在Spring中叫做 BeanDefinition
4） 利用数据结构依次实例化相应的对象
5）注入对象之间的依赖关系

**Springboot**
https://www.cnblogs.com/javaguide/p/springboot-auto-config.html
springboot自动装配 ：
SpringBoot 在启动时会扫描外部引用 jar 包中的META-INF/spring.factories文件，将文件中配置的类型信息加载到 Spring 容器（此处涉及到 JVM 类加载机制与 Spring 的容器知识），并执行类中定义的各种操作。对于外部 jar 来说，只需要按照 SpringBoot 定义的标准，就能将自己的功能装置进 SpringBoot。
springboot怎么实现自动装配的？
三个注解 @EnableAutoConfigruation @Configuration @componentScan 
# 三、MySQL
# 四、Redis
# 五、MQ
