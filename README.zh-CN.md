# Hermes Power Guard

![Hermes Power Guard：等待 Hermes 工作结束，显示倒计时，再请求睡眠](assets/hero.svg)

有时 Hermes 已经发来最后一条回复，后台终端或子代理却还在跑。Power Guard 会等它能观察到的工作结束，再显示倒计时，最后向 Windows 请求睡眠。

每次想让电脑自动睡眠，都要单独确认。如果当前选中的 Desktop 项目正在运行，Power Guard 会立即开始跟踪。项目空闲时，它会等下一个任务。打开**概览**可以查看电脑还在等什么，倒计时中也可以随时取消。

[下载最新版](https://github.com/Yueyue673/hermes-power-guard/releases/latest) · [安装](#安装) · [它怎么判断](#它怎么判断) · [排障](docs/TROUBLESHOOTING.md) · [English](README.md)

![Power Guard 概览：仍有一个会话和一个子代理在运行](assets/ui-preview.svg)

## 安装

Windows PowerShell：

```powershell
git clone https://github.com/Yueyue673/hermes-power-guard.git "$env:LOCALAPPDATA\hermes\plugins\power-guard"
hermes plugins enable power-guard --no-allow-tool-override
```

重启一次 Hermes Desktop，然后在 **设置 → 插件** 中启用 **Power Guard**。Python 插件和 Desktop 界面是两个独立开关，必须同时打开。安装本身不会打开自动睡眠。

已经克隆到其他目录？运行 `python scripts/install.py`。

## 使用

从 Desktop 侧栏打开 **Power Guard**。

- **概览**显示电脑还在等什么，以及你现在能做什么。
- 在**规则**里选哪些任务结果算完成，检查要持续多久。
- 在**节能**里设置任务运行期间的显示器、电源计划和进程优先级。
- 打开**记录**可以查看任务结果和状态变化。

保存规则后，点击**启用本次自动睡眠**。如果聊天页已经失去焦点，Power Guard 会从 Desktop 的忙碌会话列表里找回正在跟踪的会话。无关的旧后台进程不会计入本次任务。

检查和模拟可以用这些命令：

```text
/power-guard status
/power-guard cancel
/power-guard snooze 15
/power-guard resume
/power-guard test 8
```

## 它怎么判断

### 什么会推迟睡眠

聊天里出现最终回复还不够。活动会话、后台终端、还没送回来的结果、子代理、正在运行的 Cron、其他忙碌窗口和受保护程序，都可以让电脑继续醒着。

默认规则会记下确认时已经在运行的长期终端进程，之后新启动的进程仍须结束。Cron、子代理和待送回的结果无论何时出现，都会推迟睡眠，因为仅凭任务 ID 无法判断它是不是确认前的同一轮工作。希望连旧进程也一起等，可以选择「等待所有 Hermes 后台进程」。

### 读不到依据时，先不睡

如果读不到任务结果、键鼠空闲时间、Desktop 连接或其他必要状态，电脑会保持唤醒。重启后，本次自动睡眠也会取消。

### 你回来时会取消

倒计时期间出现键鼠输入，会马上取消。新的 Hermes 任务、规则变化、控制面板离线、时钟跳变或系统恢复，也会重新开始检查。

## 从确认到睡眠

```text
确认本次自动睡眠
  → 接管当前运行中的项目；若没有则等待下一个任务
  → 等所有被跟踪的工作结束
  → 检查 Desktop、键鼠和受保护程序
  → 继续观察一小段时间，等待迟到任务
  → 显示可取消倒计时
  → 最后再检查一次任务和键鼠
  → 向 Windows 请求一次睡眠
```

睡眠请求不使用强制模式。Windows 或应用可以为了保护未保存的工作而拒绝。Power Guard 会显示这次失败，并且不会自动再试。

## 能用在哪，边界在哪

| | 边界 |
|---|---|
| 真实电源动作 | Windows；本机 Hermes Desktop 管理的后端 |
| 默认动作 | 非强制睡眠 |
| 可以完成本次规则的工作 | 启用时已接管的当前项目，以及确认后观察到的任务 |
| 可以阻止执行的工作 | 当前 Desktop 会话、后台进程、子代理、运行中的 Cron、受保护程序、未知传感器 |
| 自动测试 | 只模拟，不执行真实电源动作 |
| 界面语言 | v0.4 为中文；仓库同时提供英文文档 |

Power Guard 只能检查当前 Desktop 连得上的后端和配置（profile）。独立运行的远程后端是否空闲，需要另行确认。

## 项目文档

- [产品设计](DESIGN.md)
- [成熟项目对标](docs/BENCHMARKS.md)
- [状态矩阵](docs/STATE-MATRIX.md)
- [产品语言](docs/PRODUCT-LANGUAGE.md)
- [架构](docs/ARCHITECTURE.md)
- [威胁模型](docs/THREAT-MODEL.md)
- [排障](docs/TROUBLESHOOTING.md)
- [兼容性](docs/COMPATIBILITY.md)
- [安全报告](SECURITY.md)
- [参与贡献](CONTRIBUTING.md)
- [更新记录](CHANGELOG.md)

MIT，见 [LICENSE](LICENSE)。
