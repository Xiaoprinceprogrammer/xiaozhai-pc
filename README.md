# 小帅小智电脑助手

Windows 桌面语音助手：说一句话就能操作电脑。语音识别、语义理解、工具决策全部在**智控台**完成，本机只负责"听、说、做"。

基于小智（xiaozhi）WebSocket 协议 + MCP，可接自建智控台（[xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) 0.9.8）或官方 xiaozhi.me。

---

## 界面截图

| 对话 | 语音 |
|---|---|
| ![对话](screenshots/screen-01.png) | ![语音](screenshots/screen-02.png) |

| 工具 | 协议 |
|---|---|
| ![工具](screenshots/screen-03.png) | ![协议](screenshots/screen-04.png) |

![工具工坊](screenshots/screen-05.png)
## 特性

- **语音 + 文本双通道**：说话或打字都能触发工具执行
- **66 个本机工具**：应用、窗口、键鼠、文件、系统、截图、媒体、记忆、天气、自定义工坊
- **实时打断（barge-in）**：播放中开口即停，约 0.4 秒响应
- **双模式互不干扰**：自建走 MCP 接入点，官方走设备端 MCP，切换时断开旧连接再连新的
- **工具全部由服务端决策**：客户端不含任何"该调哪个工具"的本地规则
- **零依赖部署**：PyInstaller onedir 打包，解压即用，exe 已签名
- **运营后台**：在线统计、公告下发、版本/强制更新、单机停用，SQLite / MySQL 双支持

---

## 下载

- 最新发布版：Releases → 小帅小智电脑助手.zip（解压即用，无需安装）
- 首次运行请右键 **以管理员身份运行**
- exe 已做 Authenticode 签名
## 系统要求

| 项目 | 要求 |
|---|---|
| 系统 | Windows 10 / 11 x64 |
| 权限 | 管理员（控制 UWP 应用与模拟输入必需） |
| 运行时 | 无需安装 Python |
| 网络 | 可访问所配置的智控台 |

---

## 快速开始

### 1. 运行

解压后右键 `小帅小智电脑助手.exe` → **以管理员身份运行**。

### 2. 配置（协议页）

**自建智控台**

```yaml
接入方式:     自建智控台
服务端地址:   ws://<HOST>:8900/xiaozhi/v1/
访问令牌:     (留空)
设备码:       (留空 = 自动取网卡 MAC；可手填固定)
接入点地址:   ws://<HOST>:8004/mcp_endpoint/mcp/?token=<TOKEN>
```

`<TOKEN>` 从智控台「智能体 → 编辑功能 → MCP接入点」复制，客户端点「从剪贴板填入」会自动替换主机名。

**官方 xiaozhi.me**

```yaml
接入方式:     官方测试服
服务端地址:   wss://api.tenclass.net/xiaozhi/v1/
访问令牌:     点「① 自动获取令牌」
```

保存：点「保存并应用」。此时**不会自动开麦**，只写配置。

### 3. 设备绑定（自建首次）

首次连接日志会给出 6 位激活码：

```
stt: 请登录控制面板，输入 504102，绑定设备
```

智控台 → 设备管理 → **6位验证码绑定** → 输入该码。

### 4. 使用

点「开始说话」（F2）后直接说：

```
电脑现在怎么样
打开记事本
把音量调到三十
截个屏
```

或在底部输入框打字，同样会触发工具。右侧「工具动态」显示每次调用及耗时。

---

## 工作模式

| 模式 | 工具通道 | 工具注册时机 |
|---|---|---|
| 自建 | MCP 接入点（WS，默认 8004） | 连接前注册，清单就绪后才开麦 |
| 官方 | 设备端 MCP（随语音通道 `tools/list`） | 握手后由服务端拉取 |

切换模式 → 保存并应用 → 断开旧连接 → 按新配置连接。

---

## 工具清单（部分）

