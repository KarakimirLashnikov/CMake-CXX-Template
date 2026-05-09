# CMake C++ Template

- C++ 项目模板，基于 CMake 4.0+ 和 C++23 标准，支持跨平台构建（Windows/Linux）。

## 项目结构

```
CMake-CXX-Template/
├── CMakeLists.txt          # 主 CMake 配置文件
├── CMakePresets.json       # CMake 预设配置
├── CMakeUserPresets.json   # 用户自定义预设（可选）
├── vcpkg.json              # vcpkg 依赖配置
├── vcpkg-configuration.json # vcpkg 配置文件
├── src/                    # 源代码目录
│   ├── CMakeLists.txt      # 源码构建配置
│   └── main.cpp            # 主程序入口
├── include/                # 头文件目录
├── tests/                  # 测试代码目录
└── build/                  # 构建输出目录（自动生成）
```

## 环境要求

### 必需工具

- **CMake**: 版本 4.0 或更高
- **C++ 编译器**: 
  - Windows: MSVC (Visual Studio 2022+)
  - Linux: GCC 13+ 或 Clang 16+
- **Ninja**: 构建系统

### 可选工具

- **vcpkg**: 用于管理第三方库依赖

## 快速开始

### 1. 克隆项目

```bash
git clone <repository-url>
cd CMake-CXX-Template
```

### 2. 配置项目

#### Windows 平台

**Debug 模式:**
```bash
cmake --preset=windows-debug
```

**Release 模式:**
```bash
cmake --preset=windows-release
```

#### Linux 平台

**Debug 模式:**
```bash
cmake --preset=linux-debug
```

**Release 模式:**
```bash
cmake --preset=linux-release
```

### 3. 构建项目

```bash
# Windows Debug
cmake --build --preset=windows-debug-build

# Windows Release
cmake --build --preset=windows-release-build

# Linux Debug
cmake --build --preset=linux-debug-build

# Linux Release
cmake --build --preset=linux-release-build
```

### 4. 运行程序

```bash
# Windows
.\build\bin\CMakeCXXTemplate.exe

# Linux
./build/bin/CMakeCXXTemplate
```

## 高级用法

### 启用测试

默认情况下测试是禁用的。要启用测试功能：

```bash
# 配置时启用测试
cmake --preset=windows-debug -DENABLE_TESTS=ON

# 或者使用命令行参数
cmake -S . -B build -DENABLE_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
```

然后构建并运行测试：

```bash
cmake --build build
ctest --test-dir build
```

### 添加第三方库

在 `vcpkg.json` 中添加依赖：

```json
{
  "dependencies": [
    "fmt",
    "spdlog"
  ]
}
```

然后在 `src/CMakeLists.txt` 中链接库：

```cmake
find_package(fmt CONFIG REQUIRED)
target_link_libraries(${PROJECT_NAME} PRIVATE fmt::fmt)
```

### 自定义构建配置

可以创建 `CMakeUserPresets.json` 来添加自定义配置：

```json
{
  "version": 8,
  "configurePresets": [
    {
      "name": "my-custom-config",
      "inherits": "windows-debug",
      "cacheVariables": {
        "MY_CUSTOM_OPTION": "ON"
      }
    }
  ]
}
```

## 构建选项

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `CMAKE_CXX_STANDARD` | 23 | C++ 标准版本 |
| `CMAKE_CXX_STANDARD_REQUIRED` | ON | 强制要求指定的 C++ 标准 |
| `CMAKE_CXX_EXTENSIONS` | OFF | 禁用编译器扩展 |
| `ENABLE_TESTS` | OFF | 是否启用测试 |

## 开发工作流

### 添加新源文件

1. 在 `src/` 目录下创建新的 `.cpp` 文件
2. 在 `src/CMakeLists.txt` 中添加文件到 `add_executable`:
   ```cmake
   add_executable(${PROJECT_NAME} 
       main.cpp
       new_file.cpp
   )
   ```

### 添加头文件

1. 在 `include/` 目录下创建头文件
2. 在源文件中包含头文件：
   ```cpp
   #include "your_header.h"
   ```

### 添加测试

1. 在 `tests/` 目录下创建测试文件
2. 启用测试选项：`-DENABLE_TESTS=ON`
3. 在 `tests/CMakeLists.txt` 中配置测试

## 常见问题

### Q: 如何切换编译器？

修改 `CMakePresets.json` 中的 `CMAKE_C_COMPILER` 和 `CMAKE_CXX_COMPILER` 变量。

### Q: 构建失败，提示找不到 vcpkg？

确保设置了 `VCPKG_ROOT` 环境变量，指向 vcpkg 的安装目录：

```bash
# Windows
set VCPKG_ROOT=C:\path\to\vcpkg

# Linux
export VCPKG_ROOT=/path/to/vcpkg
```

### Q: 如何使用其他构建系统？

修改 `CMakePresets.json` 中的 `generator` 字段，例如改为 `"Visual Studio 17 2022"`。

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

## 贡献

欢迎提交 Issue 和 Pull Request！

## 相关链接

- [CMake 官方文档](https://cmake.org/documentation/)
- [C++23 标准](https://en.cppreference.com/w/cpp/23)
- [vcpkg 包管理器](https://github.com/microsoft/vcpkg)
- [Ninja 构建系统](https://ninja-build.org/)
