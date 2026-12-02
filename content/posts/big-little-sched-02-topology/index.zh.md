+++
date = '2026-12-02T13:31:00+08:00'
draft = false
title = '大小核调度 02：调度器眼里核是怎么分组的'
tags = ["linux", "linux-subsystem-sched", "riscv"]
series = ["大小核调度"]
series_order = 2
summary = '调度器怎么按 cache 共享关系给核分层（MC / PKG），怎么在每层数 capacity 种类认出大小核，以及 root domain 和 affinity 的区别。'
+++

{{< series >}}

> 文中的"示例芯片"是虚构的：die 0 上 4 个大核（cpu 0-3）+ 4 个小核（cpu 4-7），另一个 die 上有 2 个中核（cpu 8-9，和大核同一种核，只是频率低）。capacity 数字沿用 01 的例子（大核 1024、小核 ≈ 341、中核 ≈ 683）。代码位置基于 Linux 6.18 源码。

01 讲每个核有多强。这一篇讲**核和核之间的关系**：调度器在多大范围里搬任务、挑核，以及它怎么发现"这里有大小核"。

## 0. 一张图看完

开机时内核做 4 件事，最后得到 3 样东西，分别给调度器里不同的代码用：

![拓扑建立的总流程](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-9.svg)

后面每一节对应图里的一步。

## 1. 先看硬件：谁和谁共享 cache

任务从一个核搬到另一个核，代价取决于两个核**共享哪一级 cache**：共享的话，搬过去后大部分数据在共享 cache 里直接命中；不共享的话，本地 cache 是空的，数据要隔着互联从对面簇的 cache 或内存一条条取回来（见本节后半）。所以调度器分组的依据就是 cache 共享关系。

![示例芯片 die 0 的 cache 结构](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-5.svg)

- **LLC** = Last Level Cache，最后一级 cache，也就是访问内存之前的最后一站。示例芯片上是 L3；有些芯片没有 L3，LLC 就是 L2。
- **cluster（簇）** 是硬件上的"一簇核"，有几个核由芯片设计决定，4 核、8 核、2 核一簇都常见。

### snoop 是什么：同一个机制的两种用法

多簇芯片一般有**硬件一致性**：簇和簇之间通过一致性互联相连，每个簇有 snoop filter。硬件**不知道"线程"**，只看"哪个核在读写哪个地址"，一致性协议只保证一件事：**任何核读到的都是最新值**。为此每条 cache line 在每个核里有个状态，简化成三种：

| 状态 | 意思 |
|-|-|
| **M**（Modified） | 只有我有，而且我改过，内存里的是旧的 |
| **S**（Shared） | 好几个核都有同一份，只读 |
| **I**（Invalid） | 我这份作废了，等于没有 |

snoop 就是"**用之前先问一下别人手里有没有、是什么状态**"，有两种问法：

- **要写**：通知别人"你们那份作废"。
- **要读但自己没有**：问"谁手里有最新的？给我一份"。

注意：写的时候**并不是把新值推给对面**，只是让对面那份作废；对面下次读，自己 miss，再用第二种问法把新值拉过来。所以两种问法总是配合出现。

![共享变量和任务迁移的 snoop 过程](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-13.svg)

表里是简化的三态；实际协议还有 E、O 等状态，被读走后两边具体变成什么取决于协议实现，不影响这里的结论。"问别人"一般不是对所有核广播，而是由互联里的 snoop filter（记着"哪条数据可能在哪个簇里"）只去问可能有的那个簇。

### 跨簇搬迁：数据不会丢，但要"隔着互联取"

任务从大核搬到小核后，一次读的完整路径：

![跨簇 cache miss 的取数路径](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-8.svg)

每一条 cache line 第一次用到时都要走一遍 ①→④。数据是"热"的（还在对面），但"不在手边"。所以"搬过去 cache 就冷了"这个说法不准确，准确的说法是：**本地 cache 是空的，数据在对面簇或内存里，要按需一条一条隔着互联取回来**。代价来自：

- **每条第一次访问都更慢**：本地 L3 命中只在簇内走；跨簇要出簇、过互联、snoop 对面再送回来，延迟高得多，可能接近访问 DRAM（具体数字要实测）。
- **按需逐行搬**：工作集有多大就要搬多少次，越大越久才"热起来"。
- **只对还留在对面的数据有效**：原来那个核上的新任务会逐渐把旧数据挤出去，之后就只能回 DRAM。
- **放不放得下**：小核簇的 L3 往往比大核簇小，工作集大时，搬到小核后 L3 命中率本身就会变低。
- **要写的数据还得"抢"所有权**：写之前要让对面那份作废、把所有权转过来，又是一次跨簇往返。任务在两边来回搬（ping-pong）时会反复发生。
- 干净（没改过）的行是由对面 cache 直接转发，还是从内存读，取决于互联的实现和配置。

