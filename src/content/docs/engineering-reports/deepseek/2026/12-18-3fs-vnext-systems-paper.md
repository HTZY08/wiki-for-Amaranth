---
title: "3FS vnext 系统论文 — 把 KV Cache 从「普通文件」降级成「可丢弃的块」，用 300 台 SSD 服务器换 95% 命中率"
date: 2026-12-18
source: "https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf"
---

# 3FS vnext：1 EiB 存储、100 PiB 推理缓存、日均 100 万亿 token 的存储账本

**发布日期：** 2026-12-18（GitHub 默认分支切到 `vnext` 并公开 `docs/3fs_paper.pdf`；PDF 元数据创建时间为 2026-09-16）
**来源：** 论文 https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf ；分支说明与性能数字见 vnext `README.md`；KV Cache 客户端 SDK 见 `src/client/kvcache/lib/README.md`
**工程范式：** DeepSeek 把「推理成本」拆成算力和存储两本账，然后用一个通用分布式文件系统把第二本账也做成基础设施：**高命中率不靠更好的缓存算法，靠足够大的容量 + 足够简单的淘汰语义**。为此它放弃了低延迟小 IO、放弃了 POSIX 的若干强语义、放弃了同步恢复。

## 设计哲学

核心约束是三件互相拉扯的事：**带宽、一致性、兼容性**。论文把它们写成三种具体代价：

1. **客户端侧**：FUSE 给兼容性，但并发上不去，随机读拿不到带宽；做成 Lustre 那样的内核模块能提速，但调试和维护复杂度上升。3FS 的答案是不动 FUSE——保留 FUSE 走 POSIX 路径，把性能敏感的随机 IO 从 FUSE 数据路径上摘下来，走零拷贝共享内存接口（USRBIO）。
2. **元数据侧**：元数据放 FoundationDB 保证一致性，但每个 `open` 都是一次事务（还要在 FD 上做持久化），会污染数据路径。3FS 的做法是给 AI 负载做**工作负载感知的元数据改写**：只读 open 不持久化 FD（退化成一次读事务的 stat，close 变 no-op），写路径仍然跟踪 FD。
3. **数据侧**：chunk 在多少个节点上存、怎么排布，决定正常时期和坏节点之后的负载。3FS 用 BIBD（平衡不完全区组设计）离线预计算 chain table，让「每个节点出现在同样多的 chain 里、每对节点一起出现的次数相同」——**这是一个为了让单节点故障后的流量能均匀摊开而牺牲灵活性的静态布局**。

论文里最直白的取舍写作：

> "Rather than achieving a relatively high KV Cache hit rate, we seek to maximize it. This is because, at high cache hit rates, even a small improvement (e.g., from 95% to 99%) eliminates much of the remaining cache-miss computation, reducing user cost by ∼57%."

这段话是整个系统的目标函数：**从 95% 到 99% 能把用户成本再砍 57%**，所以缓存容量本身就是成本优化器。于是专门用一套独立的 3FS 实例（300 台存储节点，约 100 PiB）来存 KV Cache——好处是推理集群扩缩容时缓存容量不变，命中率因此平稳。

回退掉的假设：

- **放弃低延迟小 IO**：读 4 KiB 约 350 µs、2 MiB 约 1 ms（低并发下），写延迟更高（因为要复制或 EC）。3FS 换的是吞吐。
- **放弃 POSIX 的 unlink 语义**：只读打开的文件被删除后不再保证可访问（省掉 FD 持久化）。
- **放弃「KV Cache 必须可靠」**：EC 化的 KV Cache 不做主动恢复，客户端只在降级读时概率性修复。

## 关键架构决策

**架构骨架**（论文 §3.2）：用户态客户端 + 无状态元数据服务（FoundationDB 存元数据）+ chunk server。文件切成固定大小 chunk，按复制或 EC 放在多个存储服务上；数据路径走定制 RDMA RPC + Direct IO。

**客户端：数据解耦的 FUSE client**

