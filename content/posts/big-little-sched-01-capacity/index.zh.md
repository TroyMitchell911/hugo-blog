+++
date = '2026-12-02T13:30:00+08:00'
draft = false
title = '大小核调度 01：内核怎么知道谁是大核、谁是小核'
tags = ["linux", "linux-subsystem-sched", "riscv"]
series = ["大小核调度"]
series_order = 1
summary = 'capacity 是怎么来的：capacity-dmips-mhz 的含义和测法、内核开机时的两次归一化，以及 DT 写错时会出什么问题。'
+++

{{< series >}}

> 文中的"示例芯片"是虚构的：大核最高 3.0 GHz，小核最高 2.0 GHz；另一个 die 上的中核和大核同一种核，最高 2.0 GHz。代码位置基于 Linux 6.18 源码。

大小核调度的所有决策，最后都在比较"任务有多重"和"核有多强"。这一篇讲后者：**核有多强**这个数从哪来、怎么算、哪里容易出错。

## 1. 为什么需要这个数

核有多强用 **capacity** 表示：0–1024 的整数，系统里最强的核是 1024，其他核按比例往下排。后面的 EAS、misfit、选核比较的都是这个数。调度器读它用的是 `arch_scale_cpu_capacity(cpu)`，在 RISC-V 和 arm64 上就是 `topology_get_cpu_scale()`。

## 2. "每 MHz 性能"是什么

把核想成按节拍干活的工人：**MHz** 是每秒打多少拍（频率）；**每 MHz 性能**是每打一拍能干多少活，由微架构决定（发射宽度、乱序窗口、分支预测、cache……）。

![每 MHz 性能和频率](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-2.svg)

DT 里的 `capacity-dmips-mhz` 只描述"每拍干多少"，不含频率；频率由内核在后面乘上去。这样分开写，是因为微架构固定，频率却可能变（换 OPP、降额、换型号）。

## 3. capacity-dmips-mhz 怎么测

内核文档 `Documentation/devicetree/bindings/cpu/cpu-capacity.txt` 的要求：用单线程、绑核的 benchmark（推荐 Dhrystone），开 cache，测试期间不调频、在最高频率下跑；分数（DMIPS）除以运行频率（MHz）得到 DMIPS/MHz，再以系统里最高的那个为基准归一化。名字里的 "dmips" 就是这么来的。

![capacity-dmips-mhz 的测量步骤](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-1.svg)

示例数字：大核在 3000 MHz 跑出 15000 DMIPS，小核在 2000 MHz 跑出 5000 DMIPS。

> **局限**：Dhrystone 很小，代码和数据全在 L1 里，测不出 cache 和内存的差异。也可以改用 CoreMark 或产品的代表性负载来测；binding 文档本身也说不保证哪个 benchmark 合适，只是"一阶近似"。用哪个要自己定。

## 4. 内核怎么把它变成 capacity

只有一个公式（`drivers/base/arch_topology.c` `topology_normalize_cpu_scale()`）：

```
raw(cpu)      = capacity-dmips-mhz(cpu) × freq_ref(cpu)      // freq_ref 为 0 时按 1 算
capacity(cpu) = raw(cpu) × 1024 / 所有 CPU 里最大的 raw
```

开机过程中这个公式会算**两次**，区别只在 `freq_ref` 从哪来：

![capacity 在开机过程中算两次](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-3.svg)

**policy 是什么**：cpufreq 调频的单位。共用一个时钟、只能一起改频率的一组 CPU 就是一个 policy（`struct cpufreq_policy`），它带着这组 CPU 的频率表（OPP）。一个簇通常就是一个 policy，cpufreq 驱动加载时为每一组建一个。在板子上就是 `/sys/devices/system/cpu/cpufreq/policyN/`，其中 `related_cpus` 列出它管哪些 CPU。

第 ② 次的机制：每建一个 cpufreq policy，就把它覆盖的 CPU 从待访问名单 `cpus_to_visit` 里划掉；名单清空才重算。

例子：DT 里大核写 1024，小核写 512。正确值是两边都按最高频率算：大核 1024，小核 512 × 2.0 / 3.0 ≈ **341**。

![不同情况下小核的 capacity](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528.svg)

只有第 ② 次一定是对的。前两种情况下小核被高估，调度器会以为小核比实际更强，往它上面放更多活。

**为什么只看小核**：归一化以 raw 最大的那个核为基准，它永远是 1024。上面四种情况里大核的 raw 都最大（比如第二行：大核 1024 × 1.6G 仍然大于小核 512 × 2.0G），所以大核一直是 1024，算错只会体现在小核上。

