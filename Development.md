## 构建

Xero 使用 CMake 配合 MinGW-w64 作为编译工具链。

### 前置依赖

| 类别 | 技术 | 版本 |
| - | - | - |
| 开发语言 | C++ | 23 |
| 构建系统 | CMake | 3.21+ |
| 构建工具 | Ninja | 1.13.2 |
| 编译工具 | MinGW-w64 | 16.1.0 |

## 编译与启动

> 暂只提供 Visual Studio Code 环境的参考步骤。

### 编译

使用任务 ``CMake: Build`` 编译；

使用任务 ``CMake: Clean Rebuild`` 清理并重编译；

### 启动

使用任务 ``Run Xero`` 启动；
```json
{
    "label": "Run Xero",
    "type": "shell",
    "command": "${workspaceFolder}/build/bin/xero.exe",
    "args": ["example/main.xe"]
}
```

调试时可使用 ``Debug Xero`` 任务，额外输出 Token 流与抽象语法树：
```json
{
    "label": "Debug Xero",
    "type": "shell",
    "command": "${workspaceFolder}/build/bin/xero.exe",
    "args": ["example/main.xe", "--ast", "--tok"]
}
```

编译后的程序输出到 `build/bin/xero.exe`。