- FUSE 保留给 POSIX 操作；随机 IO 走零拷贝共享内存绕过 FUSE 数据路径。
- 共享内存带出的新问题：应用崩溃后怎么回收？3FS 复用 FUSE 路径上的 file-descriptor release 信号触发回收——**用已有的失败信号做回收，不引入独立的失败检测机制**。

**元数据：工作负载感知**

- 只读 open 不持久化 FD；只读 open = 一次 FoundationDB 读事务（实测 970K ops/s，close 是 no-op）。
- 写路径把 file size / mtime 的更新做批处理；需要精确值（如 fsync）时再向 chunk server 查询重建。
- 文件创建 69K files/s，删除 46.5K files/s（受 FoundationDB 事务限制）；大文件删除的瓶颈转到 chunk 回收，780K chunks/s。
- 由此派生两条生产建议：**大文件优于大量小文件**（论文推荐用 FFRecord 把训练样本聚成大文件）；**删除走每个实例的回收目录，由后台 GC 线程异步回收，不要让用户 `rm`**。

**数据放置：BIBD 静态布局**

- 一个 chunk 的副本所在节点集合叫 chain；chain 集合叫 chain table，离线预计算、客户端缓存。
- 每个节点出现在近似同样多的 chain 里（正常期负载均衡），每对节点共同出现次数相同（单节点故障后流量均匀重分布）。
- 文件到 chain 的映射在创建时固定，节点故障也不变——客户端拿到 chain 信息后可本地算出 chunk 位置，不必每次访问都问元数据服务。
- 复制用 CRAQ（Chain Replication with Apportioned Queries）；一致性版本检查靠请求携带 chain version，服务端比对后拒绝过期请求。

**纠删码（vnext 的主要新增之一）**

- 初始只支持复制；数据量涨上来后复制空间开销变得不可接受，于是引入 EC。
- 512 KiB chunk 举例：分成 8 个 64 KiB 数据块 + 8+2 EC。默认还会用 4+2（6 节点一条 chain：4 data + 2 parity），文件 chunk 可条带化到多条 chain，每个 chunk 独立选复制或 EC。
- **从复制到 EC 的转换是 best-effort、由 chunk server 驱动**：只对「已满且一段时间没被改写（如 30 分钟）」的 chunk 做；文件尾部的半满 chunk 和频繁改写的 chunk 保持复制。
- EC 配置要求每个数据/校验块足够大（如 ≥32 KiB）以适配 SSD IO。
- 读路径：先访问复制链上的 chunk server；若已 EC 化，服务端只返回元数据，客户端再去 EC 链读数据（多一次元数据访问，带宽开销小）；为压低延迟，客户端读 k 个数据块时同时读 1 个校验块，用先到的 k 个响应。

**容错与恢复**

- 恢复以 chunk server 为主；EC 块的数据块/校验块都 >32 KiB。
- 失败事件实测：某存储节点一块 SSD 故障更换（含约 25 TiB 复制数据），替换盘前台 IO 约 2.5 GiB/s、同时接收约 4 GiB/s 恢复流量，IO 延迟从约 2 ms 升到 4 ms，整次恢复约 108 分钟；四客户端侧带宽与延迟基本不受影响（文件被条带化到几十到几百条 chain 上）。
- 集群管理器 primary-backup 部署，靠 FoundationDB 存集群状态与心跳判定；不可用目标会被移到 chain 末尾不再阻塞复制。

**KV Cache 存储（第二个 vnext 新增：专用客户端）**