同簇搬迁（比如 cpu0 → cpu3）则不同：L1/L2 是私有的，也要重新填，但它们的下一级就是**共享的 L3**，大部分数据在 L3 里直接命中，不用出簇。这就是"共享哪一级 cache 决定搬迁代价"的意思。调度器不区分"从对面 cache 取"和"从 DRAM 取"，它只用"共享 LLC 与否"划层，再用 `sched_migration_cost`（默认 0.5ms，"刚跑过的任务算热的，先别搬"）粗略估计代价，04/05 会讲。

## 2. 调度器怎么分层：只看"共享哪一级"，不看 L 几

调度器给层起的名字（MC、CLS、PKG）是按**相对位置**定的，和 cache 叫 L2 还是 L3 没有关系。规则只有 4 步：

1. **找到 LLC，共享 LLC 的那组核叫 MC。**
2. **MC 里面如果还有更小的一组核共享更内层的 cache，那一小组叫 CLS。** 没有就没有 CLS。
3. **同一个 die（NUMA node）的全部核叫 PKG。** 跨 die 再往上叫 NUMA。
4. **范围和上下层重复的层删掉。**

拿三种 cache 结构走一遍（从上到下是 L1 → L2 → L3，红框是各自的 LLC）：

![三种 cache 结构和得到的层](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-7.svg)

判断"共享 L2 的组"是 CLS 还是 MC：看它下面还有没有更大的共享 cache。有 → CLS；没有（它就是 LLC）→ MC。

- **RISC-V 上没有 CLS 层**：只有 x86、arm64 的 Kconfig 打开了它，RISC-V 还没人加。上面芯片 B 和示例芯片都用不上，所以不影响。
- **RISC-V 上也没有 SMT 层**（一个核里的多个硬件线程）。所以 RISC-V 实际只有 **MC → PKG**，开了 NUMA 再加跨 die 的层。
- **ARM 手机**（DynamIQ）常见的是大核和小核挂在**同一块** L3 下：MC 就是全部核，大小核在 MC 层就混在一起（第 3 节情况 C）。示例芯片不一样：大核簇和小核簇各有各的 L3，要到 PKG 层才碰面。
- **cluster 不等于 CLS**：硬件文档里的 cluster 是"一簇核"；调度器的 CLS 是"LLC 里面的小组"。芯片 B 和示例芯片的硬件 cluster 对应的都是 MC 层。
- **PKG 是什么**：名字叫 package，代码里实际取的是"和我在同一个 NUMA node 的所有 CPU"。不开 NUMA 时就是全部 CPU；每个 die 一个 node 时，就是一个 die 里的全部核。

<details><summary>代码位置</summary>

- 层的列表：`kernel/sched/topology.c` `default_topology[]`（SMT→CLS→MC→PKG），开 NUMA 后在后面追加 NODE、NUMA 层
- MC 的范围：`drivers/base/arch_topology.c` `cpu_coregroup_mask()`，取"同 node、同 package、共享 LLC"三者中最小的
- CLS 不许 ≥ MC：`arch_topology.c` `cpu_clustergroup_mask()`
- PKG 的范围：`topology.c` `tl_pkg_mask()` → `cpu_node_mask()`，即同一个 NUMA node
- 各 CPU 的"兄弟" mask：`arch_topology.c` `update_siblings_masks()`；`llc_sibling` 来自 cache 描述，`cluster_sibling` 来自 cpu-map，两者独立计算，可以相同也可以不同
- RISC-V 只 select 了 `ARCH_SUPPORTS_SCHED_MC`（`arch/riscv/Kconfig`）；`ARCH_SUPPORTS_SCHED_CLUSTER` 只有 x86、arm64 select
- 删重复层：`topology.c` `sd_degenerate()`、`sd_parent_degenerate()`

</details>

## 3. 示例芯片的层级

### 情况 A：DT 把两块 L3 都写对了

![示例芯片 die 0 的调度层级](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-15.svg)

以后开了 NUMA，PKG 外面还会再套一层"跨 die"，把 die 1 也包进来。

### 情况 B：DT 没写 cache 节点，或者把一块大小核共用的系统级 cache 写成了 LLC

![cache 描述错误时的层级](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-14.svg)

