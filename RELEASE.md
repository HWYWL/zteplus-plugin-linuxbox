# v1.3.0 发布说明

LinuxBox 一体化插件首次发布至 ZTEPlus 社区插件市场（`id: linuxbox`，`revision: 2`）。

## 主要特性

- **一个安装包，六个子模块**：概览、文件管理、终端、定时任务、运行环境、子系统，顶部导航一键切换；六个子模块运行在同一 Go 进程内（独立回环 HTTP 服务 + iframe），单包约 5.83 MiB，常驻 RSS 约 13–18 MB。
- **概览**：CPU / 内存 / 温度 / 网口 / 运行时长、CPU/内存/吞吐趋势、系统与存储挂载、进程 Top、插件与宿主状态；支持 U 盘 ext4 格式化与重启后 ext4 自动挂载巡检；温度支持 `thermal` / `hwmon` 与中兴原厂 `/proc/tempsensor` 回退（星云 MAX 实测 58–59 °C）。
- **文件管理 / 终端 / 定时任务**：目录浏览、上传下载、搜索、权限修改；WebSocket 交互终端（多标签、字号、快捷按键、自动加载运行环境 PATH）；`@every` / cron 定时任务与执行日志。
- **运行环境**：一键安装 Python、Node.js、Go、Rust、Zig、Java、Deno、Bun、LuaJIT、PHP、BusyBox 等运行时到数据盘，卡片网格 + 详情面板、版本切换、镜像源与只读根目录适配。
- **子系统**：Alpine、Ubuntu、Debian、Fedora、Rocky Linux、openEuler、Anolis OS 等发行版一键安装到数据盘，独立 netns + veth + DHCP、SSH、cgroup 资源限制、主机名、备份恢复、开机自启。
- **宿主环境一键修复**：原厂固件缺少 `ip-full`、`udhcpc`、cgroup2 控制器时，子系统页点击「修复宿主环境」自动下载并校验 Alpine 组件到状态目录（内嵌 musl 加载器），无需重启、不改只读根目录；cgroup 限制自动回退 v1，`lan_if` 自动适配 `br0`。
- **root 密码同步修复**：原厂固件 UID 0 账户被改名（如 `Z500_w9bZ`）时，root 密码留空将按 `/etc/passwd` 中 UID 0 账户同步路由器管理员密码；也可在页面单独设置。
- **界面**：原生 ZTEPlus 风格、亮/暗色自适应、390px 移动端适配、无内联脚本、无外部 CDN 依赖。

## 真机验证

- 设备：中兴星云 MAX（ZXSLC SR1010，aarch64，2×ZX279133，512 MB RAM，内核 5.4.196，ZTEPlus 2.4.0，固件 V1.0.0.2B7.8000）。
- 六个标签页、文件上传/读取/删除、终端命令回显、定时任务、运行环境 Python 安装/调用、子系统一键宿主修复（约 2.9 s）、Alpine / Ubuntu 26.04.1 子系统安装与启动（独立 IP、SSH 登录）、cgroup v1 资源限制、U 盘 ext4 自动挂载均实测通过。
- 子系统与统一插件单元测试全 PASS；`gofmt` / `go vet` / `GOOS=linux GOARCH=arm64 go vet` 干净。

## 校验与签名

- 包体：`linuxbox-arm64.rpkg` — **6,113,280 B**（5.83 MiB）
- sha256：`159bf582fa711e1075834cd7009c8dadf6484189df190dcec315c097b29f3749`
- 公钥文件：`linuxbox.pub` — `rpkg-v1-public 457b0889dce23ceae12996a252a12e3891e554d592008e4988794e94ced82444`
- `publisher`：`50adf41f02f41c00aaa013971cb99189eaf1594f23bb0cfca85c7fc0be1c5a77`
- 签名：Ed25519（RPKG v1）；已通过 ZTEPlus 官方 `tools/verify_rpkg.py` 离线校验（`signature_status: verified`）。

附件：`linuxbox-arm64.rpkg`、`linuxbox.pub`、`SHA256SUMS.txt`。

## 安装

- ZTEPlus 控制台 → **插件 → 社区插件市场** → 搜索 `LinuxBox` 或粘贴 `https://github.com/HWYWL/zteplus-plugin-linuxbox` → 安装。
- 或下载 `linuxbox-arm64.rpkg` 后在「插件 → 导入 .rpkg」本地导入（同 `id` 重复导入即升级）。
- 适用：ZTEPlus `v2.1.0+`（已测 2.4.0）、ARM64 完整版宿主；`/Plugin` 需保留 ≥ 2.5 MiB 可用空间。

## 使用提示

- 子系统与运行环境请选择可写数据盘（如已格式化 ext4 的 `/mnt/usb1_1`）。
- 子系统页「宿主环境」如有缺失项，直接点击「修复宿主环境」即可（需宿主可访问 Alpine 源）。
- 更多说明（功能、截图、源码构建与签名流程、已知限制）见 [README.md](README.md)。