- KV Cache 块按 chunk 存；DeepSeek-V4 有两种：CSA/HCA（每 4/128 token 压成一个向量，按 128 token 组成一个 block，V4-Flash 约 440 KiB、V4-Pro 约 630 KiB）与 SWA（最近 128 token，V4-Flash 约 5.64 MiB、V4-Pro 约 8.59 MiB）；V4.1-Flash 不持久化 SWA，只把 CSA 组成 112 KiB 的 128-token 块。
- 索引复用每个 chunk server 上的 RocksDB：key = chain ID + 128-bit 前缀哈希，value = 本地文件与偏移；加 2 字节类型前缀区分 KV Cache chunk 与普通文件 chunk，因此两者共用分配/回收（bitmap allocator）和批量读写 RPC。
- 驱逐：把普通文件的「打洞」机制复用过来——删 RocksDB 项 + `fallocate(FALLOC_FL_PUNCH_HOLE)`；TTL 不显式执行，满了就是 LRU。
- **KV Cache 的 EC 恢复了不同策略**：chunk server 不主动恢复，客户端只在降级读时概率性恢复。论文给的三条理由——减少恢复写流量、KV Cache 可丢弃所以不影响正确性、被频繁访问的块会通过重复读被修回来。
- vnext 的专用客户端（`vnext` 相对 `main` 的另一项变化）：KVCache 不再作为普通文件，客户端通过 chunk API 直接访问存储服务；`src/client/kvcache/lib/` 提供 C++ 同步封装 + `libhf3fs_kvcache.so` C++ SDK（按 table 组织、RDMA buffer 注册、BlobKey 带 key/root/depth 的前缀树键、`withoutTouch` 读意为不更新时间戳，用于离线数据生成）。

**协议与拥塞控制**

- 数据读实现为 chunk server 向客户端发 RDMA write（发送端的缓冲在写完成后即可回收，不用等客户端）；多个 chunk server 同时向一个客户端写会造成 incast，因此做**接收端拥塞控制**：chunk server 写前先向客户端申请 grant，客户端把在途接收请求限制为 32。
- 数据写是 chunk server 向客户端发 RDMA read 拉数据，通过限制每个 chunk server 的并发在途读控制。
- 论文自己指出这个设计对 batch IO 友好、对 pipeline IO 不友好：批量读会把同一 chunk server 的多个请求打成一个 RPC（只占一个 slot），pipeline 读每个请求一个 RPC，各占一个 slot。

**部署形态**

- SSD 集群默认 chunk 是 100 KiB 量级；HDD 集群（最大一套约 500 PiB 网页数据 + 备份）chunk 改成 10 MiB 量级，避免大顺序 IO 被打碎成过小 chunk；HDD 故障率高（每周约 5 块盘），所以用三副本 + 8+3 EC，SSD 用两副本。
- 节点硬件（§5 与 README 一致）：96 核 CPU / 12×96 GiB DDR5-6400 / 20×30.72 TB PCIe 5.0×4 SSD / 2×400 Gbps RDMA NIC。

## 关键结果

**规模（原文数字）**

- 日均服务 >100 万亿 token；3FS 当前存约 1 EiB 数据，其中约 100 PiB 是 KV Cache；聚合 KV Cache 读带宽 >10 TiB/s。

**KV Cache 专用实例（300 存储节点，约 100 PiB）**

| 指标 | 数值（一天实测） |
| --- | --- |
| 平均聚合读带宽 | 6.3 TiB/s（峰值 10.8 TiB/s） |
| 平均聚合写带宽 | 530 GiB/s（峰值 858 GiB/s） |
| 单请求读延迟（中位数） | 14.7 ms |
| 命中率（一天） | V4-Flash ≥94.1%；V4-Pro ≥96.2% |
| 命中率（一周） | V4-Flash 平均 ~95.0%（最低 92.0%）；V4-Pro 平均 97.6%（最低 96.3%） |
| 观测 TTL 下界 | API 至少 2.7 天、chatbot 至少 7.7 天 |

**集群级带宽（240 节点生产集群，后训练与评测并发）**：平均读 0.96 TiB/s、峰值 4.67 TiB/s；平均写 0.25 TiB/s、峰值 3.23 TiB/s；每 20 分钟写带宽会有一次约 3 TiB/s、持续约 6 秒的尖峰（checkpoint 写入）。

**应用 1：Smallpond 排序 110.5 TiB**：30 分 14 秒完成，3.66 TiB/min；期间 3FS 峰值读 1105.3 GiB/s、写 230.05 GiB/s（两副本下服务端聚合写 460.1 GiB/s）。50 个计算节点，每节点 192 物理核、2.2 TiB DRAM、1×200 Gbps NIC。

