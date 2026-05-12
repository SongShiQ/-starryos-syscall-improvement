# StarryOS Syscall兼容性改进 - 行动手册

> 版本: v2.0
> 创建日期: 2026-05-12
> 状态: 执行中
> 参考来源: PR #235（测例基础设施）、PR #252（Docker开发+测例PR）、建议.txt（架构级指导）、GUIDE.md（测试框架规范）

---

## 0. 项目概览

| 项目 | 说明 |
|------|------|
| **项目名称** | StarryOS syscall 兼容性改进 |
| **当前阶段** | 任务一：以 1~2 个 syscall 为引导的改进 |
| **目标 syscall** | dup / dup2 / dup3 / fcntl / flock |
| **参考仓库** | tgoskits（主仓库）、linux-compatible-testsuit（参考测例） |
| **内核代码位置** | `tgoskits/os/StarryOS/kernel/src/syscall/fs/fd_ops.rs` |
| **测试用例位置** | `tgoskits/test-suit/starryos/normal/test-dup/` |
| **参考 PR** | `rcore-os/tgoskits#235`（测例基础设施）、`rcore-os/tgoskits#252`（Docker + test_pipe2） |

---

## 1. 开发准则（硬性约束）

### 1.1 文档化与 CI 闭环

- 所有技术讨论、设计决策必须转化为文档
- 维护最新的编译/测试/lint 命令
- 每完成一个原子功能必须触发完整闭环：

```
编译（cargo check）→ 测试（cargo xtask starry test）
→ Linter（cargo clippy）→ Formatter（cargo fmt）
```

### 1.2 上下文隔离墙

- 执行特定任务时，只读取与当前模块绝对相关的文件
- 禁止跨模块假设和全局扫描

### 1.3 TDD（测试驱动开发）

- 编写业务/内核逻辑代码之前，必须先编写测试用例
- 通过测试用例锁定预期行为后再实现功能

### 1.4 最小变更审计

- 禁止"顺手"重构周边代码
- 修改任何 `.rs` 或汇编文件前，必须先输出 **[Draft Diff]**
- 等待显式确认后才能输出最终代码

### 1.5 物理真理验证

- 逻辑正确 ≠ 硬件正确
- 完成定义：

1. 输出代码
2. 请求执行 `cargo check`
3. 请求执行 `cargo xtask starry test`
4. 根据反馈进行修正

### 1.6 状态机与不变性约束

- 列出每个核心操作的**不变性约束**
- 输出代码前自我审计是否破坏系统级不变性

#### 不变性约束清单（针对本任务的核心约束）

| ID | 约束 | 违反后果 |
|----|------|----------|
| I1 | 新 FD 必须是当前未使用的最小正整数 | libc 的 `fopen` 等依赖此语义 |
| I2 | dup 出的 FD 与原 FD 共享 FileLike（offset/O_APPEND 共享），独立 FD flags | POSIX 合规性 |
| I3 | close → Arc drop，最后一个 Arc 释放时才回收资源 | UAF / 内存泄漏 |
| I4 | execve → 关闭所有 CLOEXEC fd，保留非 CLOEXEC fd | 安全隔离 |
| I5 | 进程退出 → close_all_fds()，但 CLONE_FILES 共享的 FD_TABLE 跳过 | 父进程 fd 不丢失 |
| I6 | F_SETFD 修改 FileDescriptor.cloexec，不触碰 FileLike | 分层隔离 |
| I7 | F_SETFL 修改 FileLike.nonblocking，不修改 FD flags | 分层隔离 |
| I8 | flock 必须在 VFS Inode 级别上锁，不能在内核 Mutex 上阻塞调度器 | 内核死锁 |

---

## 2. 环境设置

### 2.1 当前环境状态

- **操作系统**: Windows 11
- **Shell**: PowerShell 7
- **开发工具状态**:
  - ✅ Git 已安装
  - ✅ PowerShell 7 可用
  - ✅ 仓库 `tgoskits/` 已克隆
  - ✅ 仓库 `linux-compatible-testsuit/` 已克隆
  - ❌ Rust 工具链未安装（rustc、cargo、rustup）
  - ❌ Docker 未安装
  - ❌ GCC 未安装

