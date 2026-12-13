---
name: menglong-hive
description: >
  梦龙蜂巢开发法（Menglong Hive Method / Menglong Hive Reference Architecture）软件开发指南，
  即「一代」轻量形态。
  当用户提到"蜂巢架构"、"一代蜂巢"、"摆摊"、"开店正规化"、"连锁加盟"、"功能商铺"、
  "中央档案馆"、"广播站"、"防抽搐"时触发。
  基于渐进式开发宪法设计，适用于支持 Agent Skills 的 AI 编程助手（包括 Kimi Code）。
  采用功能商铺（垂直切片）+ 中央档案馆（DataStore）+ 广播站（EventBus）架构，
  严守防抽搐条约（数据产权唯一、装修许可、状态单行道等）。
  支持渐进式演进：摆摊→开店→连锁，与AI协作采用红色警告机制。
  若项目出现多UI应用/权限授权/跨机协作等成年特征，见二代形态
  （menglong-hive-pro）——是否升级由项目主人决策，AI不得自行升级。
---

# 梦龙蜂巢开发法（一代·轻量形态）

> **英文**：Menglong Hive Method  
> **技术定位**：Menglong Hive Reference Architecture（参考架构）· 一代轻量形态  
> **宪法依据**：渐进式开发宪法V1.0  
> **核心范式**：功能商铺（垂直切片）+ 中央档案馆（集中数据产权）

## 术语词典（宪法合规版）

| 生活术语（主） | 技术映射（次） | 生活比喻说明 |
|--------------|---------------|-------------|
| **功能商铺** | Capsule/Module | 街边独立店铺，自给自足（有库存+店员+招牌） |
| **中央档案馆** | DataStore | 房产证登记处，所有数据产权唯一登记 |
| **广播站** | EventBus | 小区大喇叭，跨店铺通知（只发消息不改数据） |
| **物业管理系统** | Hive | 商场总服务台，协调但不干预经营 |
| **物业工具间** | Utils/Shared | 公共锤子/梯子，≥2家店铺使用则下放于此 |
| **对外橱窗** | Public API | 店铺招牌，稳定服务窗口 |
| **内部工坊** | Private Logic | 店铺后厨，禁止外人闯入 |
| **装修许可证** | DOM Permit | 施工许可，禁止无照装修别人店铺 |
| **抽搐BUG** | Chaos/Conflict | 多头管理冲突（两家店铺抢同一个东西） |
| **摆摊验证** | Stage 1 | 夜市地摊，快速试错（5-7千行单文件） |
| **开店正规化** | Stage 2 | 租店面，模块化拆分（产出《重构地图》） |
| **连锁加盟** | Stage 3 | 开分店，插件化+Python本地后端 |

## 核心架构（宪法第二章）

### 中央档案馆制度（宪法第7条）

**绝对铁律**：所有数据像房产证，必须在**中央档案馆（DataStore）**唯一登记。

```javascript
// hive/dataStore.js - 中央档案馆（唯一数据源头）
class DataStore {
  #archive = new Map();  // 私有档案库

  // 登记产权（初始化时注册）
  register(deed, initialData) {
    // deed: 产权证明（如'cards', 'users'）
    this.#archive.set(deed, initialData);
    return this.getSnapshot(deed);
  }

  // 修改数据（唯一入口，像房产过户必须来档案馆）
  update(deed, updaterFn) {
    const oldData = this.#archive.get(deed);
    const newData = updaterFn(oldData);
    this.#archive.set(deed, newData);
    // 广播变更（通过广播站，不直接通知）
    hive.broadcast(`${deed}:changed`, newData);
    return newData;
  }

  // 只读查询（对外窗口）
  getSnapshot(deed) {
    return Object.freeze(JSON.parse(JSON.stringify(
      this.#archive.get(deed)
    )));
  }
}
```

