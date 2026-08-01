``char`` 是 Xero 的字符类型，用于表达单个字符，占 1 字节，属于值类型。

## 字面量

字符字面量使用单引号包裹：

```
c1: char = 'a';
c2: char = 'X';
c3: char = '0';
```

支持转义序列：

```
c1: char = '\n';                # 换行
c2: char = '\t';                # 制表符
c3: char = '\\';                # 反斜杠
c4: char = '\'';                # 单引号
```

## 关系运算

``char`` 支持 ``==`` ``!=`` ``<`` ``>`` ``<=`` ``>=``，按字符编码比较，结果类型为 ``bool``：

```
a: bool = 'a' == 'a';           # true
b: bool = 'a' != 'b';           # true
c: bool = 'a' < 'b';            # true（按编码顺序）
d: bool = 'z' > 'A';            # true
```

## 字符串转换

``char`` 可以转换为 ``string``：

```
c: char = 'A';
s: string = c;                  # "A"
```

## 选择表达式

从字符串选择单个字符时返回 ``char``：

```
s: string = "Xero";
c: char = s[0];                 # 'X'
```

## 方法

``char`` 没有内建方法。