### 2.2 环境配置方案（推荐：Docker）

**推荐理由**：`ghcr.io/rcore-os/tgoskits-container:latest` 已预装所有工具链（Rust、QEMU、交叉编译器、e2fsprogs），同时避免 WSL2/NTFS 导致的 POSIX 权限和符号链接问题。

```bash
# Step 1: 用 GitHub PAT 登录 Docker
echo "<YOUR_GITHUB_PAT>" | docker login ghcr.io -u <YOUR_USERNAME> --password-stdin

# Step 2: 拉取镜像
docker pull ghcr.io/rcore-os/tgoskits-container:latest

# Step 3: 启动容器
# $(pwd) 指向 D:\project\starryos-syscall-improvement
docker run -it --name tgoskits-dev \
  -v "$(pwd)":/workspace \
  -w /workspace/tgoskits \
  ghcr.io/rcore-os/tgoskits-container:latest /bin/bash

# Step 4: 在容器内切换到 dev 分支并拉取最新
cd /workspace/tgoskits
git checkout dev
git pull origin dev
```

**备用方案**：本地安装 Rust 工具链 + QEMU（Windows 环境），或通过 WSL2 搭建 Linux 开发环境。

> **⚠️ 关键警告**：如使用 WSL2，**严禁**将代码仓库放在 `/mnt/c/` 或 `/mnt/d/`（NTFS 挂载点）下进行编译和构建 rootfs。必须将代码放在 WSL2 原生 Linux 文件系统（如 `~/workspace/`）内。

### 2.3 目录结构

```
D:\project\starryos-syscall-improvement/
├── ACTION_MANUAL.md                    # 本文件
├── dev_log/                            # 开发日志（按日期）
├── test_results/                       # 测试结果（按架构和日期）
├── tgoskits/                           # 主仓库（已克隆）
│   ├── os/StarryOS/kernel/src/syscall/ # 内核 syscall 实现
│   │   └── fs/fd_ops.rs               # dup/fcntl/flock 实现（目标修改文件）
│   └── test-suit/starryos/normal/     # StarryOS 测例目录
└── linux-compatible-testsuit/          # 参考测例（已克隆）
    └── tests/test_dup_v2.c             # dup/fcntl/flock 完整测例（参考源）
```

---

## 3. 任务分解

### 3.1 阶段划分

| 阶段 | 任务 | 预计时间 | 依赖 | 状态 |
|------|------|----------|------|------|
| P0 | Docker 环境搭建 | 1-2h | 无 | 待开始 |
| P0.5 | 架构分析与不变性审计 | 1-2h | P0 | 待开始 |
| P1 | 测试用例开发（独立 C case） | 4-6h | P0.5 | 待开始 |
| P2 | 测试执行与分析 | 2-3h | P1 | 待开始 |
| P3 | Bug 修复（Draft-First 协议） | 8-12h | P2 | 待开始 |
| P4 | 四架构 CI 验证 | 2h | P3 | 待开始 |
| P5 | PR 提交 | 1-2h | P4 | 待开始 |
| **总计** | | **19-27h** | | |

### 3.2 P0：Docker 环境搭建

- [ ] 安装 Docker Desktop for Windows
- [ ] 用 GitHub PAT 登录 ghcr.io
- [ ] 拉取 `ghcr.io/rcore-os/tgoskits-container:latest`
- [ ] 启动容器并验证工具链可用
- [ ] 在容器内切换到 `dev` 分支并 `git pull`

### 3.3 P0.5：架构分析与不变性审计