> **生产实证注脚（持久化形态）**：上文 DataStore 的内存 Map 只是接口示意，
> 并非形态定义——**一代形态的档案馆在生产环境同样是真库**：
> 内存态为运行时真相 + 整集合替换语义；落盘走 better-sqlite3
> （WAL 模式 + IPC 桥 db:query / db:run / db:transaction），
> 表级整刷（DELETE + 逐行 INSERT）；浏览器降级形态走 localStorage。
> 产权纪律与持久化方式无关：不管底下是 Map、SQLite 还是 localStorage，
> "所有数据修改必经档案馆"这条铁律不变。

### 功能商铺结构（宪法第4、5条）

每个商铺是垂直切片，但数据不归商铺，归档案馆：

```plain
capsules/card-shop/           # 功能商铺（卡片管理）
├── index.js                 # 【对外橱窗】稳定接口
├── api.js                   # 命令定义（招牌菜单）
├── logic.js                 # 【内部工坊】业务逻辑（后厨）
├── clerk.js                 # 【档案代理】向中央档案馆申请数据操作
└── display.js               # 自家装修（DOM操作仅限自家区域）
```

```javascript
// capsules/card-shop/clerk.js - 档案代理（非数据持有者）
export function updateCardPosition(id, x, y) {
  // 向中央档案馆申请修改（像申请房产过户）
  hive.dataStore.update('cards', (cards) => {
    return cards.map(c => c.id === id ? {...c, x, y} : c);
  });
  // 修改后档案馆自动广播，display.js监听后重绘
}
```

### 状态单行道（宪法第9条）

收费站模式：所有数据变更必须经过中央档案馆。

```plain
用户拖拽卡片
    ↓
DragShop（搬家公司）接收动作
    ↓
【收费站】hive.dataStore.update('cards', ...)  # 必须经此
    ↓
档案馆广播：cards:changed
    ↓
CardShop（渲染方）监听 → 重绘自家DOM区域
```

禁止：跳过收费站直接改页面（像司机绕过收费站上高速）。

## 防抽搐条约（宪法第三章）

### 第7条：数据产权唯一制（绝对禁止偷改）

```javascript
// ❌ 抽搐（偷改邻居数据）：A商铺直接改B商铺的数据
capsules.userShop.data.profile = newData;

// ✅ 合规（申请过户）：通过中央档案馆
hive.dataStore.update('users', (users) => {
  return users.map(u => u.id === id ? {...u, ...newData} : u);
});
// 档案馆广播后，userShop自己响应更新
```

### 第8条：DOM装修许可制（禁止无照装修）

```javascript
// ❌ 无照装修：OrderShop操作用户Shop的DOM
document.querySelector('.user-shop-notification').textContent = '订单来了';

// ✅ 合规装修：发装修申请（广播），等店主自己动工
hive.broadcast('order:created', order);
// user-shop/display.js 监听后自己更新自家通知区域
```

### 第10条：相似功能择主制（避免双头管理）

当两个商铺都想"算位置"时，按使用场景划分产权：

| 场景 | 产权归属 | 类比 |
|------|---------|------|
| 初始布局 | CardShop | 新房设计归开发商 |
| 拖拽实时位置 | DragShop | 搬家过程归搬家公司 |
| 吸附校正 | SnapShop | 装修对齐归监理 |

禁止：两个商铺平行实现相同功能（像两个物业同时收物业费）。

### 第11条：命名空间隔离（防重名）

所有名字必须带"姓氏"（商铺前缀）：

```javascript
// ✅ 合规（带姓氏）
hive.broadcast('card-shop:move:completed', data);
cssClass = 'card-shop-selected';

// ❌ 抽搐（全村都叫王建国）
hive.broadcast('moved', data);  // 谁都能触发，混乱
cssClass = 'selected';          // 可能冲突
```

## 渐进式演进（宪法第四章）

### 阶段1：摆摊验证（5-7千行）

- 特征：单文件，硬编码，快速试错
- 文件：main.js（5-7千行）
- 原则：先让地摊转起来，别想以后拆迁

```javascript
// 阶段1代码特征（单文件摆摊）
const cards = [];        // 数据直接放这里（还没进档案馆）
const containers = [];   // 容器数据

function createCard() {  // 逻辑直接写函数
  // ...
  render();              // 直接操作DOM（还没装修许可概念）
}
```

### 阶段2：开店正规化（5-7千行触发）

