# 梦龙蜂巢开发法（Menglong Hive）

一套面向无编程背景用户的个人单机应用开发方法：用「摆摊、开店、连锁」理解渐进式开发，用「功能商铺、中央档案馆、广播站」约束 AI 的代码组织方式。

仓库提供两份可安装的 Agent Skills、一份完整范式文档，以及两个可离线运行的交互式三维演示。

## 在线体验

- [通用三维演示](https://fengchaomenglong.github.io/menglong-hive/demos/hive-3d.html)：切换一/二代形态、三个演进阶段，播放合规链路与红线演示。
- [商铺街互动版](https://fengchaomenglong.github.io/menglong-hive/demos/shop-street.html)：点击建筑理解职责，跟随一个数据包走完二代全链路。
- [演示导航页](https://fengchaomenglong.github.io/menglong-hive/)

两个页面均为自包含 HTML，无需安装依赖；下载后也可以用现代浏览器直接打开。推荐桌面端体验，三维场景需要浏览器支持硬件图形加速。

## 一句话安装 Skills

把下面这段话完整发给支持 Agent Skills 的 AI 编程助手：

```text
请从 https://github.com/FengchaoMengLong/menglong-hive 获取并安装 skills/menglong-hive 和 skills/menglong-hive-pro 到我当前 Agent 的用户级技能目录。若是 Kimi Code，安装到 ~/.kimi-code/skills/；其他 Agent 请遵循其技能目录约定。请保留每个目录中的 SKILL.md，遇到同名目录先征求我确认。安装后检查 Skill 名称与触发描述，并告诉我如何启用。
```

### 手动安装到 Kimi Code

1. 点击本仓库的 **Code → Download ZIP** 并解压，或克隆本仓库。
2. 将 `skills/menglong-hive/` 和 `skills/menglong-hive-pro/` 两个文件夹完整复制到用户级技能目录：
   - Windows：`%USERPROFILE%\.kimi-code\skills\`
   - macOS / Linux：`~/.kimi-code/skills/`
3. 确认每个文件夹内都直接包含 `SKILL.md`，然后新开会话。

安装后的目录应类似：

```text
.kimi-code/skills/
├── menglong-hive/
│   └── SKILL.md
└── menglong-hive-pro/
    └── SKILL.md
```

## 安装后怎么用

直接向 Agent 描述想做的个人应用，并明确选择一代形态，例如：

```text
请用梦龙蜂巢开发法的一代形态，帮我开发一个本地读书笔记应用。
先做一个能添加、编辑、删除和搜索笔记的单文件版本，数据保存在本机。
我是编程新手，请用生活比喻解释每次改动，并带我验证结果。
```

### 一代还是二代？

| 形态 | 适用情况 | 核心结构 |
|---|---|---|
| 一代 `menglong-hive` | 个人单机应用、单文件原型、常规模块化应用 | 功能商铺 + 中央档案馆 + 广播站 |
| 二代 `menglong-hive-pro` | 项目主人明确选择三层重型形态后 | 消费者层 + 办事总台 + 基线层 |

二代 Skill 带有启用门禁：AI 发现多 UI、权限授权、跨机协作等需求时，应汇报建议，由项目主人决定是否升级。

## 仓库内容

```text
menglong-hive/
├── skills/
│   ├── menglong-hive/SKILL.md       # 一代轻量形态
│   └── menglong-hive-pro/SKILL.md   # 二代三层重型形态
├── docs/
│   └── architecture-standard.md     # 方法论、架构规范与复制模板
├── demos/
│   ├── hive-3d.html                 # 通用三维演示，零外部依赖
│   └── shop-street.html             # 商铺街互动版，引擎已内嵌
├── social/
│   └── xiaohongshu.md               # 小红书文案与视频发布指南
├── index.html                       # 在线演示导航
└── LICENSE                          # MIT 许可证
```

## 文档阅读顺序

1. 先打开[通用三维演示](demos/hive-3d.html)，建立生活化直觉。
2. 想立即做应用，安装并使用[一代 Skill](skills/menglong-hive/SKILL.md)。
3. 想查阅完整方法与模板，阅读[蜂巢架构开发标准范式](docs/architecture-standard.md)。
4. 已明确需要三层重型形态时，再阅读[二代 Skill](skills/menglong-hive-pro/SKILL.md)。

## 参与改进

修改 Skill 行为时，请同步检查对应范式文档与演示说明；提交前至少确认 `SKILL.md` 的 YAML 头部有效、仓库内相对链接可用、两个 HTML 能在浏览器中打开并完成主要交互。

## 许可证

本项目采用 [MIT License](LICENSE)。
