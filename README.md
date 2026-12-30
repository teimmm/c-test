# c-test

一个简单的 **C 语言示例项目**，用于验证编译环境并作为 C 语言学习、测试的起点。

> 仓库名 `c-test` 对应中文名“C 语言 test”（GitHub 仓库名仅支持 ASCII 字符）。

## 项目结构

```text
c-test/
├── hello.c          # 主程序：输出 Hello, World!
├── CMakeLists.txt   # CMake 构建配置（C11）
├── .gitignore       # 忽略构建产物和本地 IDE 文件
└── README.md        # 项目说明
```

## 环境要求

- 一个支持 **C11** 的 C 编译器：Visual Studio 2026 的 MSVC、GCC 或 Clang 均可
- **CMake 3.20+**（Visual Studio 2026 已内置）

## 构建与运行

### 方式一：使用 CMake（推荐）

在项目根目录打开终端（Visual Studio 2026 可在“开发者命令提示符”中操作）：

```powershell
cmake -S . -B build
cmake --build build --config Release
```

运行生成的可执行文件（Visual Studio 生成器默认为 `build\Release\hello.exe`）：

```powershell
.\build\Release\hello.exe
```

输出：

```text
Hello, World!
```

### 方式二：直接使用 MSVC 编译器

在 **Developer Command Prompt for VS 2026** 中执行：

```bat
cl /nologo /W4 /std:c11 hello.c
hello.exe
```

### 方式三：使用 GCC / Clang

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic hello.c -o hello
./hello
```

## 许可证

本项目仅用于学习与测试，可自由使用和修改。
