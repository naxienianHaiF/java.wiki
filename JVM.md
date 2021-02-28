<details>
  <summary>JVM learn</summary>

* [加载](#加载)
* [验证](#验证)
* [准备](#准备)
* [解析](#解析)
* [初始化](#初始化)
</details>

类的生命周期：加载（Loading）、验证、准备、解析、初始化、使用（Using）和卸载（Unloading）七个阶段。
### 加载
> 在什么情况下需要开始类加载过程的第一个阶段“加载”，《Java虚拟机规范》中没有进行强制约束。
> 在加载阶段，Java虚拟机需要完成以下三件事情：
> 1. 通过一个类的全限定名来获取定义此类的二进制字节流。
> 2. 将这个字节流所代表的静态存储结构转化为方法区的运行时数据结构。
> 3. 在内存中生成一个代表这个类的java.lang.Class对象，作为方法区这个类的各种数据的访问入口。

### 验证
验证阶段的目的是确保Class文件的字节流中包含的信息符合《Java虚拟机规范》的全部约束要求，保证
这些信息被当作代码运行后不会危害虚拟机自身的安全。
1. 文件格式验证
2. 元数据验证
3. 字节码验证
4. ...

### 准备
准备阶段是正式为**类中定义的变量**（即**静态变量**，被static修饰的变量）**分配内存并设置类变量初始值**的
阶段。<br />
* 此阶段分配内存的仅包括类变量，而不包括实例变量，实例变量将会在对象实例化时随着对象一起分配在
  堆中。
* 如果类字段为常量，会在准备阶段变量值就会被初始化为属性所指定的初始值。</br>
  `public staitc final int value = 123;`
  </br>编译时Javac将会为value生成ConstantValue属性，在准备阶段虚拟机就会根据ConstantValue的
  设置将value赋值为123
* 初始值“通常情况”下是数据类型的零值。基本数据类型的零值如下表

|数据类型   |零值     |数据类型  |零值     |
| :-----  |:----- | :-----  | :----- |
|boolean  |false   |long     | 0      |
|byte     |(byte)0 |float    |0.0f    |
|char     |'\u0000'|double   |0.0     |
|short    |(short)0|reference|null    |
|int      | 0      |

### 解析
解析阶段是Java虚拟机将常量池内的符号引用替换为直接引用的过程。
* 符号引用（Symbolic Reference）以一组符号俩描述所引用的目标，符号可以是任何形式的
字面量，只要使用时能无歧义定位到目标即可。
* 直接引用（Direct Reference）是可以直接指向目标的指针、相对偏移量或者是一个能间接
定位到目标的句柄。
### 初始化
准备阶段时，变量已经赋过一次系统要求的初始零值，而在初始化阶段，则会根据程序员通过程序编码
制定的主观计划去初始化**类变量**和其它资源。
> &lt;clinit&gt;()方法是由编译器自动收集类中的所有**类变量**的赋值动作和静态语句块 （static{}块）
> 中的语句合并产生的。编译器收集的顺序是由语句在源文件中出现的顺序巨鼎的，静态语句块只能访问到定
> 义在静态语句块之前的变量，定义在它之后的变量，在前面的静态语句块可以赋值，但不能访问。
> 对于初始化阶段，有且只有六中情况必须立即对类进行“初始化”：
> 1. 遇到new、getstatic、putstatic或invokestatic这四条字节码指令时，如果类型没有进行初始化，则
> 需要先触发其初始化阶段。能够生成这四条指令的典型Java代码场景有：
> * 使用new关键字实例化对象的时候。
> * 读取或设置一个类型的**静态字段**（被final修饰、已在编译期把结果放入常量池的静态字段除外）的时候。
> * 调用一个类型的静态方法的时候。
> 2. 使用java.lang.reflect包的方法对类型进行反射调用的时候，如果类型没有进行初始化，则需要先触发其初始化。
> 3. 当初始化类的时候，如果发现其父类还没有进行初始化，则需要先触发其父类的初始化
> 4. 当虚拟机启动时，用户需要指定一个要执行的主类（包含main()方法的那个类），虚拟机会先初始化这个主类。
> 5. 当使用JDK 7时新加入的动态语言支持时，如果一个java.lang.invoke.MethodHandle实例最后的解析结果为
> REF_getstataic、REF_putstatic、REF_invokestatic、REF_newInvokeSpecial四种类型的方法句柄，并且
> 这个方法句柄对应的类没有进行过初始化，则需要先触发其初始化。
> 6. 当一个接口中定义了JDK 8新加入的默认方法时，如果有这个接口的实现类发生了初始化，那该接口要在其之前被初始化。

实例代码[JVMInit](https://github.com/naxienianHaiF/java/blob/master/foundation/src/main/java/com/wjh/java/foundation/jvm/classloader/JVMInit.java)
、[ClassLoadingInit ](https://github.com/naxienianHaiF/java/blob/master/foundation/src/main/java/com/wjh/java/foundation/jvm/classloader/ClassLoadingInit.java)