大小核仍然能认出来，但"在共享 cache 的范围里找空闲核"这类逻辑会把大核和小核混在一起，跨簇搬迁的代价也被低估。**结论：DT 要把两块 L3 分别描述出来；挂在互联上的系统级 cache 不要写进 cpu 的 `next-level-cache` 链。**

### 情况 C：大小核共享同一块 cache（例如 ARM 手机的 DynamIQ）

![大小核共享 cache 时的层级](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-12.svg)

不需要任何特殊处理：规则还是"数种类"，只是第一个出现 2 种核的层变成了 MC。共享 cache 反而让大小核之间的迁移更便宜。

## 4. 认出大小核：每层数一数有几种核

做法很朴素：

1. 先把系统里**不同的 capacity 值**列成一张表。示例芯片 die 0 上只有两种：1024（cpu 0-3）和 341（cpu 4-7）。
2. 然后每一层看自己范围里有几种：
   - **只有 1 种**：这层里的核一样强，什么都不标。
   - **有 2 种以上**：标 `ASYM`，意思是"这层里有强弱不同的核"。
   - **而且种类齐全**（这个 root domain 里有几种，这层就看到几种）：再标 `FULL`。

![每层数 capacity 种类](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-4.svg)

专用核（如 AI 核）如果放在单独的分区（第 6 节），它那一种根本不在这个 root domain 里，不算"缺"。

<details><summary>代码位置和精确规则</summary>

- 列种类表：`topology.c` `asym_cpu_capacity_scan()`，只扫参与调度的 CPU（`isolcpus=domain` 隔离掉的不算）
- 每层数种类：`topology.c` `asym_cpu_capacity_classify(本层范围, cpu_map)`，由 `sd_init()` 调用。`cpu_map` 是当前 root domain 的全部 CPU
- 对每一种 capacity：本层有 → `count++`；本层没有但 root domain 里有 → `miss++`；root domain 里也没有 → 不算
- `count < 2` → 不标；`miss > 0` → `SD_ASYM_CPUCAPACITY`；否则再加 `SD_ASYM_CPUCAPACITY_FULL`

</details>

## 5. 这些标志给谁用

为什么每层都要标？因为调度器里有**两类代码，用法不一样**：

![负载均衡和唤醒选核如何使用层](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-16.svg)

三样东西都生效，只是给不同的代码用。示例芯片上，"有 ASYM 的层"和"挑核范围"都是 PKG。

| 东西 | 回答的问题 | 谁用 | 示例芯片上 |
|-|-|-|-|
| A. 全局开关 | 系统里有没有大小核？ | 所有大小核逻辑的总开关：misfit 记录、唤醒选核、RT 选核、uclamp | 开 |
| B. 每层的 ASYM | 这一层的组强弱不同吗？ | 负载均衡（每层各自判断） | MC 没有，PKG 有 |
| C. 挑核范围（FULL） | 大小核之间挑核，在哪个范围找？ | 唤醒选核、EAS、空闲核主动拉 misfit 任务 | PKG |

另外，带 ASYM 的层会关掉下一层的"尽量平均分"（`SD_PREFER_SIBLING`）：大小核之间不应该为了平均把活硬塞给小核。

### 负载均衡的两条路

![周期均衡和空闲均衡](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-6.svg)

"拉到就停、逐层往上"只适用于路 2。路 1 是每层各自定时做。

### 负载均衡多久做一次：内核自己定，会自动调

| 层 | 起始间隔 | 最长（一直很平衡时） | CPU 忙时（×16） |
|-|-|-|-|
| MC {0-3} | 4 ms | 8 ms | 64–128 ms |
| PKG {0-7} | 8 ms | 16 ms | 128–256 ms |

- **谁定的：** 内核建层时自动算，**起始间隔 = 这层的 CPU 个数（ms）**，最长 = 2 倍。
- **怎么自动调：** 某次均衡发现很平衡、没东西可搬，间隔翻倍（最多到"最长"）；一旦发现不平衡，间隔立刻回到起始值。空闲时均衡和 misfit 搬迁不会让间隔变长。
- **CPU 在忙时**再乘 16（`busy_factor`）：忙的 CPU 少操心别人，空闲的 CPU 才勤快地去拉活。
- **上限：** 任何层都不超过 `HZ × 在线 CPU 数 / 10` 个 tick（8 核约 0.8 秒）。时间实际按 tick 计，比 tick 更细的间隔做不到。
- **能不能配：** 没有正式的 sysctl。打开 sched verbose 后，debugfs 的 `/sys/kernel/debug/sched/domains/cpuN/domainM/` 下 `min_interval`、`max_interval`、`busy_factor`、`imbalance_pct` 可写，**只适合调试**：层级树一重建（CPU 上下线、改 cpuset）就恢复默认值。

