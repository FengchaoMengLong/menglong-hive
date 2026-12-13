# 蜂巢架构开发标准范式（方法论 + 复制模板）

> 溯源：梦龙蜂巢开发法 Skill（menglong-hive，渐进式开发宪法 V1.0，2026-04-04）
> → 台账大师项目阶段 2+ 实践升级（2026-07 ～ 2026-10，V0.9.x ～ V1.1.6）。
> 本文档 = 宪法 V1 的全部有效内核 + 本项目验证过的升级约定 + 可直接套用的模板。
> 定位：上半篇讲"为什么/是什么"（换技术栈可迁移），下半篇给可复制模板（同类项目照抄）。

---

## 第一部分 · 方法论

### 1. 这套开发流为什么健康——五根支柱

1. **架构层**：垂直切片商铺 + 数据产权唯一 + 广播解耦（宪法内核），升级为三层（消费者层/办事总台/基线层）+ 能力注册表。
2. **可检索性**：代码图谱（事实）+ 中文→英文锚点映射表（语义）+ 冻结参考物代码地图（历史）。解决"AI 找不到东西"这一最大杀手。
3. **纪律层**：修改前先索引确认调用链；少用猜测多用图谱；测试前后杀净进程；大测试拆小范围。纪律比工具重要。
4. **文档生态**：AGENTS.md 常青入口（新会话读序 + 环境坑 + 命名防混）；阶段方案按日期归档；映射表随版本更新。
5. **验证闭环**：语法检查 → 图谱重同步 → 实机验证（备份库→测→恢复）→ 语义化提交 → 双处版本号 → 出包核验。

### 2. 渐进式演进纪律

- **阶段 1 摆摊验证**：单文件 5-7 千行内快速试错，不提前优化，不写 capsules 目录。
- **阶段 2 开店正规化**：触发即拆分，必须产出《重构地图/指南》，记录每个商铺的数据产权、监听事件、原代码行号区间。
- **冻结参考物**：阶段 1 的单文件拆完后**永久冻结**（never modify），作为行为/视觉基准与回退兜底。
  两个形态必须行为一致；新特性只进新形态。
- **阶段 3 连锁**：插件化/本地后端，本项目落地为 Electron + SQLite 路由。

### 3. AI 协作协议

- 红色警告机制：用户强调"约束/不能影响/务必/千万别"或给出比喻时，AI 必须双重检查 + 比喻边界验证 + 开头明确回应。
- 需求表述格式：场景 + 动作 +（可选）约束 +（可选）比喻。
- AI 主动义务：约束分析、生活比喻、宪法检查。

---

## 第二部分 · 架构规范

### 4. 三层结构

```
┌─ 消费者层 frontend/        只经 hub.invoke 调能力，禁碰 DataStore/capsules
│    （task-app / super-task-app / super-biz-app / license-hall-app / …）
├─ 中枢层 hub/  办事总台     能力注册表 registry + 裁决 arbiter + 审计 + 写拦截
│    （统一调度与裁决中枢；命名防混：「数据大厅」是既有商铺，不可称 hub）
└─ 基线层
     ├─ hive/    蜂巢底盘：dataStore（中央档案馆·SQLite）/ broadcast / state / persistence / registry
     ├─ shared/  物业工具间：≥2 方共用的下沉（utils/modal/excel/validators/archiveBridge…）
     └─ capsules/ 商铺街：org-shop / fee-ledger-shop / invoice-shop / evidence-shop / …
```

- **方向铁律**：依赖只能向下（frontend→hub→capsules→hive/shared）。
  基线层（hive/shared）**禁止**反向引用 capsules/frontend/hub；hub **禁止**直导商铺（走注册表）；
  商铺之间**禁止**互相 import（循环依赖红线，宪法第 12 条附录）。
- **合规快查法**（codebase 图谱，本项目实测四条查询全覆盖）：
  ① 跨商铺 import=0；② hive/shared→上层=0；③ frontend→hive/capsules=0；④ hub→capsules/frontend=0。

### 5. 商铺结构：四件套 + 服务窗口 + 瘦商铺变体

- **标准商铺四件套**：`index.js`（对外橱窗）/ `clerk.js`（档案代理·唯一碰 dataStore 的人）/ `logic.js`（内部工坊）/ `display.js`（自家装修）。
- **service-window.js**：商铺向办事总台注册能力的窗口（`registry.register({id, name, shop, permission, audit, handler})`）。
  这是三层化的关键新增：消费者层不直接 import 商铺，只调能力 id。
- **瘦商铺**（本项目新增变体）：无 UI 的商铺只做 `clerk.js + service-window.js` 两件套
  （实证：task-shop 任务系统，能力挂总台，界面由消费者层 task-app/super-task-app 承担）。
- **数据产权**：每张表/每份状态归属唯一商铺；跨域写入必须走能力调用（hub.invoke 复执），
  hub 不代写业务表。附件类写入收口到单入口（实证：archiveService.put 复制+登记一步完成，带 sha256/size 指纹）。

### 6. 保留的宪法内核

- 数据产权唯一制：所有数据修改走 DataStore/能力入口，禁止偷改邻居数据。
- DOM 装修许可制：不操作别家 DOM，发广播等店主自己动工。
- 状态单行道：变更必经收费站，禁止绕过。
- 相似功能择主制：同功能只认一个产权主。
- 命名空间隔离：事件/CSS 类/配置键全部带商铺前缀（"姓氏"）。
- 命名约定升级：「办事总台 / hub」专指中枢；业务比喻词（总台/大厅/商铺/巢）在 AGENTS.md 登记防混。

---

## 第三部分 · 工具链与纪律

### 7. 可检索性三件套

