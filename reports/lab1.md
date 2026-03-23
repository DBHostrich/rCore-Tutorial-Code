# lab1实验报告

## 功能总结

本次实验为内核新增了`sys_trace`系统调用，支持读取当前任务地址空间中的1字节数据、向当前任务地址空间写入1字节数据，以及查询当前任务对指定系统调用的调用次数。统计信息按任务分别维护，并在内核统一系统调用入口处更新。

## 简答题

### 1. U 态程序执行特权操作后的行为

用户程序在U态执行特权操作，会触发异常并被内核杀死：

- `ch2b_bad_instructions.rs`触发`IllegalInstruction`，内核打印 `IllegalInstruction in application, kernel killed it.`
- `ch2b_bad_register.rs` 触发 `IllegalInstruction`，内核打印`IllegalInstruction in application, kernel killed it.`
- `ch2b_bad_address.rs` 触发 `PageFault`，内核打印`PageFault in application, bad addr = 0x0, bad instruction = 0x804003a4, kernel killed it.`

实验中使用的SBI为RISC-V SBI v1.0.0，使用的 RustSBI 版本为 0.3.0-alpha.2，具体平台实现为RustSBI-QEMU 0.2.0-alpha.2

### 2. `trap.S` 中 `__alltraps` 与 `__restore` 的作用

`__alltraps`的作用：在trap刚发生时切换到内核栈，保存通用寄存器、`sstatus`、`sepc`、用户栈指针，构造`TrapContext`，再调用Rust的`trap_handler`。

`__restore`的作用：从内核栈上的`TrapContext`中恢复寄存器与CSR，切回用户栈，通过`sret`返回用户态继续执行。

#### 2.1 刚进入 `__restore` 时，`sp` 代表什么？两种使用场景是什么？

刚进入`__restore`时，`sp`指向内核栈上的`TrapContext`起始地址。

两种使用场景：

- 应用第一次启动时，`TaskContext::goto_restore`令任务切换返回地址直接指向 `__restore`，从而把初始 `TrapContext` 恢复到用户态。
- trap 处理结束后，`trap_handler`返回到 `__restore`，恢复被中断/异常打断的用户上下文。

#### 2.2 L43-L48 特殊处理了哪些寄存器？意义是什么？

这几行先把栈上的三个值读入临时寄存器，再写回CSR：

- `t0`保存的是`sstatus`，恢复后决定`sret`返回时的特权级与中断使能状态
- `t1`保存的是`sepc`，表示返回用户态后从哪条指令继续执行
- `t2`保存的是用户栈指针，随后写入`sscratch`，最后交换栈指针时使用

#### 2.3 L50-L56 为何跳过 `x2` 和 `x4`？

- `x2`是`sp`，不能在这里按普通寄存器恢复，因为它要在最后通过`csrrw sp, sscratch, sp`与`sscratch` 交换，才能从内核栈切回用户栈。
- `x4`是`tp`，本实验中用户程序不使用线程局部存储，框架注释也明确写了`application does not use it`，因此不单独保存。

#### 2.4 L60 之后，`sp` 和 `sscratch` 的值分别表示什么？

- `sp`变成用户栈指针，供用户态继续执行使用。
- `sscratch`变成内核栈指针，供下次从用户态trap进入内核时立即切换到内核栈。

#### 2.5 `__restore` 中发生状态切换的是哪条指令？为何之后会进入用户态？

发生状态切换的是`sret`

因为在它之前已经恢复了`sstatus`，`SPP`被设置为 User，以及`sepc`，保存了用户态继续执行的 PC，所以 `sret` 会按 `sstatus``sepc` 的设置从S态返回到U态。

#### 2.6 L13 之后，`sp` 和 `sscratch` 的值分别表示什么？

L13的`csrrw sp, sscratch, sp` 位于`__alltraps`开头。执行之后：`sp` 变成当前任务的内核栈指针，`sscratch` 变成发生 trap 前的用户栈指针

#### 2.7 从 U 态进入 S 态是哪一条指令发生的？

不是`trap.S`里的某条软件指令主动完成的，而是在用户态执行会导致trap的指令时，由硬件完成特权级切换并跳到`stvec`指向的 `__alltraps`，在系统调用场景下，这条指令是用户程序执行的 `ecall`；在非法指令或访存故障场景下，则是对应的出错指令本身。

## 荣誉准则

在完成本次实验的过程中，我未与他人就本次实验相关内容进行交流。

此外，我仅参考了课程提供的实验指导与官方文档，未参考其他资料。

我独立完成了本次实验的全部工作，包括代码与文档。我在实验报告与代码中如实反映了自己的工作，未抄袭他人成果，未使用他人代码，不论是原样复制还是经过等价改写。我也未曾、不会向他人复制或公开我的实验代码，并将妥善保管。提交到评测系统的代码均无意破坏或妨碍任何计算机系统的正常运行。我清楚地知道，上述行为均受课程纪律约束，若有违反，将承担相应后果。