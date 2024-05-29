### * 函数接口
先记住一些概念，深入应用再研究。

```
@FunctionalInterface
public interface Command {
    void execute(String param);
}
```
函数接口就是只有一个方法， 可以使用@FunctionalInterface来标注， 编译器会检查。
也可以有其他方法，但必须是default的，也就是必须有一个默认实现，这样还是符合函数接口要求，如下
```
@FunctionalInterface
public interface Command {
    void execute(String param);

    default String  getResult() {
        return "hello world";
    }
}
```
JDK有一些常用的函数接口， 见 java.util.function
1. Consumer<T>    消费型接口，只有一个参数，没有返回值。

   void accept(T t); 
2. Supplier<T>   供给型接口，没有参数，有一个返回值。

    T get();
3. Function<T,R>  函数型接口， 有一个参数，一个返回值。

   R apply(T t);
4. Predicate<T> 断言型接口， 返回值boolean

   boolean test(T t);

### * 方法引用
1. 实例方法的引用    类名::静态方法名  
我们来看一些最常用的一个方法， System.out.Println, 它是定义如下：
```
public void println(Object x){
   ...//实现忽略
}
```
它是有一个参数，但没有返回值， 所以，它符合一个Consumer接口的特征，因此，可以这么引用它：
用两个冒号，表示引用方法
```
Consumer consumer = System.out::println;  //引用静态方法
consumer.accept("hello word!");  //调用它
```
2. 类非静态方法的引用，  类名::方法  
这个是一个比较不好理解的引用， 方法的第一个参数是实例本身，所以方法少一个参数。例如下面的方法定义
```
public class Demo537 {
	public  String add(String a) {
		return this.toString()+a;
	}
}

```
add方法只有一个参数，BiFunction方法的定义如下，它需要两个参数。 
```
@FunctionalInterface
public interface BiFunction<T, U, R> {
    R apply(T t, U u);
}
```
但是可以用BiFunction来引用它，因为第一个参数是它本身的实例this，因为非静态方法其实默认有一个this参数, 试试如下定义，它其实是被java默认掉了，不用写而已 。

```
public  String add(Demo537 this,String a) {
		return this.toString()+a;
}

```
既然如此，那么BiFunction方法可以引用  Demo537::add 也就顺理成章了。

```
BiFunction<Demo537,String,String > bb = Demo537::add;

System.out.println(bb.apply(new Demo537(), "111"));
```

3. 构造函数引用 类名::new 
```

```

### * lambda表达式
按传统的办法，我们要实现Consumer，应该用匿名类，如下：
```
Consumer<String> consumer3 = new Consumer<String>(){
    @Override
    public void accept(String s) {
         System.out.println("hello world!");
    }
};
```
上面的写法用lambda来写，应该是这样
```
Consumer<String> consumer = (s) -> System.out.println(s);
consumer.accept("hello world!");
```
### * Stream
流可以访问集合， 其中会应用到方法引用，或者Lambda表达式，理解上面的概念。
例如迭代一个集合输出，可以是这样
```
Stream<String> stream = Arrays.asList("aa", "bb", "cc").stream();
stream.forEach(System.out::println);
```
看forEach方法的定义
```
  void forEach(Consumer<? super T> action);
```
他的参数是一个Consumer，所以传递一个System.out::println的方法引用，就可以完成输出
