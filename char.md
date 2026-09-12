`char` 是 Xero 的字符类型，用于表达单个字符，占 4 字节。`char` 存储字符的 Unicode 码点，源码中的字符字面量按 UTF-8 编码解析，因此支持多字节字符。

## 字面量

字符字面量使用单引号包裹：

```
c1: char = 'a';
c2: char = 'X';
c3: char = '中';                # 多字节字符
```

支持转义序列：

```
c1: char = '\n';                # 换行
c2: char = '\t';                # 制表符
c3: char = '\\';                # 反斜杠
c4: char = '\'';                # 单引号
```

## 运算

### 关系

使用关系运算符 `==` `!=` `<` `>` `<=` `>=`，比较两个字符，结果类型为 `bool`。

```
a: bool = 'a' == 'a';           # true
b: bool = 'a' != 'b';           # true
c: bool = 'a' < 'b';            # true（按 Unicode 码点顺序）
d: bool = 'z' > 'A';            # true
```

### 选择

使用选择运算符 `[]`，从字符串选择单个字符，返回 `char`。

```
s: string = "Xero";
c: char = s[0];                 # 'X'
```

## 类型转换

`char` 可以转换为 `string`：

```
c: char = 'A';
s: string = c;                  # "A"
```

## 方法

- **关系方法**：`@gt`、`@lt`、`@ge`、`@le`、`@eq`、`@neq`；