| 工具 | 角色 | 纪律 |
|---|---|---|
| codebase-memory-mcp 图谱 | 代码事实（调用链/依赖/复杂度） | **改完 src/ 必跑 cbm_sync.py 重同步**；异常先用 search_code/trace_path 定位真实调用链，不凭印象 |
| 功能函数映射表.md | 中文业务概念 → 英文函数/字段/文件锚点 | 中文需求不直接搜图谱；先查表，查不到再 Grep 中文文案找锚点；**每版本提交时例行检查更新** |
| 代码地图.md | 冻结参考物的行号地图 | 参考物冻结即永久有效，无需更新 |

### 8. AGENTS.md——项目给 AI 的"入职手册"（确实好用，务必维护）

有效成分（按本项目的实证排序）：
1. **新会话读序**：按顺序读哪几份文档才能动手（进度锚点 → 映射表 → 架构报告 → 重构指南）。
2. **环境坑清单**：把每次踩过的坑写成下次的避雷针（如 ELECTRON_RUN_AS_NODE、.bat 编码 chcp 65001、ESM 默认导入）。
3. **测试纪律**：见下条。
4. **文件布局注记**：每个目录是什么、命名防混、禁区（冻结文件/私钥不入包）。
5. **工具边界**：什么时候用什么工具（已知目标直接 Read/Edit，未知才探索，禁全局盲搜）。

### 9. 测试与验证纪律（四条铁律）

1. 符合架构约束再动手：改前索引确认调用链/数据产权/事件归属，改后重同步索引。
2. 多用图谱验证，少靠猜测。
3. 启动/关闭测试前后，杀净相关进程（窗口、端口），行为不符先查多开。
4. 浏览器自动化只做小而确定的区间测试；理解有缺口就停下来问人，不用代码术语反问非技术用户。

实机验证闭环：**动库前备份 → 测试 → 恢复备份 → 杀净进程**。验证脚本沉淀到 debug/ 供后续轮次复用。

### 10. 交付闭环（每版本固定动作）

`node --check` 改动文件 → cbm_sync → 实机验证 → 更新映射表 → 语义化中文 commit（说人话、带版本号）
→ 版本号双处同步（package.json + 前端兜底）→ 混淆出包 → asar 内容核验（must 清单）
→ 旧包归档 backups/。出包配置变更（新静态资源）必须同步登记核验清单，否则生产包丢样式/丢文件。

---

## 第四部分 · 复制模板（新项目直接套用）

### 11. 目录树模板

```
project/
├── prototype.html            # 阶段1产物，拆完即冻结（行为/视觉基准）
├── AGENTS.md                 # 常青入职手册（见 §12 骨架）
├── 功能函数映射表.md          # 中文锚点表（见 §13 模板）
├── 代码地图.md               # 冻结参考物行号地图
├── docs/YYYYMMDD主题/         # 阶段方案按日期归档
├── src/
│   ├── index.html / main.js  # 入口（组合根，变薄）
│   ├── hive/                 # dataStore / broadcast / state / persistence / registry / events.md
│   ├── shared/               # 工具间（≥2 方共用才下沉）
│   ├── capsules/<shop>/      # index + clerk + logic + display (+ service-window)
│   │   └── <thin-shop>/      # 瘦商铺：仅 clerk + service-window，无 UI
│   ├── hub/                  # 办事总台：registry / arbiter / 审计 / 写拦截
│   └── frontend/<app>/       # 消费者层：只经能力调用，禁碰 DataStore/capsules
├── electron/                 # 壳（主进程/ preload / 本地 HTTP 服务）——浏览器与壳同吃一个 /db 端点
├── data/                     # 运行时库文件（不入 git）
├── backups/                  # 库备份 + 旧包归档
└── debug/                    # 验证截图与驱动脚本
```

### 12. AGENTS.md 骨架（填空即用）

```markdown
# <项目名> — Agent Guidance
## Project Overview
- <冻结参考物> — FROZEN: never modify. 行为/视觉基准。
- src/ — 蜂巢多文件版（生产目标）。两形态行为必须一致，新特性只进 src/。
## Must-Use Skills / MCP
- <图谱工具>：用法、回退路径、已知平台坑。
## 中文到英文锚点工作流
- 先查 功能函数映射表.md；查不到用 Grep 定位中文文案再找英文锚点；禁中文直搜图谱。
## Common Workflows
1. 大分析前先跑索引同步；2. 改完 src/ 必重同步；
3. 新会话按读序读文档：<列出顺序>；4. 运行方式与环境坑：<逐条列>；5. 测试纪律四条。
## File Layout Notes
- 逐目录一句话职责 + 禁区（冻结文件/私钥/运行时库）+ 命名防混登记。
```

### 13. 功能函数映射表.md 模板

```markdown
| 中文业务概念 | 英文锚点（函数/字段/能力id） | 位置 | 口径与注意事项 |
|---|---|---|---|
| <用户会说出的词> | `realFunctionName` / `ability.id` | src/.../file.js | 数据口径、边界、版本变更注记（V1.x 修） |
```
纪律：**口径变了必须回来改表**——过时的映射比没有更坏（会误导检索）。

### 14. 商铺与能力最小代码模板

```js
// capsules/<shop>/service-window.js —— 向总台注册能力（瘦商铺也有此文件）
export function initXxxServiceWindow() {
  registry.register({
    id: 'shop.thing.do', name: '商铺-做事（有回执）',
    shop: '<shop>', permission: 'shop.thing', audit: 'write',
    handler: async (p) => doThing(p || {}),   // 转发给 clerk，商铺事务自管
  });
}

// frontend 消费者层 —— 唯一合法的数据通道
import { invoke } from '../shared-app/hall-client.js';
const r = await invoke('shop.thing.do', { ... });   // 禁 import capsules / hive
```

---