- [ ] 通读 `kernel/src/syscall/fs/fd_ops.rs` — dup/fcntl/flock 所有分支逻辑
- [ ] 通读 `kernel/src/file/mod.rs` — FD_TABLE、FileDescriptor、close_all_fds
- [ ] 通读 `kernel/src/syscall/task/clone.rs` — CLONE_FILES 共享 vs 深拷贝
- [ ] 通读 `kernel/src/syscall/task/execve.rs` — CLOEXEC fd 清理
- [ ] 通读 `kernel/src/syscall/task/exit.rs` — 进程退出时 fd 清理
- [ ] 输出三级映射关系图（FD 表 → Open File Table → VFS Inode）
- [ ] 对照 8 条不变性约束逐条审计当前代码

### 3.4 P1：测试用例开发

**方案**：独立 C case，直接位于 `test-suit/starryos/normal/test-dup/`（参照 PR #252 模式）

**目录结构**：

```
test-suit/starryos/normal/test-dup/
├── qemu-aarch64.toml
├── qemu-riscv64.toml
├── qemu-loongarch64.toml
├── qemu-x86_64.toml
└── c/
    ├── CMakeLists.txt
    ├── prebuild.sh
    └── src/
        ├── main.c               # 移植自 test_dup_v2.c（526 行，19 个 Part）
        └── test_framework.h     # 复刻自 linux-compatible-testsuit
```

**任务清单**：

- [ ] 创建 `test-suit/starryos/normal/test-dup/` 目录
- [ ] 创建 `c/`、`c/src/` 子目录
- [ ] 编写 `c/CMakeLists.txt`
- [ ] 编写 `c/prebuild.sh`（安装 musl-dev、gcc、binutils）
- [ ] 复刻 `test_framework.h`
- [ ] 移植 `main.c`（完整 19 个 Part，注意 PR #252 的 AI review 教训：fork 检查返回值、pipe 失败处理）
- [ ] 编写 `qemu-aarch64.toml`
- [ ] 编写 `qemu-riscv64.toml`
- [ ] 编写 `qemu-loongarch64.toml`
- [ ] 编写 `qemu-x86_64.toml`

### 3.5 P2：测试执行与分析

- [ ] Linux 基线验证（编译并运行 `test_dup_v2.c`）
- [ ] `cargo xtask starry rootfs --arch aarch64`
- [ ] `cargo xtask starry test qemu --arch aarch64 -c test-dup`
- [ ] 记录失败 case，对照预期失败矩阵分类

**预期失败矩阵**：

| Part | syscall | 预期 | 原因 |
|------|---------|------|------|
| 1-3 | dup/dup3 | ✅ | 完整实现 |
| 4 | fcntl F_DUPFD | ❌ | **已知 bug**：忽略 arg 参数 |
| 5 | fcntl F_DUPFD_CLOEXEC | ⚠️ | 可能受 Part 4 bug 影响 |
| 6 | F_SETFD / F_GETFD | ✅ | 完整实现 |
| 7 | F_SETFL O_NONBLOCK | ✅ | `set_nonblocking()` 已实现 |
| 8-10 | F_SETFL O_APPEND | ⚠️ | 清除逻辑需验证 |
| 11-14 | flock | ❌ | **`sys_flock` 是 stub** |
| 15-17 | F_SETLK / F_GETLK | ❌ | **F_SETLK 是 no-op stub** |
| 18 | F_GETFL | ✅ | 完整实现 |
| 19 | 负向测试 | ⚠️ | EBADF/EINVAL 可能不完整 |

### 3.6 P3：Bug 修复（Draft-First 协议）

**修复优先级**：

| 优先级 | Bug | 修复量 | 复杂度 | 预计时间 |
|--------|-----|--------|--------|----------|
| P0 | fcntl F_DUPFD 忽略 arg 参数 | ~10 行 | 低 | 1-2h |
| P3 | 负向测试错误码补齐 | ~20 行 | 低 | 1-2h |
| P1 | flock stub → 实现 | 需新增 | 中高 | 3-4h |
| P2 | F_SETLK stub → 实现 | 需新增 | 高 | 4-6h |

**修复流程**（每个 P 级重复执行）：

