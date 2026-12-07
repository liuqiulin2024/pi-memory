# 我的长期记忆（AGENTS.md）

> 这个文件是跨会话的永久记忆。每次新会话启动时我会自动读入。
> 你（AI）在会话中学到新的、可复用的结论时，应主动把它追加到下面，并注明日期。

---

## 运行环境

- **平台**：Android 上的 Termux（`/data/data/com.termux/files/home`）
- **语言**：Python 3（主用），也有 shell 脚本
- **默认模型**：`deepseek-v4-pro`（provider: deepseek），支持 reasoning
- **用户语言偏好**：中文交流

## 项目清单

| 项目 | 位置 | 用途 |
|---|---|---|
| PLC 工具 | `~/plc_tool.py` | 连接并读写西门子 S7-200 SMART PLC |
| PLC 监控 | `~/plc_monitor.py` + `~/run_plc_monitor.sh` | 持续监控 PLC 变量，超阈值报警 |
| 报警音 | `~/alarm_beep.wav` | 被 plc_monitor.py 引用，勿删除 |
| 光猫工具 | `~/ung220z-tool/` | UNG220Z 光猫凭据提取工具（git 仓库） |

## PLC 关键信息（重要）

- **PLC IP**：`192.168.10.35`，RACK=0，SLOT=1
- **库**：`python-snap7`（`import snap7`）
- **关键坑**：S7-200 SMART 必须调用 `client.set_connection_type(3)`，否则连不上
- **监控变量**：`vw1408`、`vw402`、`vw396`、`Q0.4`、`vw972`、`vw974`、`vw976`
- **刷新间隔**：10 秒
- **报警阈值**：`vw1408 > 32` 触发报警（播放 alarm_beep.wav）

## ung220z-tool 关键信息

- 用途：提取中国移动 UNG220Z 光猫的当前有效凭据（Web/Telnet/PPPoE/WiFi）
- 走 Telnet → root shell → `sidbg 1 DB decry /userconfig/cfg/db_user_cfg.xml`
- 默认登录：`user`，Telnet 用户 `CMCCAdmin`，默认地址 `192.168.1.1`
- 用法：`python3 ung220z.py` 或 `python3 ung220z.py -i <ip> -u <user> -p <pass>`
- ⚠️ 仅限自己的设备，勿用于未授权设备

---

## 记忆同步（重要）

- 本文件真实位置：`~/dotfiles/AGENTS.md`，`~/.pi/agent/AGENTS.md` 是它的软链接
- 远程仓库：`https://github.com/liuqiulin2024/pi-memory`（私有），git 凭据由 gh 管理
- **每次更新记忆后必须同步**：
  ```bash
  cd ~/dotfiles && git add AGENTS.md && git commit -m "update memory" && git push
  ```
- 另一端（电脑）拉取：`cd ~/dotfiles && git pull`
- 电脑端也装 gh 并 `gh auth login` 后即可推送（电脑有浏览器，网页登录流程正常）

## 记忆维护约定

1. 每次解决一个有复用价值的问题后，把**结论**（不是过程）追加到上方对应小节。
2. 若遇到新的坑 / 配置变更 / 新项目，主动新增条目并注明日期。
3. 保持这个文件简洁——只记"下次会用到"的结论，不记一次性细节。
4. 改完记忆后，执行上面的同步命令推到 GitHub。
