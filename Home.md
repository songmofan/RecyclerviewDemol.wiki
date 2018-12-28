1.接口
定义接口时使用interface定义，，
[public] interface InterfaceName {
 
}
2.它是对行为的抽象，*必须都是抽象方法。
例子：	
abstract void fun();
接口可以继承接口，接口要实现具体的功能必须有实现他的子类，实现接口的子类中必须重写接口全部的抽象方法。
接口和接口之间可以多继承。

3.一个子类可以实现多个接口，通过implements关键字去实现。
public class ProgrammerA implements InterfaceName {...}

4.接口回调
理论：
老爷想吃东西，但是老爷不会做饭，他把厨子叫来让他做饭，并且做完告诉他来吃。

**代码**
老爷类：
(1)interface 传递{ 
 abstract void 将消息传给老爷的抽象类(String 消息);
 }

(2)public class 老爷 implements 传递{

（3）用构造函数将厨子带到老爷面前，
    private 厨子 b;
    public 老爷(厨子 b) {
        this.b = b;
    }

 (4) /*老爷下达做饭的命令*/
  public void selectMenu(){
        b.做饭(this);
    }

 @Override
实现”将消息传给老爷的抽象类“方法 （String 消息）
}
  

厨子类：
public class 厨子 {
   
    public void 做饭(传递 callback){
        String result = "2";
        callback.传递消息给老爷的方法(result);
    }
}