> **没有大小核时，层还在吗？** 在。MC、PKG 这些层**不管有没有大小核都会建**，负载均衡照常在每层做。只是没有一层带 ASYM，所以：全局开关关着；"挑核范围"指针是空的（不是"默认都 FULL"）；唤醒选核改用共享 LLC 的那层（MC）作范围，在里面找空闲核。所有核 capacity 都一样（比如 DT 没写 `capacity-dmips-mhz`）的系统就是这样。

<details><summary>代码位置</summary>

- A 全局开关 `sched_asym_cpucapacity`：在 `build_sched_domains()` 里，任何一层有 ASYM 就打开；`fair.c`、`rt.c`、`core.c`（uclamp）里用 `sched_asym_cpucap_active()` 判断
- B 每层 ASYM 在负载均衡里的使用（`fair.c`）：`update_sg_lb_stats()`（记录 misfit）、`update_sd_pick_busiest()`（挑最忙的组）、`calculate_imbalance()`（按 misfit 搬）、`sched_balance_find_src_rq()`（挑源 CPU）、`update_sg_wakeup_stats()`（fork/exec 慢路径选组）
- C 挑核范围 `sd_asym_cpucapacity` = 最低一个 FULL 层（`topology.c` `update_top_cache_domain()`）；使用处：`select_idle_sibling()` → `select_idle_capacity()`、`find_energy_efficient_cpu()`、`nohz_balancer_kick()`、EAS 能否开启的检查；没有大小核时用 `sd_llc`
- 周期均衡：`sched_balance_trigger()`（每个 tick 看 `rq->next_balance`）→ `sched_balance_domains()`，每层到点才做；间隔 `get_sd_balance_interval()`（初值 `balance_interval = sd_weight`，忙时 ×`busy_factor`）；每组派一个 CPU：`should_we_balance()`
- 间隔自适应：`sched_balance_rq()` 末尾，平衡时 `balance_interval *= 2`，不平衡时回到 `min_interval`
- 空闲时均衡：`sched_balance_newidle()`，逐层，`avg_idle` 不够这一层开销就停
- 关 PREFER_SIBLING、SMT + ASYM 的 WARN：`topology.c` `sd_init()`

</details>

## 6. root domain：调度的"国界"

前面说的层，都是在**一个 root domain 里**建的。系统可以被切成几块，每块单独建一棵层级树。**任务的挑核和均衡都不会越过国界**；只有改了 affinity 或 cpuset，任务才会换到另一块。

![root domain 划分示例](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-10.svg)

切分方式：默认全系统一个；启动参数 `isolcpus=domain,…`；或 cgroup v2 cpuset 分区（`cpuset.cpus.partition = root / isolated`）。

### root domain 和"层"是什么关系

打个比方：**层**是一个国家里的"市、省、全国"，一级套一级，任务可以从一个市搬到另一个省，只是越远越少搬。**root domain** 是不同的国家：每个国家有自己的一套"市、省、全国"，调度器根本不会去比较两个国家谁忙谁闲。