- 触发条件：单文件达到5-7千行（货物堆到天花板）
- 必须产出：《重构地图.md》（宪法第12条）

```markdown
# 重构地图（阶段2产出物）
## 商铺清单
1. card-shop（卡片管理）
   - 数据产权：cards数组（登记在DataStore）
   - 监听事件：card-shop:create, card-shop:delete
   - 原代码位置：main.js 行2831-2930

2. container-shop（容器管理）
   - 数据产权：containers数组
   - 监听事件：container-shop:folder-created
   - 原代码位置：main.js 行3311-4342

## 依赖关系
card-shop → 监听 → container-shop:folder-moved（卡片随文件夹移动）
```

目录结构：

```plain
project/
├── hive/
│   ├── dataStore.js       # 中央档案馆（新增）
│   ├── broadcast.js       # 广播站（新增）
│   └── registry.js        # 商铺注册表
├── capsules/              # 商铺街（原main.js拆分至此）
│   ├── card-shop/
│   │   ├── index.js       # 对外橱窗
│   │   ├── api.js         # 命令
│   │   ├── logic.js       # 内部工坊
│   │   └── clerk.js       # 档案代理（向DataStore申请）
│   └── container-shop/
│       └── ...
├── shared/                # 物业工具间（宪法第6条）
│   └── utils.js           # ≥2商铺使用时下沉至此
└── main.js                # 入口（变薄，只启动Hive）
```

### 阶段3：连锁加盟（插件化）

技术方案（宪法第13条）：

- Python单文件exe：绿色免安装，双击运行
- 职责：数据持久化（本地存档）+ 插件机制（.py扩展）
- 可选：机器码硬件锁（保护劳动成果）

```plain
project/
├── hive/                  # 物业核心（保持小内核）
├── capsules/              # 核心商铺（内置）
├── plugins/               # 加盟商铺（动态加载）
│   ├── export-csv/        # CSV导出插件
│   └── theme-dark/        # 暗黑主题插件
└── backend.exe            # Python本地后端（数据持久化）
```

## 与AI协作协议（宪法第五章）

### 红色警告规则（宪法第16条 - 强制执行）

当用户表述包含以下触发词，视为高风险区域：

| 触发类型 | 关键词 | AI义务 |
|---------|--------|--------|
| 约束强调 | "约束"、"不能影响"、"务必保证"、"特别注意"、"千万别" | 双重检查该约束 |
| 比喻补充 | "像...一样"、"比喻说"、"相当于"、"类似" | 验证类比边界 |

AI响应格式（必须遵守）：

```markdown
⚠️ **红色警告触发**：用户特别强调[约束/比喻内容]

**双重检查清单**：
- [ ] 检查是否违反数据产权唯一制（中央档案馆）
- [ ] 检查是否跳过状态单行道（收费站）
- [ ] 检查命名空间是否带商铺前缀
- [ ] 检查是否直接操作其他商铺DOM元素

**边界验证**：
比喻"[用户提供的比喻]"边界确认：该类比适用于[范围]，不适用于[范围]，已做[处理]。

**明确回应**：
您特别提到[内容]，我已确认[结果]，涉及修改[文件]，符合[宪法第X条]。
```

### 需求表述格式（用户→AI）

用户提需求时必须包含：

1. 场景：用户在做什么？（如"用户拖拽卡片时"）
2. 动作：发生什么？（如"卡片突然跳回原位"）
3. 约束（可选，触发红色警告）：不能影响什么？
4. 比喻（可选，触发红色警告）：像生活中什么情况？

示例：

```plain
需求：添加卡片删除功能。
场景：用户右键点击卡片选择删除。
动作：卡片从画布消失，相关吸附关系解除。
约束：不能影响其他卡片的吸附状态（只删相关线，不断其他线）。
比喻：像拆乐高积木，只拆目标积木，不碰相邻的。
```

### AI主动义务

无需用户提供，AI自动生成：

- 约束分析：自动识别此功能可能破坏的现有功能（如删除卡片会影响吸附关系）
- 生活比喻：自动提供类比解释（如"像餐厅传菜"）
- 宪法检查：自动确认代码符合防抽搐条约