| 分类 | 工具 |
|---|---|
| 应用 | `open_app` `close_app` `list_apps` `open_url` `open_special` `list_running` `focus_app` |
| 窗口 | `list_windows` `active_window` `activate_window` `minimize_window` `maximize_window` `restore_window` `close_window` `snap_window` `set_topmost` `move_window` |
| 输入 | `type_text` `press_keys` `move_mouse` `click` `drag` `scroll` `mouse_position` |
| 文件 | `list_dir` `read_file` `write_file` `make_dir` `move_path` `copy_path` `delete_path` `search_files` `disk_usage` `disk_all` `open_path` `special_folders` |
| 系统 | `get_status` `get_volume` `set_volume` `change_volume` `mute` `set_brightness` `lock_screen` `sleep_pc` `shutdown` `restart` `cancel_power` `screen_off` `screen_size` `run_command` `run_powershell` `which` `env_var` |
| 截图 | `screenshot` `look_at_screen` `look_screen` `look_image` |
| 媒体 | `media_control` |
| 记忆 | `remember` `recall` |
| 天气 | `get_weather` |
| 工坊 | `create_tool` `update_tool` `delete_tool` `list_tools` |

工具名在智控台侧统一带 `self_pc_` 前缀。

---

## 配置文件

程序目录下 `config.yaml`，关键项：

```yaml
xiaozhi:
  mode: self              # self / official / auto
  url: "ws://192.168.1.10:8900/xiaozhi/v1/"
  token: ""
  device_id: ""           # 留空自动取网卡 MAC
  url_self: "ws://192.168.1.10:8900/xiaozhi/v1/"
  url_official: "wss://api.tenclass.net/xiaozhi/v1/"

mcp_endpoint:
  enabled: true
  url: "ws://192.168.1.10:8004/mcp_endpoint/mcp/?token=..."
  url_self: "..."
  url_official: "wss://api.xiaozhi.me/mcp/?token=..."

audio:
  input_device: null       # 设备索引，null = 系统默认
  output_device: null
  barge_in: true           # 实时打断

license:
  check_url: "http://<YOUR_HOST>/license/api.php"
  current_version: "1.0.0"
  interval_min: 0.25       # 心跳间隔（分钟）
```

---

## 目录结构

```
小帅小智电脑助手/
├─ 小帅小智电脑助手.exe      主程序（含业务代码）
├─ _internal/               依赖库与运行时
├─ config.yaml              配置
├─ 工具/                     自定义工具与工具工坊页面
├─ memory/                   长期记忆数据库
└─ logs/                     运行日志（gui.log）
```

单点更新时，通常只需替换 `小帅小智电脑助手.exe`；新增依赖或资源时替换整个目录。

---

## 常见问题

**麦克风/扬声器不可用**

```
设置 → 隐私和安全性 → 麦克风 → 允许桌面应用访问
设置 → 系统 → 声音 → 输入/输出要有默认设备
语音页 → 明确选择设备
```

**第一句不调工具，需要说两遍**

接入点走公网域名时延迟高，工具清单赶不上首轮。改用局域网地址 `ws://192.168.x.x:8004/...`。

**自建连不上而官方正常**

自建需要：语音端口可达 + 设备已在智控台绑定。查看日志中 `握手成功 session=...` 是否存在；缺失时检查端口与绑定状态。

**1008 policy violation / 缺少 token**

接入点 URL 中的 `?token=` 未完整粘贴，或 `%2B` 被改成 `+`。重新复制整串地址。

**必须管理员运行**

否则控制 UWP 应用（微信、记事本等）与模拟输入会失败。

---

## 日志

`logs/gui.log`，启动首行记录构建时间：

```
客户端构建时间: 2026-11-28 02:33:00
```

排查时优先查看：`正在连接` / `握手成功` / `接入点拉取工具清单` / `MCP 调用` / `协议会话退出`。

---

## 技术栈

- 协议：小智 WebSocket（`hello` / `listen` / `stt` / `tts` / `mcp` / `abort`），Opus 60 ms 帧
- 传输：`websockets`，采样率自适应（自建 16 kHz，官方下行 24 kHz）
- 界面：PySide6（自绘控件、滚动公告、波形显示）
- 音频：sounddevice + 重采样 + 可选 AEC
- 打包：PyInstaller（onedir），Authenticode 签名

---

## 联系 / 反馈

- QQ：**1317967909**
- 问题反馈、功能建议、定制需求都可以加这个 QQ
- 也可以直接在本仓库开 Issue
## 许可

仅供学习与个人使用；商用与分发请先确认所使用的智控台服务端许可与自身合规要求。



