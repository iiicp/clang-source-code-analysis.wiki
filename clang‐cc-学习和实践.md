clang1.0有两个入口

1. 一个clang，源码路径在 ${YOUR-LLVM-SRC-DIR}/llvm/tools/clang/tools/clang，
2. 另一个是 clang-cc，源码路径在 ${YOUR-LLVM-SRC-DIR}/llvm/tools/clang/tools/clang-cc 

其中clang是主入口，会单独再启动一个进程，从clang入口来调试，会达不到源码的断点，比如断点到词法模块, 所以研究入口先从clang-cc开始。

文档会后续补充，我们先从这里开始...