⚠️ 特殊规则：若用户主动提供了约束或比喻（第3、4点），视为特别强调的高风险区域，AI必须：

1. 对该约束进行双重检查（列出检查清单）
2. 对该比喻进行边界验证（确认类比贴切无遗漏）
3. 在回复开头明确回应该强调点

## 绝对禁止（宪法附录红色警戒线）

| 禁止项 | 宪法条款 | 后果 | 检查方式 |
|--------|---------|------|---------|
| 🚫 提前优化 | 第1条 | 过度设计，地摊摆不起来 | 阶段1不写capsules目录 |
| 🚫 循环依赖 | 第12条附录 | 死锁（A等B，B等A） | 商铺A不import商铺B |
| 🚫 直接偷改 | 第7条 | 抽搐BUG（数据混乱） | 所有数据修改走DataStore |
| 🚫 通用命名 | 第11条 | 命名冲突（全村王建国） | CSS/事件必须带前缀 |
| 🚫 无照装修 | 第8条 | DOM冲突（页面抽搐） | 不操作其他商铺DOM元素 |

## 代码模板（宪法合规）

### 功能商铺模板

```javascript
// capsules/[shop-name]/index.js - 对外橱窗（唯一公共入口）
export function setup(hive) {
  // 1. 向中央档案馆登记数据产权（初始化）
  hive.dataStore.register('shop-name', initialData);

  // 2. 注册到商铺街
  hive.registry.register('shop-name', {
    commands: shopCommands,
    queries: { getData: () => hive.dataStore.getSnapshot('shop-name') }
  });

  // 3. 监听广播（处理其他商铺的消息）
  hive.on('other-shop:event', handleExternalEvent);
}

// capsules/[shop-name]/clerk.js - 档案代理（向中央档案馆申请）
export function updateData(id, changes) {
  // 唯一修改入口：向档案馆申请
  hive.dataStore.update('shop-name', (data) => {
    return data.map(item => item.id === id ? {...item, ...changes} : item);
  });
  // 档案馆自动广播'shop-name:changed'
}

// capsules/[shop-name]/display.js - 自家装修（DOM操作）
hive.on('shop-name:changed', (newData) => {
  // 只操作自家DOM区域（带姓氏的class）
  document.querySelectorAll('.shop-name-item').forEach(el => {
    // 更新显示
  });
});
```

### 中央档案馆模板

```javascript
// hive/dataStore.js - 中央档案馆（宪法第7条实现）
class CentralArchive {
  #deeds = new Map();  // 产权登记簿

  register(deed, data) {
    if (this.#deeds.has(deed)) throw new Error(`产权${deed}已登记`);
    this.#deeds.set(deed, JSON.parse(JSON.stringify(data)));
    return this.getSnapshot(deed);
  }

  update(deed, updaterFn) {
    if (!this.#deeds.has(deed)) throw new Error(`未登记产权${deed}`);
    const oldData = this.getSnapshot(deed);
    const newData = updaterFn(oldData);
    this.#deeds.set(deed, newData);
    // 广播变更（通过广播站）
    this.broadcast(`${deed}:changed`, newData);
    return newData;
  }

  getSnapshot(deed) {
    return Object.freeze(
      JSON.parse(JSON.stringify(this.#deeds.get(deed)))
    );
  }
}
```

### 广播站模板

```javascript
// hive/broadcast.js - 广播站（宪法第4条实现）
class CommunityBroadcast {
  #listeners = new Map();

  // 订阅（像听广播）
  on(event, handler) {
    if (!this.#listeners.has(event)) {
      this.#listeners.set(event, new Set());
    }
    this.#listeners.get(event).add(handler);
  }

  // 广播（像用大喇叭喊）
  emit(event, payload) {
    // 检查命名空间（必须带姓氏）
    if (!event.includes(':')) {
      console.warn(`⚠️ 广播${event}未带姓氏，违反宪法第11条`);
    }

    const handlers = this.#listeners.get(event) || new Set();
    handlers.forEach(handler => {
      try {
        handler(payload);
      } catch (err) {
        console.error(`商铺处理${event}时抽搐:`, err);
      }
    });
  }
}
```

