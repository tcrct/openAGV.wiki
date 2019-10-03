# 1，概述
> openAGV是一个基于openTCS进行二次封装的项目，基主要目的是为了将功能与业务分离，让业务逻辑代码独立于另一个项目，通过协议进行交互，实现一协议一服务的目的，降低耦合度，可以更加专注于业务方便的开发。也是我在学习openTCS的一个总结与理解，参考了duang框架的的流程结构，结合guice与hutool等第三方工具。以便业务扩展。

![结构图](http://file.signetz.com/openagv/openAGV1.png)

# 2，启动
> openAGV的启动流程很简单，创建一个包含main方法的class类，例如dunag.java，在main方法里仅需要添加以下几行代码:



    Application.duang()
        .configure(new MakerwitConfig())
        .handlers(Arrays.asList(
            new FormatHandle(),
            new DecodeHandle(),
            new CrcHandler()))
        .plugins(Arrays.asList(
        //new com.openagv.plugins.serialport.SerialPortPlugin()
        //new com.openagv.plugins.tcp.TcpPlugin()
        new com.openagv.plugins.udp.UdpPlugin()))
        .run();
    }

其中
- configure添加openAGV的启动的必要参数
- henalers添加进入业务代码之前的各种处理器，处理顺序以添加元素时的顺序为依据，抛出异常终结处理。类似于filter
- plugins添加框架的插件。例如通讯方式，数据库，缓存等等


### 启动类方法说明
#### 2.1 configure
该方法的类必须extneds OpenAgvConfigure，并实现所有的抽象方法。
    
    public abstract ConnectionEventListener getConnectionEventListener();
    public abstract MessageToMessageDecoder getDecoder();
    public abstract MessageToMessageEncoder getEncoder();
    public abstract IDecomposeTelegram getDecomposeTelegram();

getConnectionEventListener：取得实现了ConnectionEventListener接口的接口实现类
getDecoder：解码类
getEncoder：编码类
getDecomposeTelegram：解析报文类，该类实现了IDecomposeTelegram接口

#### 2.2 handlers
该方法里的参数都是实现了IHandle接口的实现类，其目的是在运行实际的Service类前，将请求报文经过handle，作用类似于filter，可以在这里进行一些格式，报文解析，验证码等处理，执行顺序以添加到List数据的元素顺序一致，坐标为0的总先执行。并以抛出异常为结束流程访问。（可以不设置该方法）

#### 2.3 plugins
该方法里参数是实现了Iplugin接口的实现类，用于在框架启动是初始化某些插件，目前openAGV自带3种通讯方式的插件，分别是：
    
    SerialPortPlugin：串口协议插件
    TcpPlugin: 基于netty的TCP协议的件
    UdpPlugin: 基于netty的UDP协议插件
    
以上三个插件，在运行时，只能选择一个。除此之外，也可以自行添加其它插件，例如MongodbPlugin,RedisPlugin等。

### 使用说明
openAGV可以仿照web开发所比较遵循的MVC模式，也可以直接将请求报文直接访问到Service，可以想象一下，每一个报文请求就是一个web/api请求，然后将该请求引导到对应的Controller或Service里的方法。但目前大多报文也是一个报文代表一个指令。所以在openAGV的角度出发，就是一个Controller或Service里有一个主入口方法。也就是一个类，一个public方法，为了后续方便说明，这里都是使用Service来作说明。

1. 创建一个Service类接口与该接口的实现 类，并该接口实现类的类注解里必须要有@Service，否则Guice在启动时不能找到对应的接口或方法。
2. 然后再创建一个公用方法，该方法的的命名规则与参数规则如下：
- 命令规则：以指令的名称大写字母作为方法的名称。例如指令为SendPoint，则方法名称就是(大写)：SENDPOINT。
- 参数规则：参数包含两个，分别为IRequest,IResponse。






