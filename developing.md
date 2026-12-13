# 从零开始构建第一个 nbprime 应用

## 0. 准备

首先，请确保你已经成功安装官方示例并运行。
否则，请先**完整**阅读 `getting-started.md` 文档，按照里面的指导进行准备工作。

在编写代码前，务必检查开发环境。
Nbprime 的核心操作集中在了 `toolchain/tools/nb` 里，为了方便，将其导出为 `nb`。
```bash
export PATH="$PWD/toolchain/tools:$PATH"
```
这种方式只对当前终端会话生效，不需要修改系统的全局环境变量。

输入 `nb` 命令了解使用方法。

现在我们来检查一下你是否按 `getting-started.md` 里配好了工具链。
```bash
nb doctor
```
要是你看到诸如：
```
cross compiler (arm-none-eabi-gcc)           ok
...
app folder complete (6 files)                ok
toolchain ready
```
的输出，工具链就已经配置完成了。
如果遇到错误，请根据出错的项，前往 `getting-started.md` 检查。

## 1. 新项目

假如我们要画一个 Mandelbrot 集图形，在工作目录下新建一个 `mandelbrot` 项目。

```bash
toolchain/tools/nbnew.py mandelbrot && cd mandelbrot
```
现在应该生成了一个 `mandelbrot` 文件夹，里面有 `Makefile` 文件以及一个 `mandelbrot.c` 模板。

编译一下：
```bash
make
```
如果出现：
```
...
==> build/mandelbrot.hpappdir/
```
的输出，说明编译成功了！
现在，我们来看看如何编写自己的应用。

## 2. 框架

与通常的 PPL/MicroPython 开发不同，nbprime 主要采用 **C 语言**进行开发。
这是为了支持对系统的底层操作，同时提供极致的性能。

对于所有 Nbprime 程序，首先引入 `nbapp.h` 头文件，这里面包含了大部分常用的操作和函数：

```c
#include <nbapp.h>
```

普通的 C 程序入口是 `main` 函数，而我们的应用则从 `nb_main` 开始。

**注意**：`nb_main` 的返回值是 `void`，你无需也不应该在末尾加上 `return 0;`。

```c
// ...
void nb_main(void) {
    /* code */
}
```

这就是全部框架。

现在我们来看看模板生成时，`nb_main` 里有什么。

```c
void nb_main(void)
{
    nb_print_clear();
    /* */
```

这是一个定义在 `nb_app.h` 头文件中的函数，调用它可以清屏，为绘制工作做准备。

```c
    nb_print_color(0x000000);
```

这里是用颜色覆盖屏幕，`0x000000` 是 24 位 RGB 标识法，相当于 `RGB(0, 0, 0)`。

接下来是一些打印：
```c
    nb_print("mandelbrot is running");
    nb_print("");
    nb_print("Esc leaves.  Nothing else to see yet.");
    nb_print("");
    nb_printf("heap reserved: %u bytes", nb_heap_size());
```
`nb_print` 可以在屏幕上用 SDK 的 5x8 点阵字体打印一行字，并自动下移光标。

注意这一行：
```c
    nb_printf("heap reserved: %u bytes", nb_heap_size());
```
`nb_printf` 和 `stdio.h` 里的很像，可以格式化打印。
但是只支持部分语法。

`nb_heap_size` 返回程序在启动时分配的 arena 大小。
所有的内存分配在这个 arena 里进行，避免内存碎片问题。

这里我们没有明确分配内存，因为 SDK 按默认大小分配了，可以手动调整。

紧接着另一些 `nb_print` 的下面，有：
```c
    nb_delay(3000);
```
3000 单位为毫秒，这指的是等待 3 秒后退出。

## 3. 开始写程序

下面是完整的所有人熟知的 Hello World 示例。

```c
#include <nbapp.h>  // 引入头文件

void nb_main(void) {
    nb_cls(NB_WHITE);  // 用白色清屏
    nb_text(6, 6, "Hello, World!", NB_BLACK);  // 用黑色在 (6,6) 的位置显示文本 "Hello, World!"
    nb_delay(3000);  // 等待 3 秒退出
    nb_log("ok");  // 写入日志，方便排查
}
```

几个要点：
- 不清屏的话，会直接在当前屏幕上覆盖绘制，和 PPL 的表现一致；
- `nb_text` 的参数与 PPL 中大多数 `*_P` 函数的参数顺序相同：先坐标，后内容。
然而 `nb_text` 应与 PPL 的 `TEXTOUT_P` 区分：后者先传入字符串，再传入坐标；
- 总是有限延时后主动退出，而非传统上等待硬件中断。
