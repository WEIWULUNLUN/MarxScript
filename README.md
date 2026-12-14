# MarxScript  倚马可待

MarxScript，取 "倚马可待" 之意。在生成式 AI 爆发时代，面向封闭内网环境的文书输入工具。无需在电脑安装任何软件，即可将文字快速送入工作站，让长文书书写不再繁重。     -- 献给无情的病历机器。

> 📖 **完整图文使用教程（微信公众号）**：https://mp.weixin.qq.com/s/NC8e_oQMXp0Une3pdlbEOw
> 🔧 **最新固件 v93 烧录与使用说明**：[固件烧录与使用说明.md](固件烧录与使用说明.md)（`KBD582/firmware/` 内附 APP + IAP 预编译 hex/bin）

把手机里的中文长文本，通过 BLE 无线「敲」进电脑的 USB HID 键盘方案。

面向医院内网隔离终端：目标电脑只需识别一个标准 USB HID 键盘，无需安装输入法、驱动、客户端，也不需要管理员权限。文字在手机本地转换成击键指令，经低功耗蓝牙下发给 CH582F 设备，由设备按标准键盘协议输入到当前光标位置。整个过程不经过任何服务器。

## 仓库内容

| 目录 | 内容 | 版本 |
| --- | --- | --- |
| `hid-kbd-mini/` | 微信小程序：蓝牙扫描与连接、文本转按键指令、长文批量下发、累计序号回执与状态对账、发送期间屏幕常亮 |  V1.0 |
| `KBD582/` | 沁恒 CH582F 固件源码：BLE 自定义 GATT 服务、USB HID 键盘、行协议解析、击键队列与看门狗 | v1（`MarxScript-V1`，广播名 `MarxScript`） |

`KBD582/firmware/` 内附两套预编译产物，**目录里不要混用**：

**① 最新预编译固件 v93（推荐烧录）**——完整说明见 [固件烧录与使用说明.md](固件烧录与使用说明.md)：

| 文件 | 用途 |
| --- | --- |
| `MarxScript_v93_20261214-2349.hex` | APP 主程序，Intel HEX，**可直接烧录**（地址 `0x0`） |
| `MarxScript_v93_20261214-2349.bin` | APP 二进制镜像（BLE OTA 用，CRC32 `4101DC9F`） |
| `MarxScript_IAP_v93_20261214-2349.hex` | IAP 引导程序，**首次烧录必烧**（地址 `0x6E000`） |
| `MarxScript_IAP_v93_20261214-2349.bin` | IAP 二进制镜像（3196 B） |

**② V1.0 开源基线（v44）**——构建标识 `MarxScript-V1`，广播名 `MarxScript`，文件名统一为 `MarxScript-V1.*`：

| 文件 | 用途 |
| --- | --- |
| `MarxScript-V1.hex` | Intel HEX，**可直接烧录** |
| `MarxScript-V1.bin` | 二进制镜像 |
| `MarxScript-V1.elf` | 带调试符号的可执行文件 |
| `MarxScript-V1.map` | 链接映射表 |

## 工作原理

1. 小程序扫描并连接 CH582F，建立自定义 GATT 服务的写通道与通知通道。
2. 正文在本地完成字符编码转换：汉字与特殊符号映射为十进制码位（由设备用 Alt + 小键盘注入），可由键盘直接产生的字符映射为 HID 按键或组合键。
3. 长文本按当前链路容量切分为批次，以无响应写方式连续下发；设备用独立定时任务控制击键节奏，把 BLE 抖动与按键时序解耦。
4. 设备按累计完成序号回报进度，单条回执丢失不阻断后续发送；收尾阶段通过与设备侧队列水位对账结算未上屏字符，避免中途误判造成重复输入。

协议细节见 `hid-kbd-mini/docs/PROTOCOL.md`。

## 快速开始

### 小程序

1. 微信开发者工具 → 导入 `hid-kbd-mini/`。
2. `project.config.json` 的 `appid` 是占位值 `touristappid`（无 AppID 模式，仅能跑模拟器）。真机调试或上传前请改成你自己的小程序 AppID，并在微信公众平台把自己加为项目成员。
3. 若使用自编译固件，核对 `utils/config.js` 中的 `SERVICE_UUID / WRITE_UUID / NOTIFY_UUID` 与固件一致；默认 `FFE0/FFE1/FFE2`。
4. 手机打开蓝牙 → 设备页扫描连接 → 首页输入或粘贴文字 → 把电脑光标点进目标输入框 → 发送。

### 固件

1. **推荐直接烧最新 v93**：先烧 `KBD582/firmware/MarxScript_IAP_v93_20261214-2349.hex`（地址 `0x6E000`），再烧 `MarxScript_v93_20261214-2349.hex`（地址 `0x0`），无需编译。步骤与校验见 [固件烧录与使用说明.md](固件烧录与使用说明.md)。
2. 只想跑最小基线：直接烧 `KBD582/firmware/MarxScript-V1.hex`（WCH-Link 或 WCH ISP 工具），无需编译。
3. 若要改源码：用 MounRiver Studio 打开 `KBD582/`，把 `.project` 与 `KBD582.wvproj` 中 `linkedResources` 的占位路径 `SDK_ROOT/EVT/EXAM/...` 改成本机沁恒 CH58x `EVT/EXAM` SDK 的实际位置，再编译。

## 许可与第三方声明

仅限非商业用途

本项目整体采用 **Apache License 2.0**，见根目录 `LICENSE`；版权与归属说明见 `NOTICE`。

固件基于沁恒微电子 CH58x EVT/EXAM SDK 二次开发，上游同样为 Apache-2.0。11 个上游源码文件保留了原始版权头与 SPDX 标识，完整清单见 `KBD582/THIRD-PARTY-NOTICES.md`。修改或再分发时请一并保留。

## 免责声明

本项目仅用于辅助文字录入，替代人工敲键盘这一动作；不替代内网信息系统，不参与决策，也不改变目标系统既有的数据结构与操作流程。使用者需自行遵守所在机构的网络安全与数据合规要求。
