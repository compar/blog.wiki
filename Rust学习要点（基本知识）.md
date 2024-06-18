# 常见编程概念
## 语句和表达式
* 语句（Statements）是执行一些操作但不返回值的指令。 
* 表达式（Expressions）计算并产生一个值。
Rust 是一门基于表达式（expression-based）的语言。
## 标量（scalar）
Rust 有四种基本的标量类型：整型、浮点型、布尔类型和字符类型
已知大小的，可以存储在栈中
## 所有权
## 所有权规则
1. Rust 中的每一个值都有一个 所有者（owner）。
2. 值在任一时刻有且只有一个所有者。
3. 当所有者（变量）离开作用域，这个值将被丢弃。
## 引用规则
* 在任意给定时间，要么 只能有一个可变引用，要么 只能有多个不可变引用。
* 引用必须总是有效的。
## 切片
* 切片是一种引用
* &str 字符串切片
* &[i32]  整型切片
# 结构体
## 结构体定义
* 结构体内一般使用所有权对象, 如果使用引用，那么会涉及到生命周期
* 使用结构体更新语法从其他实例创建实例， 相当于赋值， 复杂类型会转移所有权，原来的结构体会失效，除非事先copy特性
* 没有命名字段的结构体   例如： struct Color(i32,i32,i32)， 称为**元组结构体（tuple structs）**
* 没有字段的结构体， 可以只赋予特性
## 赋予特性trait
* #[derive(Debug)] 利用属性(Attribute)为结构体增加debug trait,  用于支持println!输出
* 使用 dbg!(&ref) 打印，输出到stderr.   println!会输出到stdout。
* dbg! 宏接收一个表达式的所有权（与 println! 宏相反，后者接收的是引用
## 方法
* 必须第一个是&self 参数，  它其实是   self : &Self的缩写
* 第一个参数&self叫方法， 否则叫**关联函数（associated functions）**
* 不是方法的关联函数经常被用作返回一个结构体新实例的构造函数。这些函数的名称通常为 new

# 代码组织
* Package 包，  构建，测试，共享crate
* Crate 单元包， 一个模块树， 产生一个lib或可执行文件
* Module 模块，use , 控制代码组织，作用域，私有路径
* Path 路径， 为struct,function或module邓项命名的方式
## Crate Root
- 是源代码文件 ,  src/main.rs, src/lib.rs  ,
- Rust编译器从这里开始，组成你的Crate的根Module
## 一个Package
- 包含1个 Cargo.toml
- 0-1个 library crate
- 0-N 个 binary crate  ， /bin/*.rs都是binray crate
- 但必须至少包含一个 crate
## Module
- 在crate中，将代码进行分组
- 增加可读性，易于复用
- 控制项（item）的私有性。 public,private
- 可嵌套
- 可包含其他项 （struct, enum,常量， trait ，function) 的定义
## Path
- 绝对路径： 从crate root开始，  crate 或 字面值
- 相对路径： 从当前模块开始,  self, super ，模块标示符
## use
- pub use  , 可以引入项，并使得项可以被外部引入

# 生命周期
- 生命周期只是标注，不会改变原本生命周期，用于编译器无法确定生命周期检查时。
- 当从函数返回一个引用，返回值的生命周期参数需要与一个参数的生命周期参数相匹配
- 可以定义包含引用的结构体，不过这需要为结构体定义中的每一个引用添加生命周期注解。
- 生命周期省略三条规则
- - 第一条规则是编译器为每一个引用参数都分配一个生命周期参数。
- - 第二条规则是如果只有一个输入生命周期参数，那么它被赋予所有输出生命周期参数
- - 第三条规则是如果方法有多个输入生命周期参数并且其中一个参数是 &self 或 &mut self，说明是个对象的方法 (method)那么所有输出生命周期参数被赋予 self 的生命周期。
- 静态生命周期
- -'static，其生命周期能够存活于整个程序期间
- - 所有的字符串字面值都是 'static 的

# 测试
- assert_eq断言两个值相等的函数的参数被称为 expected 和 actual，而且指定参数的顺序非常重要。然而在 Rust 中，它们则叫做 left 和 right，同时指定期望的值和被测试代码产生的值的顺序并不重要
- assert_eq被比较的值必须实现了 PartialEq 和 Debug trait，才能被assert失败时候打印出来，通常可以直接在结构体或枚举上添加 #[derive(PartialEq, Debug)] 注解
- 不能对这些使用 Result<T, E> 的测试使用 #[should_panic] 注解
- 不要使用对 Result<T, E> 值使用问号表达式（?）。而是使用 assert!(value.is_err())
- #[ignore] 可以忽略掉耗时的测试，除非指定名字运行它
## 测试的组织
-  #[cfg(test)]  标注单元测试，不会被编译进结果。
- 集成测试是建立在外部的 tests目录
- 二进制crate无法集成测试， 所以一般项目main.rs只是一个简单调用，主要功能放在crate中

# 闭包
- Fn：Fn是最基本的闭包 trait。它表示闭包可以捕获其环境变量的不可变引用。
- FnMut：FnMut表示闭包可以捕获其环境变量的可变引用。这意味着闭包可以修改其环境变量的值。
- FnOnce：FnOnce表示闭包只能调用一次。它表示闭包可以捕获其环境变量的所有权。这意味着闭包可以移动其环境变量的值。
## 迭代器
- iter 方法生成一个不可变引用的迭代器
- into_iter 返回拥有所有权的迭代器
- iter_mut 可变引用迭代器
### 消费适配器（consuming adaptors）
sum(), 调用 sum 时它会获取迭代器的所有权。
### 迭代器适配器（iterator adaptors）
iter.map(闭包） 这里产生了一个新迭代器， 需要消费迭代器调用它,如： iter.map(闭包).collect();