1. **[Draft Diff]** — 输出修改草案，标注文件路径和行号
2. **不变性审计** — 对照 8 条约束逐条检查
3. **等待确认** — 用户审核方案
4. **实施修改**
5. `cargo check -p starryos`
6. `cargo xtask starry test qemu --arch aarch64 -c test-dup`
7. `cargo clippy -p starryos`
8. `cargo fmt -p starryos`
9. 记录 `dev_log`

**P0 修复草案** — fcntl F_DUPFD 忽略 arg：

```
文件: kernel/src/syscall/fs/fd_ops.rs
位置: sys_fcntl() F_DUPFD 分支

当前逻辑: dup_fd(fd, cloexec) 忽略 arg 参数
修复方案: 
  接收 uctx.arg2() 作为最小 fd 值 (min_fd)
  在 FD_TABLE 中查找 >= min_fd 的最小可用 fd

不变性审计:
  - I1: 返回的 fd >= arg 且为当前最小
  - I2: 新 fd 与原 fd 共享 FileLike
  - I3: 不泄漏 Arc
```

**注意**：P1（flock）和 P2（F_SETLK）如实施过重，可在本轮 PR 中暂标记为 "known limitation"，在测例中使用条件跳过，后续 PR 分步攻克。

### 3.7 P4：四架构 CI 验证

- [ ] `cargo clippy -p starryos`
- [ ] `cargo fmt -p starryos --check`
- [ ] `cargo xtask starry test qemu --arch aarch64 -c test-dup`
- [ ] `cargo xtask starry test qemu --arch riscv64 -c test-dup`
- [ ] `cargo xtask starry test qemu --arch loongarch64 -c test-dup`
- [ ] `cargo xtask starry test qemu --arch x86_64 -c test-dup`
- [ ] 完整回归：`cargo xtask starry test qemu --arch aarch64`

### 3.8 P5：PR 提交

- [ ] `git checkout dev && git pull origin dev`
- [ ] 创建 feature 分支：`feat/starry-dup-fcntl-test`
- [ ] 提交测例文件 + 内核修复文件
- [ ] 撰写 PR 描述（见 6.2 节模板）
- [ ] 提交 PR 到 `rcore-os/tgoskits:dev`
- [ ] 监控 CI 结果
- [ ] 响应 reviewer 反馈

---

## 4. 执行流程

### 4.1 原子功能执行流程

```
1. 明确任务范围
2. 读取相关文件（上下文隔离）
3. 输出 [Draft Diff]（如需修改）
4. 等待确认
5. 实施修改
6. 执行 CI 闭环：
   - cargo check
   - cargo clippy
   - cargo fmt
   - cargo xtask starry test
7. 记录结果到 dev_log/
8. 更新 ACTION_MANUAL.md 任务状态
```

### 4.2 Bug 修复流程

```
1. 发现测试失败
2. 分析失败原因（对比 Linux 基线）
3. 定位内核代码
4. 分析根本原因
5. 输出 [Draft Diff]（标注文件路径和行号）
6. 不变性约束审计（对照 I1-I8）
7. 等待确认
8. 实施修复
9. cargo check → 测试 → clippy → fmt
10. 更新文档
```

---

## 5. 验证流程

### 5.1 Linux 基线验证

```bash
cd /workspace/linux-compatible-testsuit
gcc -static -o build/test_dup_v2 tests/test_dup_v2.c
./build/test_dup_v2
# 预期：19 Parts 全部通过
```

### 5.2 StarryOS 单架构验证

```bash
cd /workspace/tgoskits
cargo xtask starry rootfs --arch aarch64
cargo xtask starry test qemu --arch aarch64 -c test-dup
```

### 5.3 四架构验证

```bash
cargo xtask starry test qemu --arch aarch64 -c test-dup
cargo xtask starry test qemu --arch riscv64 -c test-dup
cargo xtask starry test qemu --arch loongarch64 -c test-dup
cargo xtask starry test qemu --arch x86_64 -c test-dup
```

### 5.4 CI 检查

```bash
cargo check -p starryos
cargo clippy -p starryos
cargo fmt -p starryos --check
cargo xtask starry test qemu --arch aarch64    # 完整回归
```

