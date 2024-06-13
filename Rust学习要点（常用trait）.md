# 学习网站
- [rust圣经](https://course.rs/)
- [rust秀书](https://rusty.course.rs/)

## From
`fn from(value: T) -> Self; `
- 转换构造函数， 一般从字符串构建类。
- 也可以反向转换， 即为String实现From
- 调用  into()方法可触发转换。
## Into
` fn into(self) -> T;`
- 和From相反的转换
- 实现了From trait的类型会自动获得Into trait的实现，因此通常建议实现From而不是直接实现Into。
## Default
`fn default() -> Self;`
- 设置默认值