反过来也可能错：如果开机时大核停在 1.0G 以下，1024 × 大核频率 < 512 × 2.0G，小核的 raw 反而最大，小核变成 1024，大核被压到 1024 以下（比如大核停在 0.8G：小核 1024，大核 ≈ 819）。这时调度器会把强弱整个弄反。

按这个比例，示例芯片三种核的 capacity：

| 核 | DT 值 | 最高频率 | capacity |
|-|-|-|-|
| 大核 | 1024 | 3.0 GHz | **1024** |
| 小核 | 512 | 2.0 GHz | **≈ 341** |
| 中核（同大核，频率低） | 1024 | 2.0 GHz | **≈ 683** |

中核的微架构和大核完全一样，只是频率低，capacity 也就低：capacity 是"微架构 × 频率"的结果，不只看核的型号。

<details><summary>代码位置</summary>

- 解析 DT：`drivers/base/arch_topology.c` `topology_parse_cpu_capacity()`，由解析 `cpu-map` 的 `get_cpu_for_node()` 调用；有 `clocks` 时用 `clk_get_rate()` 作临时频率
- 第 ① 次归一化：`parse_dt_topology()` 末尾调用 `topology_normalize_cpu_scale()`
- 第 ② 次：`init_cpu_capacity_callback()`（cpufreq policy 通知），名单清空后再调用 `topology_normalize_cpu_scale()`
- 结果存在 per-cpu 的 `cpu_scale`，`/sys/devices/system/cpu/cpuN/cpu_capacity` 读的就是它

</details>

## 5. 容易踩的坑

1. **要么全写，要么全不写。** 只要有一个 CPU 缺 `capacity-dmips-mhz`，内核就打印 `partial information: fallback to 1024 for all CPUs`，所有核都变成 1024。调度器会认为系统是对称的，大小核逻辑全部不生效。
2. **必须有 `cpu-map`。** 这个属性是在解析 `cpu-map` 时读的。DT 没有 `cpu-map`，属性根本读不到，所有核都是 1024。
3. **每个 CPU 都要有 cpufreq policy。** 如果小核没有 cpufreq 驱动，名单清不空，第 ② 次永远不会发生，小核会被高估（上图的 512 或 640）。**结论：小核即使不调频，也给它一个只有单个 OPP 的 policy。**
4. **只有一个数。** capacity 是平均意义上的强弱，不区分负载类型。比如小核簇的 L3 往往更小，访存密集的负载在小核上可能比 Dhrystone 显示的掉得更多。

## 6. 附：ISA 一致，和"让某类任务别去小核"

Linux 要求所有核的指令集一致：

- RISC-V 上 ISA 取所有核的**交集**：只要有一个核没有某个扩展（比如向量 V），整个系统的用户态都不能用它（`arch/riscv/kernel/cpufeature.c`）。
- 所有核的向量长度（vlenb）必须相同，否则内核会 WARN "RISCV_ISA_V only supports one vlenb on SMP systems"（`arch/riscv/kernel/vector.c`）。

所以"大小核 ISA 相同、向量长度相同"是它们能放在一起自由调度的前提。

如果想让某类任务尽量不去小核，调度器自己分辨不出负载类型，只能靠人或用户态告诉它：

| 手段 | 强度 | 说明 |
|-|-|-|
| affinity / cpuset | 硬 | 任务只能在大核上跑 |
| uclamp_min > 小核的 capacity | 软 | 调度器认为任务在小核上"放不下"，会优先放大核；副作用是会抬高频率（细节见 [03]({{< relref "big-little-sched-03-task-signals" >}})） |
| 不处理 | 自动 | 任务忙起来后会变成 misfit 被搬走，但有滞后（细节见 05） |

## 7. 板子上怎么看

```sh
cat /sys/devices/system/cpu/cpu*/cpu_capacity     # 最终的 capacity
dmesg | grep -i cpu_capacity                       # partial information 之类的报错
# 归一化过程是 pr_debug，要看就加启动参数：dyndbg="file arch_topology.c +p"
```

## 8. 自测

1. 小核漏写 `capacity-dmips-mhz`，大核写了，最后每个核的 capacity 是多少？
2. 中核和大核微架构相同，为什么中核不是 1024？
3. 小核没有 cpufreq，大核有。大核的 capacity 按哪个频率算？

<details><summary>答案</summary>

1. 全是 1024。
2. 最高频率低（2.0G 对 3.0G），capacity ≈ 683。
3. 不是 3.0G。第 ② 次重算没发生，用的是第 ① 次的值：有 `clocks` 就是开机那一刻的时钟频率，没有就不考虑频率。

</details>
