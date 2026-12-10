# 抖音直播间扣号监控程序

> 基于开源项目 **[DouyinLiveWebFetcher](https://github.com/anonymous_zhang/DouyinLiveWebFetcher)** 二次开发的直播弹幕扣号打单工具。
> 在原项目 WebSocket 弹幕抓取能力之上，增加了**关键词扣号识别、命中格式自定义、小票机自动打单、可视化配置面板、断线自动重连**等功能。

---

## 一、与原仓库的关系

| 项 | 原版 DouyinLiveWebFetcher | 本程序 |
|---|---|---|
| 定位 | 抖音直播间弹幕抓取教学示例 | 直播「扣号」场景的生产工具 |
| 交互 | 命令行直接跑 | Tkinter 配置面板（620×720） |
| 命中判断 | 无 | 关键词 + 正整数规则，GUI 预览与监听同源 |
| 输出 | 打印到控制台 | 控制台 + 小票打印机（TSPL 指令） |
| 连接稳定性 | 断开即结束 | 心跳容错 + 断线 5 秒自动重连 |
| 配置 | 改代码 | `monitor_config.json` 热配置 |

**沿用原仓库的核心资产**：`protobuf/douyin/` 协议定义、`ac_signature.py` / `sign.js` / `a_bogus.js` / `webmssdk.js` 签名算法、WebSocket 握手地址与 `PushFrame` / `ChatMessage` 解析逻辑。

**新增 / 改造**：`gui.py`（配置面板）、`config.py`（配置读写）、`printer.py`（打单）、`启动.bat`，以及 `liveMan.py` 的重连循环与统一命中规则。

**致谢**：感谢原作者开源抖音直播弹幕协议解析方案。本项目仅作学习交流，请勿用于任何商业或违规用途。

---

## 二、环境要求

| 项 | 要求 |
|---|---|
| 系统 | Windows 10 / 11（打单依赖 pywin32） |
| Python | 3.10 – 3.12 |
| 打印机 | 支持 TSPL 的小票机（如 HPRT N31C），或任意 Windows 打印机用于测试 |
| 网络 | 能访问 `live.douyin.com` |

---

## 三、安装

```cmd
git clone <本仓库地址>
cd DouyinLiveWebFetcher
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

---

## 四、快速开始

### 1. 启动配置面板

```cmd
启动.bat
```

或：

```cmd
.\.venv\Scripts\python.exe gui.py
```

### 2. 填写直播间

填**直播间号**或**完整链接**：

```
717267717594
https://live.douyin.com/717267717594
```

### 3. 选打印机

「刷新」枚举 → 下拉选中 → 「测试打印」验证出单。

### 4. 勾选消息类型

默认只勾「聊天消息」；礼物 / 点赞 / 进场 / 关注等按需勾选。

### 5. 设关键词

英文逗号分隔：

```
要,扣,拍
```

**留空 = 只认整条纯数字的弹幕**（如 `666`）。

### 6. 设命中格式

可用变量：`{nick_name}` `{user_id}` `{content}` `{num}`

```
【命中】昵称: {nick_name} | {num}
```

### 7. 预览测试 → 保存并启动

预览与实际监听**结果一致**（共用 `build_hit_pattern`）。

---

## 五、命中规则

由 `liveMan.build_hit_pattern(keywords)` 单一定义：

| 条件 | 规则 | 命中示例 |
|---|---|---|
| 关键词 + 正整数 | `(?:要\|扣)\s*[：: ]*\s*(\d+)(?!\d)` | `要5`、`扣5`、`我要5`、`扣：5`、`abc扣66`、`要5个` |
| 整条纯正整数 | `^\s*(\d+)\s*$` | `666`、`88`、`0` |

**不命中**：小数、带正负号（`-3`、`+1`）、数字夹在文字里（`129场黑猪宴`、`2026广州车展`、`今天怎么这么多人`）。

---

## 六、配置文件

`monitor_config.json`（与脚本 / exe 同目录，运行时生成）：

```json
{
  "live_id": "717267717594",
  "keywords": ["要", "扣"],
  "hit_format": "【命中】昵称: {nick_name} | {num}",
  "msg_types": { "WebcastChatMessage": true },
  "regex_template": "(?:{kw})\\s*(\\d+)",
  "print_enabled": true,
  "printer_name": "HPRT N31C"
}
```

`regex_template` **已废弃**，仅为兼容旧配置保留，不再参与匹配。

---

## 七、打印模板

`printer.py` 的 `TEMPLATE`：

| 键 | 默认 | 说明 |
|---|---|---|
| `label_w_mm` / `label_h_mm` | 40 / 30 | 标签尺寸 |
| `density` / `speed` | 8 / 4 | 浓度 / 速度 |
| `title` / `foot` | 汀汀汀汀汀 / 默认微瑕 | 首行标题 / 末行备注 |
| `show_time` | true | 打印时间 |
| `show_content` | false | 追加弹幕原文 |

---

## 八、断线重连

正常输出：

```
【√】WebSocket连接成功.
```

断线自动恢复：

```
WebSocket error: ...
WebSocket connection closed.
[!] 连接断开，5秒后重连...
【√】WebSocket连接成功.
```

要点：

- `run_forever()` 外包 `while self._should_run`，断开 5 秒重试
- 每次重连重算签名、重置 `ttwid` / `room_id`
- 握手**必须带** `header={"cookie": f"ttwid={...}"}`，否则报 `417 named cookie not present`
- 心跳线程失败不 `break`，5 秒后继续

---

## 九、常见问题

| 现象 | 原因 / 处理 |
|---|---|
| `No match found for roomId` | 链接错 / 未开播 / 需登录态 |
| `417 named cookie not present` | 重连丢 `header`，确认 `WebSocketApp(header=...)` |
| 连上了弹幕不走 | 心跳线程 `break` 了，删掉 |
| 不打印 | 未选打印机 / 未装 pywin32 |
| 中文乱码 | 已用 `encode('gbk', errors='replace')` |
| 预览命中实跑不中 | GUI 与 liveMan 未共用 `build_hit_pattern` |

---

## 十、目录结构

```
DouyinLiveWebFetcher/
├─ gui.py              # 配置面板（本程序新增）
├─ main.py             # 启动入口
├─ liveMan.py          # 监听 + 命中规则（改造）
├─ config.py           # 配置读写（新增）
├─ printer.py          # TSPL 打单（新增）
├─ ac_signature.py     # 原仓库：签名
├─ sign.js / a_bogus.js / webmssdk.js
├─ protobuf/douyin/    # 原仓库：协议定义
├─ requirements.txt
├─ 启动.bat
└─ monitor_config.json # 运行时生成，勿提交
```

---

## 十一、后续计划（未实现）

- 直播间**列表化管理**：提取直播间名 → 加入列表 → 从列表选择监听
- 多房间并发监听
- 名字提取失败时的降级策略

---

## 十二、免责声明

本项目基于 [DouyinLiveWebFetcher](https://github.com/anonymous_zhang/DouyinLiveWebFetcher) 二次开发，**仅供学习研究与技术交流**，不得用于任何商业用途、刷量、作弊或违反抖音平台规则的行为。使用本项目产生的任何后果由使用者自行承担。

---

**一句话**：基于 DouyinLiveWebFetcher 二次开发的扣号打单程序 —— `启动.bat` → 填直播间号 → 选打印机 → 设关键词 → 保存并启动，命中自动打单、断线自动重连。