![root domain 和 affinity 的区别](https://cdn.jsdelivr.net/gh/troyself/blog-img-bed/2026/12/02/20261202063528-11.svg)

两种做法都能让任务不跨界，但机制不同：做法 1 把**调度器的结构**切开；做法 2 不切结构，给**每个任务**设名单。

| | 层（MC / PKG / NUMA） | root domain | affinity |
|-|-|-|-|
| 是什么 | 一棵树里的嵌套分组 | 把 CPU 切成几块，每块一棵树 | 每个任务一张"能去哪些核"的名单 |
| 任务能不能跨 | 能，只是越高层越少搬 | 不能（除非改 cpuset） | 不能出名单 |
| 调度器怎么算账 | 在一棵树里统一算 | 每块各算各的 | 还是一棵树统一算，只是搬的时候跳过不允许的核 |
| 谁设置 | 内核按 DT 自动建 | 启动参数或 cpuset | 进程自己 / 用户态 / 厂商驱动 |

**affinity 方案的典型做法**：一些厂商内核的 HMP 方案不切 root domain，而是把核分成"普通核"和"AI 核"两类：新任务创建时一律只允许跑在普通核上；被标记为 AI 的任务只允许跑在 AI 核上；用户改 affinity 时，超出所属类别的请求直接被拒绝。这种系统只有一个 root domain，所有核在一棵树里。

**要做大小核调度时，为什么建议专用核切 root domain**：大核 + 小核之间要跑 EAS 和 misfit，这两套都按 root domain 计算。专用核如果留在同一个 root domain 里，capacity 种类会变多：只含大核 + 小核的层就不再"种类齐全"，标不上 FULL（第 4 节），EAS 也要把它算进能耗模型。切出去以后，大核 + 小核这个 root domain 就干净了。

root domain 里还放着 EAS 用的 perf domain 和"过载"标志，04 会讲。

<details><summary>代码位置</summary>

- 默认一个 root domain：`topology.c` `sched_init_domains()`（去掉 `HK_TYPE_DOMAIN` 隔离的核）
- cpuset 分区：`kernel/cgroup/cpuset.c` `generate_sched_domains()` → `partition_sched_domains()`
- 数种类只看本 root domain：`asym_cpu_capacity_classify()` 的 `miss` 只统计 `cpu_map` 里有的种类
- affinity 检查：`sched_setaffinity()` → `__sched_setaffinity()`；负载均衡搬任务时由 `can_migrate_task()` 跳过不允许的核

</details>

## 7. 板子上怎么看

```sh
# DT 解析出来的拓扑
cat /sys/devices/system/cpu/cpu0/topology/{package_cpus_list,cluster_cpus_list}
# cache：每一级是谁共享的（最后一级就是 LLC）
grep . /sys/devices/system/cpu/cpu0/cache/index*/{level,shared_cpu_list}
# 层级树：先打开 verbose，domains 目录才会出现
echo Y > /sys/kernel/debug/sched/verbose      # 或启动参数 sched_verbose
grep . /sys/kernel/debug/sched/domains/cpu0/domain*/{name,flags}
```

示例芯片情况 A 的预期：`cpu0/domain0` 是 MC，没有 ASYM；`domain1` 是 PKG，带 `SD_ASYM_CPUCAPACITY SD_ASYM_CPUCAPACITY_FULL`。如果所有核的 `cpu_capacity` 都是 1024，就不会有任何一层带 ASYM。

## 8. 自测

1. RISC-V 上，cpu-map 把大核和小核写成两个 cluster，但 DT 里没有 cache 节点。最后有几层？哪层带 ASYM + FULL？
2. 假设某层的范围是 {0-3, 4}（4 个大核加 1 个小核）。在只有大核 + 小核的 root domain 里，它是 ASYM 还是 ASYM + FULL？
3. 用 cpuset 把小核切成单独的分区以后，大核那棵树里还有 ASYM 吗？全局开关还开着吗？
4. 小核上有个任务跑不动了，是哪一层的负载均衡把它搬到大核的？MC 层能做到吗？

<details><summary>答案</summary>

1. 只剩 **1 层 MC，范围 cpu 0-7，它就是 ASYM + FULL**。没有 cache 节点，内核拿不到 LLC 信息，MC 退回到 die 的范围（cpu-map 里没写 socket 时所有核都算同一个 package）；PKG 和它范围一样，被删掉。cpu-map 里分的两个 cluster 只有 CLS 层会用，RISC-V 没有 CLS，所以等于没写。后果就是第 3 节的情况 B：调度器以为 8 个核共享 cache。如果 die 1 也在同一个 root domain，上面还会多一层 NUMA。
2. **ASYM + FULL**。FULL 只要求"root domain 里的每一种 capacity 在这层里至少出现一次"，不要求所有 CPU 都在。{0-3, 4} 里大核、小核都有：count = 2，miss = 0。
3. **都没有了**。大核那棵树里只有一种 capacity，每层 count = 1，都不标 ASYM；小核那棵树也一样。全局开关是计数的：建树时有 ASYM 就 +1，拆掉带 ASYM 的树时 −1。重新分区时旧树被拆掉（−1），两棵新树都没有 ASYM（不 +1），开关就关了，大小核逻辑全部跳过（前提是没有别的分区还带 ASYM）。
4. **PKG 层**。要把任务从小核搬到大核，均衡的范围必须同时包含小核和大核；示例芯片上最低的这样一层是 PKG（两个组 {0-3}、{4-7}），它带 ASYM，按大小核规则把跑不动的任务拉到大核（过程 05 讲）。**MC 层做不到**：小核所在的 MC 只有 cpu 4-7，只能在小核之间搬。另外，任务下次被唤醒时，唤醒选核（范围也是 PKG）也可能直接把它放到大核，但那不属于负载均衡。

</details>