**应用 2：客户端 IO**：低并发读延迟约 350 µs（4 KiB）、约 1 ms（2 MiB）；并发足够时 POSIX AIO 与 USRBIO 都接近 23 GiB/s（接近客户端 200 Gbps NIC 上限），USRBIO 一般延迟更低、带宽更高；只读 open 970K ops/s；文件创建 69K files/s、删除 46.5K files/s、大文件 chunk 回收 780K chunks/s。

**KV Cache 读上下文长度分布（3 天窗口）**：V4-Flash(API) P50 14.3K / P90 165K / P99 483K / Max 1M；V4-Pro(API) P50 54.3K / P99 507K；V4-Flash(chat) P50 9.5K / P99 632K。

## 范式对比

- **对比内存缓存（DRAM/GPU 显存）**：论文的判据很直接——显存和内存装不下，只能放 SSD；3FS 的定位是「DRAM 缓存的低成本替代，吞吐高、容量大得多」。它不追单次访问延迟（14.7 ms 中位数 vs 内存级），追的是容量维持的命中率与 TTL（天级）。
- **对比专用 KV 存储系统（如 LMCache 类的「把 KV 当对象存」）**：3FS 直接把 KV 块当 chunk 复用现有分配器、批量 RPC、RocksDB 索引，**代价是引入了文件系统的元数据层，收益是运维面只有一套存储**。vnext 之后专用客户端又把它拉回到 chunk API 直连——按论文的说法，这一步是把「AI 负载已经不需要通用文件路径」的部分摘出来，通用文件接口留给别的任务。
- **对比 Lustre/GFS/HDFS 一类 HPC/大数据文件系统**：论文在 Related Work 里点了差异——3FS 同时提供高带宽与强一致（CRAQ），且不改 FUSE 内核路径。对 AI 负载的差异化优化（只读 open 不做事务、file-size 更新批处理）是这些系统不做的事。
- **对比 DeepSeek 自家 DeepInfer（本站 2026-12-01 条目）**：DeepInfer 讨论的是推理集群的算力账本（每卡每小时营收），3FS 讨论的是同一套服务的存储账本（命中率 × 容量 = 用户成本）。两篇合起来才是 DeepSeek 对「单位 token 成本」的完整拆解——一边压算力分配，一边压缓存未命中。
- **对比 Fire-Flyer AI-HPC（本站 2024-08-27 条目）**：旧论文把 3FS 放在 1 万张 PCIe A100 的训练系统里、和网络拥塞控制一起讨论，目标是最小化训练 I/O 瓶颈；vnext 这套论文的主角换成了**在线推理缓存**，数据量从 PiB 级到 EiB 级。同一套系统的重心从「训练供数」转到「在线服务」。

## 社区评价

- 中文技术媒体（IT之家 12-19、动察 Beating）的关注点集中在三个数字：日均 100 万亿 token、1 EiB、峰值 10.8 TiB/s；并普遍把「缓存留存 API 至少 2.7 天 / 聊天至少 7.7 天」当作最反直觉的点——它意味着长上下文的中间计算被当作可跨天复用的资产。
- 对 vnext 两项改动的解读一致：EC 是省空间（用校验块替代多份完整拷贝），专用客户端是省路径（绕开目录元数据直接读写数据块）。
- 也有评论指出发布节奏：12-18 只是把默认分支切到 vnext + 放论文，DeepSeek **没有就这次更新单独发公告**（多家媒体都写「未找到官方公告」）；同一周 DeepSeek 开了 3FS 仓库的 `vnext` 分支并配了 KVCache demo。
- 论文自己承认的短板被多家转述：为换吞吐，牺牲了小读写延迟，也不适合频繁创建/删除大量小文件。

## 可复用的工程经验

