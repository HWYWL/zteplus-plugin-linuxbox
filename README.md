# ZTEPlus LinuxBox（`linuxbox`）

> **路由器上的运行环境一键安装与独立 Linux 子系统**：支持 Python / Node.js / Go / Java 等运行时与 Alpine / Ubuntu / Debian / Fedora 等发行版；同时内置概览监控、文件管理、Web 终端与定时任务。
>
> 面向 [ZTEPlus](https://github.com/MiohalationM/zteplus) 插件市场的独立发布仓库（Topic `zteplus-plugin` / `zteplus-cat-tools`），可在 ZTEPlus 控制台「插件 → 社区插件市场」直接搜索、验签与一键安装更新。

- **一键安装**：ZTEPlus Web 控制台 → **插件 → 社区插件市场** → 搜索 `LinuxBox` / `linuxbox`，或直接粘贴本仓库链接 `https://github.com/HWYWL/zteplus-plugin-linuxbox` → 安装 Latest Release
- **手动安装**：[GitHub Releases](https://github.com/HWYWL/zteplus-plugin-linuxbox/releases/latest) 下载 `linuxbox-arm64.rpkg` 与公钥 `linuxbox.pub`，在「插件 → 导入 .rpkg」本地导入
- **发布者公钥**：`rpkg-v1-public 457b0889dce23ceae12996a252a12e3891e554d592008e4988794e94ced82444`
- **源码仓库**：[HWYWL/LinuxBox](https://github.com/HWYWL/LinuxBox) `zte` 分支的 [`zte/linuxbox`](https://github.com/HWYWL/LinuxBox/tree/zte/zte/linuxbox)（本仓库用于发布、文档与市场分发）

---

## 界面预览

| 概览（真实中兴星云 MAX / ZX279133） | 文件管理 |
| --- | --- |
| ![概览](docs/screenshots/overview.png) | ![文件管理](docs/screenshots/files.png) |

| 终端 | 运行环境 |
| --- | --- |
| ![终端](docs/screenshots/terminal.png) | ![运行环境](docs/screenshots/runtime.png) |

| 子系统（宿主环境已就绪 + Ubuntu 26.04.1 运行中） | 宿主环境一键修复（进行中） |
| --- | --- |
| ![子系统](docs/screenshots/subsystem.png) | ![宿主修复](docs/screenshots/hostfix-running.png) |

| 移动端自适应（390px） |
| --- |
| <img src="docs/screenshots/mobile.png" alt="移动端" width="360"> |

> 截图均来自真实设备（中兴星云 MAX / ZXSLC SR1010，ZTEPlus 2.4.0，固件 V1.0.0.2B7.8000），除宿主修复进度截图外均为真实运行状态。

## 功能一览

一个插件包集成六个子模块，页面顶部导航一键切换；六个子模块以独立回环 HTTP 服务运行在**同一 Go 进程**内，共享一份 Go 运行时，各自保留独立前端与接口：

| 子模块 | 能力 |
| --- | --- |
| **概览** | CPU / 内存 / 温度 / 网口速率 / 运行时长、CPU 与内存趋势、网口吞吐趋势、系统信息（机制/内核/型号）、存储挂载（含 `/Plugin`、U 盘与 ext4 格式化）、进程 Top、插件与宿主状态、温度传感器、内存级历史采样（2s 自动刷新） |
| **文件管理** | 目录浏览（权限列、软链、大小、修改时间）、搜索、新建文件/文件夹、上传、下载、重命名、删除、权限修改；快捷入口（起始目录、临时目录、配置目录、外挂、插件数据、USB 存储） |
| **终端** | 基于 WebSocket 的交互式终端（BusyBox `ash`），多标签、字号调节、快捷按键（Esc/Tab/Ctrl 组合/方向键）；自动加载运行环境写入的 PATH 与 `env.sh`，运行环境重装后可热更新生效 |
| **定时任务** | 新建/编辑/启停/删除定时任务，支持 `@every` 与 crontab 表达式、立即运行、查看执行输出与 `rc`；状态持久化，重启后恢复调度 |
| **运行环境** | 一键安装 Python、Node.js、Go、Rust、Zig、Java、Deno、Bun、LuaJIT、PHP、BusyBox 等开发运行时与工具到数据盘；组件卡片网格 + 详情面板、版本切换、组件卸载、镜像源/离线地址、只读根目录适配（环境文件写数据盘并在终端自动加载） |
| **子系统** | 把 Linux 发行版（Alpine、Ubuntu、Debian、Fedora、Rocky Linux、openEuler、Anolis OS 等）安装到数据盘，独立 netns + veth + DHCP 获取局域网 IP，自带 SSH（root 密码留空时自动使用路由器管理员密码）、资源限制（cgroup v2，缺失 memory/cpu 控制器时自动回退 cgroup v1）、主机名、开机自启项、快照备份与恢复、重装/切换系统、**宿主环境一键修复** |

### 为中兴原厂固件做的适配

| 场景 | 处理方式 |
| --- | --- |
| 根文件系统只读 | 所有状态、缓存、运行时与子系统数据均写入 `${RPKG_DATA_DIR}` 或数据盘，不写 `/`；运行环境的环境脚本写数据盘，由终端自动加载 |
| 缺少 `ip-full`、`udhcpc`、cgroup2 memory/cpu 控制器 | 子系统页「宿主环境」提供**修复宿主环境**按钮：从 Alpine 源下载并校验 7 个包（`iproute2-minimal`、`busybox-static` 与依赖库）到 `<状态目录>/hostfix`，内嵌 musl 加载器，前置 PATH 并尝试挂载 cgroup2；无需重启、不改只读根目录，模块重载自动恢复 |
| cgroup v2 只有 `pids` 控制器 | 资源限制自动回退 cgroup v1（`/sys/fs/cgroup/{memory,cpu}/linuxbox` 写入内存上限与 CPU 配额并迁移进程），页面显示实际生效值 |
| 局域网网桥为 `br0` 而非 `br-lan` | 启动时优先采用 `RPKG_LAN_BRIDGE`，否则按 `RPKG_LAN_IP` 反查承载接口，自动适配原厂网桥 |
| 原厂把 UID 0 账户改名（如 `Z500_w9bZ`） | 子系统 root 密码留空时按 `/etc/passwd` 中 UID 0 账户读取 `/etc/shadow` 哈希并同步，不再依赖 `root` 用户名 |
| U 盘 exFAT 重启后原厂不挂载 ext4 | 主进程后台巡检未挂载的 ext4 USB 分区，自动挂到 `/mnt/usbN_P`；拔出时清理残留挂载 |
| 原厂网络接口为 `exfat` / `noexec` | 运行环境安装前预检目标盘可执行性并提示；概览页支持把 `/mnt` 下 USB 分区格式化为 ext4 |
| 原厂未注册 `thermal` / `hwmon` 温度传感器 | 概览温度自动回退读取 `/proc/tempsensor` 的 `temper value`（传感器名 `SoC`，source=`proc`；星云 MAX 实测 58–59 °C） |

## 系统要求与兼容性

| 项 | 要求 / 说明 |
| --- | --- |
| 宿主 | ZTEPlus `v2.1.0+`（`min_host_version: 2.1.0`；已实测 `2.4.0`） |
| 架构 | `arm64`（aarch64）；无 armv5 / Lite 单槽变体 |
| 空间 | 包体约 **5.83 MiB**（6,113,280 B）；解压后约 6.1 MB，另加数据目录；内置 `/Plugin` 保留 ≥ 2.5 MiB 安全底线，大文件与子系统 rootfs 请放到数据盘 / U 盘 |
| 内存 | 主程序常驻 RSS 约 13–18 MB（实测）；`manifest.memory_mb: 128` |
| 已验证设备 | 中兴星云 MAX（ZXSLC SR1010，2×Cortex-A53 ZX279133，512 MB RAM，内核 5.4.196，ZTEPlus 2.4.0，固件 V1.0.0.2B7.8000，`/Plugin` 40 MB + `/mnt/usb1_1` ext4） |
| 子系统 | 需要可写数据盘（ext4/f2fs 等）；在线安装需宿主可访问发行版镜像源 / Alpine 源 |
| 运行环境 | 建议目标盘支持可执行权限（如 ext4；`noexec` 的 exFAT 会在页面提示）；下载需访问对应镜像/GitHub |

## 安装与升级

1. **社区插件市场**：ZTEPlus 控制台「插件 → 社区插件市场」搜索 `LinuxBox`，或粘贴本仓库链接打开 Latest Release，市场会按本机架构与 `/Plugin` 剩余空间选择 `linuxbox-arm64.rpkg`，并自动使用 Release 中的 `linuxbox.pub` 验签。
2. **本地导入**：下载 `linuxbox-arm64.rpkg` 后，在「插件 → 导入 .rpkg」拖入安装；同 `id` 重复导入即为升级（保留配置与数据）。
3. **升级**：后续版本保持 `id: linuxbox` 并严格递增 `manifest.revision`，市场会提示更新。

安装完成后插件自动启动并开启自启；在插件卡片点击「打开界面」进入 LinuxBox，顶部导航切换六个子模块。

## 校验与签名

本仓库 Release 中的插件包使用 Ed25519 签名（RPKG v1 约定：`rpkg-v1\n` + `manifest.json` 原始字节；`manifest.publisher` 为 32 字节公钥的 SHA-256）：

- 公钥文件 `linuxbox.pub`：`rpkg-v1-public 457b0889dce23ceae12996a252a12e3891e554d592008e4988794e94ced82444`
- `publisher`：`50adf41f02f41c00aaa013971cb99189eaf1594f23bb0cfca85c7fc0be1c5a77`
- `linuxbox-arm64.rpkg` sha256：`159bf582fa711e1075834cd7009c8dadf6484189df190dcec315c097b29f3749`（与 Release 上的 `SHA256SUMS.txt` 一致）

使用 ZTEPlus 官方离线校验工具核验（不会解压或执行包内容）：

```bash
# 从 ZTEPlus 仓库获取 tools/verify_rpkg.py 与 tools/ed25519_pure.py 后
python3 -I tools/verify_rpkg.py --in linuxbox-arm64.rpkg --pub linuxbox.pub
# 期望输出包含 "signature_status": "verified" 与 "publisher": "50adf41f..."
```

## 从源码构建与签名

源码位于主仓库 [`HWYWL/LinuxBox`](https://github.com/HWYWL/LinuxBox) 的 `zte` 分支：

```bash
git clone -b zte https://github.com/HWYWL/LinuxBox.git
cd LinuxBox/zte/linuxbox

# 1) 首次生成发布者密钥（默认写入 ~/.zteplus-plugin-linuxbox/publisher.key，不会进入仓库）
python3 build.py --keygen

# 2) 构建并签名（默认读取上述私钥；也可用 --key 或环境变量 RPKG_KEY 指定）
python3 build.py
# 产物：dist/linuxbox-arm64.rpkg、dist/linuxbox.pub、dist/SHA256SUMS.txt

# 3) 可选：指定公钥核对、强制未签名构建
python3 build.py --pub ~/.zteplus-plugin-linuxbox/publisher.pub
python3 build.py --no-sign
```

签名流程已集成在 `zte/linuxbox/build.py` 与 `rpkg_sign.py`（纯标准库 Ed25519）：构建时把公钥摘要写入 staging `manifest.json` 的 `publisher` 字段，对 `rpkg-v1\n` + 该原始字节签名并写入 `signature.sig`，同时输出 `linuxbox.pub`；**私钥不进仓库、不进 Release**，请妥善备份。

## 仓库结构

```
zteplus-plugin-linuxbox/
├── README.md                  # 本文件
├── RELEASE.md                 # 当前版本发布说明（GitHub Release 正文）
├── LICENSE                    # MIT
├── manifest.json              # 与插件源码一致的清单（publisher 在构建签名时注入）
├── linuxbox.pub               # 发布者公钥
└── docs/screenshots/          # 真机界面预览截图
```

## 已知限制

- 仅支持 ARM64 完整版 ZTEPlus 宿主，不支持 Lite / ARMv5 单槽机型。
- 宿主环境一键修复依赖宿主可访问 Alpine 镜像源（清华 / 官方 CDN / 阿里云自动回退）；完全离线环境不可用，若宿主内核完全没有 veth 也无法通过该功能补齐。
- 子系统 rootfs 与运行环境组件体积较大，需要可写数据盘；子系统 SSH 依赖宿主网络与防火墙放行。
- 插件内多数运行时/子系统镜像下载来自第三方源，网络不可达时页面会给出失败原因与重试入口。
- 已实测设备为星云 MAX（SR1010）与 ZTEPlus 2.4.0；其他机型/固件版本可能存在接口或网桥命名差异，欢迎反馈。

## 许可与致谢

- 本项目采用 [MIT License](LICENSE)。
- 底层宿主与插件协议来自 [ZTEPlus](https://github.com/MiohalationM/zteplus)；运行环境与子系统安装的第三方组件遵循各自许可证。
- 作者：一叶秋枫（HWYWL）