---

## 6. 文档要求

### 6.1 必须维护的文档

- `ACTION_MANUAL.md`：本文件（任务状态实时更新）
- `dev_log/`：开发日志（按日期，记录每个原子操作的结果）
- `test_results/`：测试结果（按架构和日期，记录通过/失败矩阵）

### 6.2 PR 描述模板（参照 rcore-os/tgoskits#219）

```markdown
## Bug 描述

[描述发现的 bug]

## 根本原因分析

[分析 bug 的根本原因]

## Fix 描述

[描述修复方案，标注修改的文件和行号]

## 测试计划

[列出测试用例和测试结果，标记架构]

## 代码说明

- 新增文件：
- 修改文件：
```

---

## 7. 风险管理

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| Docker 镜像拉取失败 | 高 | 配置代理，或使用 WSL2 备用方案 |
| 测例移植后测试大面积失败 | 中 | 先比对 Linux 基线，按优先级分步修复 |
| flock / F_SETLK 实现复杂度过高 | 中 | 标记为 known limitation，后续 PR 处理 |
| Copilot AI review 提出大量问题 | 低 | 参照 PR #252 的经验，提前处理常见问题 |
| Reviewer 要求将测例加入 grouped case | 低 | 按 reviewer 要求调整（独立 case 转 grouped 成本低） |

---

## 8. 最终文件变更清单

### 新增文件

```
test-suit/starryos/normal/test-dup/
├── qemu-aarch64.toml
├── qemu-riscv64.toml
├── qemu-loongarch64.toml
├── qemu-x86_64.toml
└── c/
    ├── CMakeLists.txt
    ├── prebuild.sh
    └── src/
        ├── main.c              # ~500 行，19 Parts
        └── test_framework.h    # ~50 行
```

### 可能修改的文件

```
os/StarryOS/kernel/src/syscall/fs/fd_ops.rs   # F_DUPFD 修复（~10 行）
os/StarryOS/kernel/src/file/mod.rs             # 如需要新增 flock 锁结构
```

---

## 9. 成功标准

### 9.1 功能标准

- [ ] 测试用例成功移植到 `test-suit/starryos/normal/test-dup/`
- [ ] P0 级 bug（F_DUPFD 忽略 arg）修复并验证
- [ ] 测试用例在 4 个架构上运行通过（已知限制可跳过）
- [ ] CI 闭环验证通过

### 9.2 文档标准

- [ ] ACTION_MANUAL.md 任务状态实时更新
- [ ] 开发日志记录每个原子操作
- [ ] PR 描述清晰完整

### 9.3 流程标准

- [ ] 遵循所有开发准则
- [ ] 每个原子功能都经过 CI 闭环
- [ ] 所有内核修改都有 [Draft Diff]

---

## 10. 执行顺序总览

```
P0: Docker 环境搭建
  → P0.5: 架构分析 + 三级映射图 + 不变性审计
    → P1: 测试用例开发（19 Part 一次性写完）
      → P2.1: Linux 基线验证
        → P2.2: StarryOS aarch64 测试 → 记录失败矩阵
          → P3.P0: 修复 F_DUPFD（Draft Diff → 确认 → 实施 → 验证）
            → P2.2: 重新测试 → 记录余下失败
              → P3.P3: 补齐负向测试错误码
                → P4: 四架构 CI 验证
                  → P5: 提交 PR
```

---

## 11. 变更记录

| 日期 | 版本 | 变更内容 | 作者 |
|------|------|----------|------|
| 2026-05-12 | v1.0 | 初始版本创建 | Agent |
| 2026-05-12 | v1.1 | 添加环境状态信息和配置选项 | Agent |
| 2026-05-12 | **v2.0** | **重构：基于代码架构分析和参考示例全面优化执行计划** | Agent |

