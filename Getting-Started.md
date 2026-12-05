本指南将带你构建 Xero 工具链，并创建一个 Xero 项目。

## 编译

按照 [Development](./Development) 中的步骤构建 Xero 工具链。

## 项目结构

请参阅 [项目结构](./ProjectStructure) 并建立相关目录与文件。

## 编写一个程序

编写以 `.xe` 为后缀的 Xero 源代码文件：

```
fn main() {
    x: i32 = 1;
    y: i32 = 2;

    println(x, y, x + y);
}
```

## 编写项目配置文件

编写以 `xero.project.toml` 为名称的项目配置文件：

```
name    = "example"
profile = "debug"
modules = [
    "main.xe"
]

[profiles.debug]
opt_level = "o0"        # "o0"

[profiles.release]
opt_level = "o3"

[build]
path    = "build"       # "build"
emit_ir = true          # true

[diag]
print_tokens = false    # false
print_ast    = false    # false
```

配置中提供了预设 `debug` 和 `release`，`profile` 字段中已指定使用 `debug`。若要调试，可调整 `diag` 中字段的值。

## 运行

以命令行参数传入项目配置文件的路径，可附加选项：

```
./build-{xero-profile}/bin/xero.exe xero.project.toml [options]
```

| 选项 | 说明 |
| - | - |
| `--help` | 显示帮助 |
| `--no-banner` | 隐藏版本横幅 |
| `--no-highlight` | 隐藏输出高亮 |
