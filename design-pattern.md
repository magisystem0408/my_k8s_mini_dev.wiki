https://nishi2.info/pydp/

## シングルトン
https://qiita.com/KWS_0901/items/4433aa90b4b8a0d7b20e
- 自身の型のインスタンスが`private`なクラス変数として定義されている
- 外部から生成されないようにprivateにしてる。
- インスタンスを返すためのクラス変数が定義されている。
```java
public class Singleton {
    //①
    private static Singleton singleton = new Singleton();
    //②
    private Singleton() {
        System.out.println("Cretae Instance");
    }
    //➂
    public static Singleton getInstance() {
        return singleton;
    }
}
```