## 使用示例（支持 Agent Skills 的 AI 编程助手）

用户输入：

```plain
用梦龙蜂巢开发法一代阶段2（开店正规化）开发一个卡片系统。
场景：用户可以拖拽卡片在画布上移动。
约束：拖拽过程中卡片实时跟随鼠标，但不能影响其他卡片的吸附关系（其他卡片不动）。
比喻：像拖动餐桌上的盘子，只动目标盘子，不碰其他餐具。
```

Kimi响应（必须包含红色警告）：

```plain
⚠️ **红色警告触发**：您特别强调"不能影响其他卡片的吸附关系"，并比喻"拖动盘子不碰餐具"。

**双重检查清单**：
- [x] 数据产权：卡片位置数据归中央档案馆登记（cards数组）
- [x] 状态单行道：拖拽位置更新必须经过DataStore.update('cards', ...)
- [x] 防越界：DragShop只广播位置变化，不直接操作其他卡片DOM
- [x] 命名空间：使用card-shop:move:progress和card-shop:move:completed

**比喻边界验证**：
"拖动盘子"类比确认：适用于单个对象位置变更，不适用于批量操作。已确保代码中只更新被拖拽卡片的坐标。

**明确回应**：
您特别提到不影响吸附关系，我已将吸附逻辑隔离在SnapShop中，DragShop仅负责位置计算，两者通过广播站解耦。

**生成文件**：
1. hive/dataStore.js - 中央档案馆（登记cards数组）
2. capsules/card-shop/clerk.js - 档案代理（申请位置更新）
3. capsules/drag-shop/logic.js - 拖拽逻辑（计算新位置）
4. capsules/snap-shop/logic.js - 吸附逻辑（监听位置变化决定是否吸附）
5. 重构地图.md - 记录依赖关系（DragShop → DataStore ← SnapShop监听）
```

## 升级指路：何时考虑二代形态

当系统出现以下「成年特征」之一，说明项目可能已超出一代的覆盖范围：

- **多个独立 UI 应用**共存于同一系统（需要消费者层与总台调度）
- 数据治理升级：**多库巢、表级产权、跨库事务编排**
  （一代档案馆也是真库，但产权治理停留在"唯一登记"粒度）
- 需要**权限/授权裁决**（角色、能力开关、审计）
- 需要**跨机分布式协作**（多库、任务包、回执）

出现信号时，AI 的义务是**向项目主人汇报并给出建议**，由主人决策。

**纪律（宪法第 1 条延伸）：是否升级到二代由项目主人决策，AI 不得自行升级。**
重型结构对小型项目是过度设计；主人可能有意保持轻量或另选实现路径。
擅自升级 = 浪费工作量 + 违背主人意图，属红色警戒线行为。

二代形态见配套 Skill：`menglong-hive-pro`（三层结构/能力注册/瘦商铺/多库巢）。完整仓库中位于 `skills/menglong-hive-pro/SKILL.md`。

## 交互纪律（弹窗三要素）

任何项目形态都适用的 UI 底线，新弹窗落地即须满足，不接受「后续补」：

1. **关闭按钮**：每个弹窗必须有 ×/取消/关闭 之一。
2. **ESC = 取消**：按 ESC 退出当前最上层弹窗，语义等同取消（不提交录入）。
   多弹窗叠加只关最上层；提交中（busy）不响应 ESC。
3. **禁止蒙层关闭**：模态弹窗与录入类侧栏一律不允许点遮罩关闭——
   误触一下，录入内容全没。查看类非模态浮层（预览驻留、导航抽屉）可例外。
4. **实现建议**：优先做全局 ESC 委派（按 z-index/DOM 序找最上层可见弹窗，
   触发其取消按钮以走原取消逻辑），不要给每个弹窗单独绑监听；
   组件库弹窗（如 Element Plus el-dialog / ElMessageBox）默认允许蒙层关闭，
   必须显式 `closeOnClickModal: false`。

来源：某生产项目弹窗审查教训（约 75 个弹窗中 22 处蒙层关闭违规、
55 处缺 ESC，均因此纪律缺失而返工）。