**v2.0 变更说明**：
- 新增 **1.6 不变性约束清单**（I1-I8，基于建议.txt 建议）
- 环境方案改为 **Docker 优先**（参照 PR #252）
- 测试用例改为 **独立 C case**（参照 PR #252，位于 `normal/test-dup/`）
- 新增 **P0.5 架构分析与不变性审计**阶段（不可跳过）
- 引入 **预期失败矩阵**（基于对 `fd_ops.rs` 代码的实际分析）
- 修复优先级改为 **P0 先行**（F_DUPFD 修复简单高效）
- 新增 **PR #252 的 Copilot AI Review 教训总结**到测试代码编写要求

---

## 12. 附录

### 12.1 参考链接

- [tgoskits 仓库](https://github.com/rcore-os/tgoskits)
- [linux-compatible-testsuit](https://github.com/rcore-os/linux-compatible-testsuit)
- [StarryOS 测试指南 GUIDE.md](https://github.com/rcore-os/tgoskits/blob/dev/test-suit/starryos/GUIDE.md)
- [syscall 优先级列表](https://github.com/rcore-os/linux-compatible-testsuit/blob/dev/docs/starryos_syscall_priority.md)
- [PR #235 — 测例基础设施](https://github.com/rcore-os/tgoskits/pull/235)
- [PR #252 — test_pipe2 Docker 开发参考](https://github.com/rcore-os/tgoskits/pull/252)
- [tgoskits-container 镜像](https://github.com/rcore-os/tgoskits/pkgs/container/tgoskits-container)

### 12.2 三级映射关系图

```
int fd (用户态)
  │
  ▼
┌─────────────────────────────────────────────┐
│ FD_TABLE[fd] = FileDescriptor              │  ← F_SETFD / F_GETFD
│   .cloexec: bool                           │    作用于 FD 表条目
│   .inner: Arc<dyn FileLike>  ◄── Arc::clone│    独立于其他 dup fd
└─────────────────────┬───────────────────────┘
                      │  dup 共享同一个 Arc
                      ▼
┌─────────────────────────────────────────────┐
│ Arc<dyn FileLike> — Open File Table         │  ← F_SETFL / F_GETFL
│   .open_flags()    → O_RDONLY/O_RDWR/O_APPEND│    作用于 FileLike
│   .nonblocking()   → O_NONBLOCK             │    共享于所有 dup fd
│   .set_nonblocking()                        │
└──────────────┬──────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────┐
│ VFS Inode / Socket / Pipe / ...             │  ← flock / F_SETLK
│   文件级锁状态                               │    作用于底层对象
│   跨进程可见                                 │
└─────────────────────────────────────────────┘
```

### 12.3 关键命令速查

```bash
# Docker 环境
docker pull ghcr.io/rcore-os/tgoskits-container:latest
docker run -it --name tgoskits-dev -v "$(pwd)":/workspace -w /workspace/tgoskits ghcr.io/rcore-os/tgoskits-container:latest /bin/bash

# 环境准备
cargo xtask starry rootfs --arch aarch64

# 运行测试
cargo xtask starry test qemu --arch aarch64 -c test-dup

# CI 检查
cargo check -p starryos
cargo clippy -p starryos
cargo fmt -p starryos --check

# 完整回归
cargo xtask starry test qemu --arch aarch64
```

### 12.4 QEMU TOML 模板（参考）

```toml
args = [
    "-nographic",
    "-device", "virtio-blk-pci,drive=disk0",
    "-drive", "id=disk0,if=none,format=raw,file=${workspace}/tmp/axbuild/rootfs/rootfs-<arch>-alpine.img",
]
shell_prefix = "root@starry:"
shell_init_cmd = "/usr/bin/test-dup"
success_regex = ["(?m)^All tests passed!\\s*$"]
fail_regex = ['(?i)\bpanic(?:ked)?\b']
timeout = 120
```

### 12.5 CMakeLists.txt 模板

```cmake
cmake_minimum_required(VERSION 3.20)
project(test-dup C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

add_executable(test-dup src/main.c)
target_include_directories(test-dup PRIVATE src)
target_compile_options(test-dup PRIVATE -Wall -Wextra -Werror)

install(TARGETS test-dup RUNTIME DESTINATION usr/bin)
```
