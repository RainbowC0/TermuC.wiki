## Usage

### Basic

Open TermuC, click the bottom button and a buttom file list appear. Select a C/C++ source file or click the "+" button on the top-right of bottom list to create a new file.

Edit text. Write a "hello world" program (as following).

```c
#include<stdio.h>

int main() {
	puts("Hello World");
	return 0;
}
```

Then click "Run" action button on the action bar. And you can see Termux pops up and print "Hello World".

### Debug

> [!NOTE]
> TermuC support breakpoint debug since v0.1.4, which currently just use GDB/CLI. This will get updated in the following versions.

Click the line number and it turn red, so you marked the line. Then run the program, choose the "Debug" option. It will call GDB CLI on Termux. You can control the procedure via GDB command.

Some command:

- `c[ontinue]`: continue running until next breakpoint
- `n[ext]`: execute one step
- `s[tep]`: execute one step. If it's a function call, enter the function stack.
- `b[reak] <[filename:]number>`: add a breakpoint
- `p[rint] <expression>`: calculate the expression and print the value
- `d[elete] [all]|<id>`: delete breakpoint
- `info b`: show breakpoints
- `bt|backtrace`: show call stacks
- `q[uit]`: quit debugging

See also: https://gcc.gnu.org/onlinedocs/gcc-13.2.0/gnat_ugn/Introduction-to-GDB-Commands.html

> [!TIP]
> The debugger would not quit automatically. So please input `q` and press enter to close it manually.

### Compile

You can config compile flags in settings. For example, to compile a program using Eigen library, you can set the compile flags with

```
-I$PREFIX/include/eigen3
```

or

```
`pkg-config --cflags --libs eigen3`
```

And then you can try such a C++ source:

```cpp
#include <iostream>
#include <Eigen/Dense>

using Eigen::MatrixXd;

int main() {
  MatrixXd m(2,2);
  m(0,0) = 3;
  m(1,0) = 2.5;
  m(0,1) = -1;
  m(1,1) = m(1,0) + m(0,1);
  std::cout << m << std::endl;
}
```

### Clangd Compile Flags

The compile flags are not used for clangd, which alters another configurations.

You can add a `.clangd` or `compile_commands.json` file in the directory including your source file(s). To add some compile flags for Eigen library, write a `.clangd` like this:

```
CompileFlags:
  Remove: [-xobjective-c++-header]
  Add: [-I/data/data/com.termux/files/usr/include/eigen3]
```

If your project use CMake, you can run `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=1` under the root path of your project in Termux to generate a `compile_commands.json`.

> [!NOTE]
> Compile flags for clangd via both `.clangd` and `compile_commands.json` should be in completed string, while those for compile can follow the shell syntax.

See alse: https://clangd.llvm.org/config.html
