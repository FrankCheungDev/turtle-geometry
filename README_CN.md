# JS-DOS Turtle System v2.2

![Screenshot](assets/screenshot.png)

一个复古风格的、基于 Web 的海龟绘图（Turtle Graphics）实现，带有 DOS 命令行界面。该项目将经典的 Logo 编程体验带到了现代网络上，并包裹在怀旧的 CRT 显示器美学中。

## 特性

- **复古 DOS 界面**: 真实的命令行体验，带有 CRT 视觉特效（扫描线、屏幕曲率、发光）。
- **海龟绘图引擎**: 完整实现标准的 Logo 指令 (`FD`, `BK`, `RT`, `LT`, `REPEAT` 等)。
- **双层渲染**: 使用独立的画布分别绘制路径和海龟光标，优化性能。
- **批处理模式**: 直接在浏览器中编写并执行多行脚本。
- **内置示例**: 包含预加载的脚本，如 `FLOWER` (花), `SNOW` (雪), `BURST` (爆发), 和 `MANDALA` (曼陀罗)。
- **命令历史**: 使用上/下箭头键浏览你的命令历史记录。

## 快速开始

这是一个静态 Web 应用程序，基本使用无需构建过程。

1. **克隆仓库**

   ```bash
   git clone <repository-url>
   cd turtle-geometry
   ```

2. **运行应用程序**
   只需在现代 Web 浏览器中打开 `index.html`。

   _可选_: 如果你更喜欢使用简单的 HTTP 服务器：

   ```bash
   npx http-server .
   ```

## 使用指南

### 基础命令

| 命令       | 别名 | 描述         | 示例                        |
| ---------- | ---- | ------------ | --------------------------- |
| `FORWARD`  | `FD` | 前进         | `FD 100`                    |
| `BACK`     | `BK` | 后退         | `BK 50`                     |
| `RIGHT`    | `RT` | 右转 (角度)  | `RT 90`                     |
| `LEFT`     | `LT` | 左转 (角度)  | `LT 45`                     |
| `REPEAT`   | -    | 循环命令     | `REPEAT 4 [ FD 100 RT 90 ]` |
| `HOME`     | -    | 返回中心     | `HOME`                      |
| `CLS`      | `CS` | 清屏         | `CLS`                       |
| `SETCOLOR` | -    | 设置画笔颜色 | `SETCOLOR #FF0000`          |

### 系统命令

- **`HELP`**: 显示可用命令。
- **`DIR`**: 列出可用的内置脚本。
- **`RUN <filename>`**: 执行内置脚本 (例如 `RUN FLOWER`)。
- **`BATCH`**: 进入多行输入模式。
- **`EXIT`**: 退出当前模式 (批处理或海龟模式)。

### 批处理模式

输入 `BATCH` 进入多行输入模式，你可以定义复杂的图案而不会立即执行。

1. 输入 `BATCH` 并按回车。
2. 逐行输入你的命令。
3. 输入 `RUN` 或 `GO` 来执行缓冲区的内容。
4. 输入 `EXIT` 取消。

## 示例

尝试运行这些命令来看看系统能做什么：

```bash
RUN FLOWER
RUN SNOW
RUN BURST
RUN MANDALA
```

## 技术栈

- **HTML5 Canvas**: 用于高性能 2D 渲染。
- **Vanilla JavaScript**: 无框架，轻量且快速。
- **CSS3**: 用于 CRT 显示器样式和动画。

## 许可证

ISC
