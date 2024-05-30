# Vector
# String
- 无法用下标访问， 可以用切片，但无法保证字符合法。 处理utf8要自己费心
- 想处理字符字族，要找第三方库
# HashMap
- 用vector.zip()（拉链）缝合两个vector变成一个map
- 所有权： 如果实现copy则被复制， 对拥有所有权的值（如String）,被移动，所有权交给hashmap