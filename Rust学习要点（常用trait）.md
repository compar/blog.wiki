## From
`fn from(value: T) -> Self; `
- 转换构造函数， 一般从字符串构建类。
- 也可以反向转换， 即为String实现From
- 调用  into()方法可触发转换。
## Default
`fn default() -> Self;`
- 设置默认值