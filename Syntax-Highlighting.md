Xero 为 Visual Studio Code 提供了语法高亮支持，基于 TextMate 语法。

## 文件结构

```
editors/xero-vscode-ext/
├── package.json
├── language-configuration.json
└── syntaxes/
    └── xero.tmLanguage.json
```

## 安装

复制 ``editors/xero-vscode-ext/`` 到 VS Code 的扩展目录。

扩展目录通常位于：

```
C:\Program Files\Microsoft VS Code\<版本号>\resources\app\extensions
```

你可能需要将主文件夹从 ``xero-vscode-ext`` 更名为 ``xero``。
