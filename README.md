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
| `lawrence-2-prototype.html` | Lawrence 2.0 桌面客户端高保真原型（主聊天与 `740px` 居中气泡流、二级审批卡片、项目（全部 / 个人 / 共享 / 与我共享）、待处理、点子、任务（任务 / 周期任务）、日程、技能、资源库、帖子式动态流（图文模式 / 简要模式）、设置内全局/个人规则卡片、自然语言 Prompt 动态配置、连接器与协作白名单） |
| `VISUAL_DESIGN.md` | 当前版本的完整视觉设计规范（色彩 Token、字体排版、四栏空间布局、组件形态、11 项侧栏图标微动效与视觉红线） |
| `muse-mac-replica.html` | Meta Muse for Mac 1:1 交互参考基线（主窗口 + Compact Overlay + 设置面板） |
| `index.html` | 原型导航入口页 |
| `tools/embed-serif-font.py` | 把思源宋体（Noto Serif SC）按原型实际用到的字做成子集并内嵌进原型；修改条款文案后需重新运行（用法见脚本开头说明，依赖 `pip install fonttools brotli`） |
| `LICENSES/NotoSerifSC-OFL.txt` | 内嵌字体的 SIL Open Font License 1.1 许可证 |

## 设计与协作红线（详见 [VISUAL_DESIGN.md](./VISUAL_DESIGN.md)）

- **画布与留白**：纯白 `#FFFFFF` + 官方浅灰 `#F8FAFC` / `#F1F5F9` + `1px #E2E8F0` 细描边占主工作区 90%+，左侧 `60px` 窄轨默认收起，二级聊天侧栏与右侧抽屉默认关闭。
- **Personal Agent 气泡形态**：对话流与悬浮输入框统一收敛至 `740px`；律师指令与 Lawrence 回复采用聊天气泡（右蓝紫淡底 `#E0E7FF`、左柔冷灰 `#F1F5F9`），按一对一 IM 呈现（数字员工而非工作台）：Lawrence 每个回合左侧一个头像、不显示名字，同一回合的气泡、交付物、决策卡与快捷回复共用头像右侧一列；对外发送等决策采用「两行高的一级决策卡（核心修订 · 规则核验 · 审阅并发送）+ 二级修订对照弹窗（最终批准）」分层呈现。
- **单一品牌强调色**：全站交互强调色统一收口为 WiseLaw 品牌蓝紫 `#4338CA`（悬停 `#3730A3`、淡底 `#EEF2FF`），单屏最多 1 个实心主按钮，次级按钮一律无边框浅灰胶囊。
- **字体层级**：界面与正文使用思源黑体（`#172033`，全局等宽数字）；合同条款原文与修订对照使用内嵌的思源宋体子集（所有电脑显示一致），修订记号沿用 Word 修订模式：新增为品牌色下划线，删除为浅灰删除线。
- **禁用项**：禁止混用多套主强调色、禁止 `4px` 左粗彩条、禁止彩色 Emoji 装饰、禁止在界面露出 `.md` 文件路径或内部 PRD 编号。
