## 构建

| 类别 | 技术 | 版本 |
| - | - | - |
| 开发语言 | C++ | 23 |
| 构建系统 | CMake | 3.21+ |
| 构建工具 | Ninja | 1.13.2 |
| 编译工具链 | MinGW-w64 | 16.1.0 |

## 依赖

| 包 | 任务 | 版本 |
| - | - | - |
| LLVM | IR 优化、目标代码生成 | 22.1.8 |
| toml++ | 配置文件解析 | 3.4.0 |

## 编译与运行

> 暂只提供 **Visual Studio Code** 环境的参考步骤。

### 准备

复制 `src/CMakeUserPresets.json.example` 为 `src/CMakeUserPresets.json`，填入本机的 `CMAKE_CXX_COMPILER` 与 `LLVM_DIR`。

### 编译

分为 **Debug** 和 **Release** 预设。

可执行程序位于 `build-{xero-profile}/bin/xero.exe`

### 运行

#### 编译示例项目

使用 `tasks.json` 中的任务：
- **Xero Debug**：使用 **Debug** 预设的 Xero 编译示例项目；
- **Xero Release**：使用 **Release** 预设的 Xero 编译示例项目；

#### 运行示例产物

使用 `tasks.json` 中的任务：
- **Example Debug**：快捷启动 `example/build/debug/example.exe`；
- **Example Release**：快捷启动 `example/build/release/example.exe`；

> [!warning]
> 项目配置文件里的 `profile` 决定优化级别与产物目录，与用哪个 Xero 预设编译无关。

## 测试

测试套件位于仓库的 `tests/` 目录，由 `run.py` 驱动。构建工具链后运行：

```sh
py tests/run.py
```

每个用例是一个目录，包含：

- 源代码 `main.xe`；
- 期望输出 `main.golden`；
- 项目配置文件 `xero.project.toml`；

编译通过时将运行产物，比对标准输出；编译失败时，比对编译器的错误输出。

用例名形如 `<layer>_<pass|fail>_<feature>`。新增用例时复制任一目录，改写源码与期望输出即可，配置无需调整。
