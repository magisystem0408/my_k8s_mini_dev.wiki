## シングルトン

`public class Singleton {`

    `//①`
    `private static Singleton singleton = new Singleton();`
    `//②`
    `private Singleton() {`
        `System.out.println("Cretae Instance");`
    `}`
    `//➂`
    `public static Singleton getInstance() {`
        `return singleton;`
    `}`
`}`

