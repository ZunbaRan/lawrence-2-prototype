# Lawrence 2.0 Interactive Prototypes

WiseLaw 律所团队 AI 工作台 **Lawrence 2.0** 的高保真离线交互原型与协作仓库（纯单文件 HTML，零外部依赖，双击即可运行）。

## 在线预览（GitHub Pages）

- 导航页：https://zunbaran.github.io/lawrence-2-prototype/
- **Lawrence 2.0 桌面客户端原型**：https://zunbaran.github.io/lawrence-2-prototype/lawrence-2-prototype.html
- **Meta Muse for Mac（1:1 参考）**：https://zunbaran.github.io/lawrence-2-prototype/muse-mac-replica.html

## 本地预览与协作

```bash
git clone https://github.com/ZunbaRan/lawrence-2-prototype.git
cd lawrence-2-prototype
python3 -m http.server 18923 --bind 127.0.0.1
```

打开浏览器访问：
- http://127.0.0.1:18923/lawrence-2-prototype.html
- http://127.0.0.1:18923/muse-mac-replica.html

（也可直接双击任意 `.html` 文件在浏览器离线体验。）

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `lawrence-2-prototype.html` | Lawrence 2.0 桌面客户端双形态原型（macOS 主窗口 / Word 合同伴随浮窗 / 全屏切换、Muse 全气泡对话、Event + Project 两层模型、JIT Connectors / Ideas / 自动任务（一次性任务 + 周期任务与状态筛选排序）、跨项目成果库（全部 / 文档 / 表格 / 网页）、资讯监控（摘要 + 链接定时抓取推送）、设置内全局/个人规则、按项目维度的协作白名单与 Mandate 审批） |
| `muse-mac-replica.html` | Meta Muse for Mac 1:1 交互参考基线（主窗口 + Compact Overlay + 设置面板） |
| `index.html` | 原型导航入口页 |

## 设计与协作红线（改动时请保持一致）

- **画布与留白**：纯白 `#FFFFFF` + 官方浅灰 `#F8FAFC` / `#F1F5F9` + `1px #E2E8F0` 轻描边占主工作区 90%+，左侧 60px 窄轨默认收起，右侧抽屉默认关闭。
- **Personal Agent 气泡形态**：用户与 Lawrence 的对话全部采用聊天气泡（右浅科技蓝 `#EFF6FF`、左柔冷灰 `#F1F5F9`）；可交互的审查进度、连接授权与审批内容用纯白微投影卡片呈现，与对话气泡明确分层。
- **克制用色**：品牌紫 `#4338CA` 仅作 ≤ 1.5% 静默品牌锚点；科技蓝 `#1D4ED8` 仅用于单屏唯一实心全胶囊主 CTA，次级按钮一律无边框浅灰胶囊。
- **字体层级**：正文与界面使用思源黑体（`#172033`）；合同条款原文与红绿修订对比使用思源宋体。
- **禁用项**：禁止 `4px` 左粗彩条、禁止正常态绿框药丸、禁止在界面露出内部 PRD 编号或开发术语。