1. **先算「命中率提升 → 成本下降」的边际收益，再决定要不要买容量。** 论文给出 95% → 99% 对应约 57% 的用户成本下降（引自其内部测算），这条曲线决定了「专用缓存集群」这种看似浪费的架构其实划算。**做缓存系统时把这条边际曲线算出来，比争论缓存算法更有效。**
2. **缓存的可靠性可以按「可丢弃」重新设计。** KV Cache 不做主动恢复、只做降级读时的概率修复，理由是正确性不依赖它且热点会被重复访问自然修回来。这个判断只在「有 TTL 且会被 LRU 淘汰」的池子里成立——把恢复预算从缓存里撤掉，是把钱花在命中率上。
3. **让容量与推理集群解耦。** 缓存放在独立的 3FS 实例里，推理集群扩缩容不影响缓存容量，命中率因此在一周内保持平稳。**共享缓存池的稳定性来自「容量不变」这个架构约束，不来自调参。**
4. **用已有的失败信号做资源回收。** 零拷贝共享内存最难的是应用崩溃后的回收；3FS 直接复用 FUSE 的 FD 释放信号，省掉了独立检测机制。设计共享内存/零拷贝路径时，先找系统里现成的生命周期信号。
5. **为「正常期」和「故障后」分别设计负载均衡。** BIBD 静态布局同时满足「每个节点出现在同样多的 chain 里」和「每对节点共同出现的次数相同」。静态布局放弃了灵活性，换来的是客户端本地可算、故障后流量均匀——**如果客户端要自己做路由，静态布局省掉的元数据查询就是净收益。**
6. **元数据的性能瓶颈要按访问模式改语义，而不是加机器。** 只读 open 不持久化 FD（close 变 no-op）这一条把只读 open 抬到 970K ops/s；它换来的是放弃 POSIX 的 unlink 语义。改语义前要明确谁依赖那条语义。
7. **纠删码要「尽力而为」地引入。** 3FS 只把满的、30 分钟没被改写的 chunk 转 EC，半满和热 chunk 留复制；EC 转换由存储端驱动，状态原子地写在 chunk 元数据里。**增量引入 EC 的关键是允许同一个文件里两种编码共存。**
8. **副本与 EC 的取舍要按介质分开定。** SSD 两副本、HDD 三副本 + 8+3 EC，chunk 也从 100 KiB 量级改成 10 MiB 量级——HDD 每周坏约 5 块盘这个观测直接改变了冗余策略。**冗余级别应该由观测到的故障率决定，而不是统一规定。**

---

**引用边界说明：** 论文题目、摘要数字（100 万亿 token/天、约 1 EiB、100 PiB KV Cache、>10 TiB/s 读带宽）、设计三挑战、FUSE/元数据/数据放置的算法与参数（BIBD、4+2 与 8+2 EC、512 KiB 分成 8×64 KiB、30 分钟转换条件、32 KiB 块下限、CRAQ、chain version 校验）、集群与 KV Cache 的实测数字（0.96/4.67 TiB/s、0.25/3.23 TiB/s、每 20 分钟约 6 秒的 3 TiB/s 写尖峰、6.3/10.8 TiB/s、530/858 GiB/s、14.7 ms、94.1%/96.2% 与 95.0% / 97.6%、2.7 天 / 7.7 天 TTL、恢复 108 分钟与 25 TiB、Smallpond 110.5 TiB / 30m14s / 3.66 TiB/min）、Smallpond 与评测节点配置、KV Cache 块尺寸（440 KiB / 630 KiB / 5.64 MiB / 8.59 MiB / 112 KiB）、§7 讨论（SSD vs HDD、每周约 5 块盘故障、接收端 32 在途限制）均直接取自由 `raw.githubusercontent.com/deepseek-ai/3FS/vnext/docs/3fs_paper.pdf` 下载的 PDF 正文（2026-12-31 抓取，`pdftotext -layout` 提取）。README 的 vnext 分支说明（EC + 专用 KVCache 客户端、chunk API 直连）、240 节点集群硬件配置与 KVCache 段落数字与论文一致。专用客户端 API 细节（table、RDMA buffer 注册、BlobKey 的 key/root/depth、`withoutTouch`）来自 `src/client/kvcache/lib/README.md` 原文。**未披露/本文未引用**：论文没有给出 EC 带来的具体空间节省比例，也没有给出「95%→99% 降本 57%」这条测算的完整推导（论文引用的是内部测算，标记为 [9]）；开源代码里 `main` 与 `vnext` 的性能差异无独立基准。发布节奏（未单独发公告）来自 IT之家/动察 Beating 的报道口径。
