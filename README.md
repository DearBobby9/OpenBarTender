# OpenBarTender
我把你这份《MenuBarGroups MVP 开发文档》完整读完了（整体方向对：**竖向展开 + 点击打开真实菜单**），但要做成“自用 + 网站 demo”级别的 MVP，需要**更收敛、更稳**：减少对“全量扫描/拖拽配置/隐藏图标”的依赖，把最难、最不稳定的部分先降级掉，保住核心爽点：**一个入口 → 竖向分组 → 一键打开真实菜单**。

下面给你一版**更适合 MVP 落地**、可以直接贴到网站的 Markdown 文档（我把它写成“能照着做”的工程文档，但尽量不复杂）。

---

```markdown
# MenuBarGroups（MVP v0.2）技术/实现文档（Demo 版）

> 目标：做一个“竖向分组打开菜单栏图标”的工具：  
> **一个菜单栏入口 → 面板里按组竖向展开 → 点子项直接打开该图标的真实菜单。**

---

## 0. TL;DR（你真正要做的 MVP 是什么）

- 菜单栏只放 **1 个入口图标（MenuBarGroups）**  
- 点击入口 → 弹出面板（Popover/Panel），里面是：
  - 组列表（Work / Dev / Media…）
  - 点组名 → 竖向展开该组成员（一列）
  - 点成员 → 打开该成员对应的 **真实菜单栏菜单**（不是你自己画菜单）
- 配置只做“够用”：组的增删改 + 成员增删 + 本地保存
- 复杂项（全量扫描、隐藏/移动、跨系统兼容、多显示器完美）都先不做或做降级

---

## 1. MVP 范围

### 1.1 必做（P0）
| 功能 | 说明 | MVP 取舍 |
|---|---|---|
| 权限引导 | 获取 Accessibility；可选 Screen Recording | 没权限就明确提示并禁用核心功能 |
| 分组 CRUD | 新建/重命名/删除组 | 简单表单即可 |
| “添加成员” Capture 模式 | 让用户用“点一下菜单栏图标”的方式添加到某个组 | 避免做复杂的全量枚举与拖拽配置 |
| 竖向展开 UI | 组内成员竖排列表（可滚动） | 这是卖点 |
| 激活真实菜单 | 点击列表项 → 打开该图标真实菜单 | 优先 AXPress；失败再 fallback 鼠标点击 |
| 本地持久化 | 保存 groups + items | UserDefaults/JSON 即可 |

### 1.2 可选（P1，做完 P0 再加）
| 功能 | 为什么放 P1 |
|---|---|
| 全局热键呼出面板 | 体验提升，但不是核心链路 |
| 搜索 | 体验提升 |
| 自动刷新/重解析 item | 解决重启后 item 变化；MVP 可容忍“需要重新 capture” |

### 1.3 明确不做（MVP Non-goals）
- ❌ 隐藏/移动真实图标（这会把项目变成 Bartender 级别复杂）
- ❌ Presets / Triggers / Spacing / Styling / Widgets / AppleScript
- ❌ “所有图标都能稳定识别并跨重启无缝恢复”（Demo 版不追求）

---

## 2. 核心体验（尽量用图讲清楚）

### 2.1 日常使用（1 个入口 → 竖向分组 → 点开真实菜单）

菜单栏：
```

[系统图标...] [MenuBarGroups ⬡]

```

点 ⬡ 后弹出面板：
```

┌─────────────────────────────┐
│  🔍 Search…  (P1)            │
│  Work (3)               ▼    │
│    [Slack]                   │
│    [VPN]                     │
│    [Calendar]                │
│  Dev (2)                ▶    │
│  Media (4)              ▶    │
└─────────────────────────────┘

```

点成员 [VPN]：
```

(系统弹出 VPN 的真实菜单)

```

> 面板行为：MVP 推荐 `.transient`（点外部自动收起）。  
> 如果你想做“常驻工具架”，后面再加 keep-open 选项。

---

### 2.2 添加成员（Capture 模式：用“点一下图标”代替“扫描所有图标 + 拖拽”）

设置页里每个组都有一个按钮：

```

Work  [ + Add by Click ]

```

进入 capture 模式后：
```

┌─────────────────────────────────────┐
│ Capture Mode                         │
│ 点击你想加入 Work 组的菜单栏图标       │
│ ESC 取消                              │
└─────────────────────────────────────┘

```

用户点击菜单栏上的某个图标（比如 Slack）→ 加入组 → 立刻能在组里看到它。

---

## 3. 技术路线（MVP 版：稳 > 全）

### 3.1 权限
- **Accessibility（必须）**：用来获取/操作菜单栏元素（press action、hit-test）
- **Screen Recording（可选）**：仅用于“显示真实图标图片”  
  - 没这个权限也能用：用 app 的应用图标 or SF Symbol 占位

> MVP 的取舍：  
> - **功能必须依赖 Accessibility**  
> - 图标图片不一定必须“完美复刻”，优先保证“点了能开菜单”

---

### 3.2 两条关键 API 原语（MVP 只需要这两条）

#### 原语 A：Hit-test（知道你点到的是哪个可访问性元素）
- 思路：用系统级 hit-test 在屏幕坐标 (x,y) 找到 AX element

```

mouse click at (x,y)
↓
AXUIElementCopyElementAtPosition(systemWide, x, y) → element

```

#### 原语 B：Press（让那个 element 打开菜单）
- 思路：对 element 执行 press action

```

element
↓ AXUIElementPerformAction(element, kAXPressAction)
(系统弹出真实菜单)

```

Fallback：如果这个 element 不支持 press / 或失败，再用 CGEvent 在它的 frame 中心点点击。

---

### 3.3 数据模型（MVP 版：简单但不致命）

#### Group
- id: UUID
- name: String
- icon: SF Symbol name（或自定义图片路径）

#### Item（被你 capture 到组里的那一个）
- id: UUID
- displayName: String（优先 title，其次 bundleName）
- bundleId: String?（尽量存）
- lastFrame: CGRect（用于 fallback 点击 & debug）
- iconPNG: Data?（可选）
- resolverHint: （可选）一些用于重解析的提示，比如：
  - lastSeenPID
  - title
  - indexInExtrasBar（非常不稳定，MVP 先不用也行）

> MVP 的现实策略：  
> - Demo 版允许“重启后需要重新 capture”  
> - 但要把 debug 信息存好：frame/title/bundleId，这样你后续做重解析不会从零开始

---

## 4. 模块拆分（最小可用集合）

```

┌──────────────────────────────┐
│ MenuBarGroups (NSStatusItem) │  ← 入口图标 + 打开面板
└───────────────┬──────────────┘
▼
┌──────────────────────────────┐
│ Panel UI (SwiftUI + AppKit)  │  ← 组列表 + 竖向成员列表 + capture 提示
└───────────────┬──────────────┘
▼
┌──────────────────────────────┐
│ Core Services                 │
│  - PermissionManager          │
│  - CaptureService             │  ← hit-test 获取 element + frame + title
│  - ActivatorService           │  ← AXPress / fallback click
│  - ConfigStore                │
└──────────────────────────────┘

```

**你会发现：这里故意没有“全量扫描器”。**  
因为 MVP 的风险点就是“扫描不全 + 标识不稳 + 维护成本高”。Capture 模式更像“人类帮你做标注”，稳得多。

---

## 5. 实现步骤（按“能跑”排序）

### Milestone 1：跑起来 + 权限
- App 启动 → 检测 Accessibility 权限 → 没有就弹系统提示 + 显示指引
- 入口 NSStatusItem 放到菜单栏
- 点击入口能打开一个空面板

验收：
- 能稳定弹出面板
- 权限状态显示正确

---

### Milestone 2：Capture 模式（核心）
- 设置页：创建组 + “Add by Click”按钮
- 进入 capture 模式后：
  - 监听一次鼠标点击（或让用户点击一个“Confirm Capture”按钮再点击菜单栏）
  - 用 hit-test 拿到 element
  - 读取 title / position / size
  - 生成 Item 写入 config

验收：
- 点一下菜单栏图标 → Item 出现在组里

---

### Milestone 3：竖向展开（核心 UI）
- 面板展示 groups
- 点组名展开该组成员（竖排可滚动）
- Row 展示：icon + name

验收：
- UI 与交互符合“竖向一列”的核心卖点

---

### Milestone 4：激活真实菜单（核心）
- 点击 row：
  - 优先对 element 执行 press action（如果你当时缓存不了 element，就用 lastFrame 中心点重新 hit-test 拿 element）
  - 如果 press 失败 → fallback 用 CGEvent 点击 lastFrame 中心

验收：
- 点 row → 真实菜单弹出可操作（至少对常见第三方图标）

---

### Milestone 5：持久化 + 基础 demo polishing
- groups/items 写入 UserDefaults 或 JSON
- app 重启后还能看到配置
- 加一个 “Re-capture / Remove” 按钮（MVP 很有用）

验收：
- 你能录屏做 demo：创建组 → capture → 在面板里点开真实菜单

---

## 6. 已知限制（写在网站上反而加分：诚实）
- 仅保证你常用的第三方菜单栏图标可用；系统图标/控制中心项可能不暴露可 press 的元素
- 重启后元素结构可能变化，MVP 可能需要重新 capture（后续可以做 resolver）
- 不处理隐藏/移动真实图标；这是下一阶段能力

---

## 7. Demo 展示脚本（给你录屏用）
1) 打开 app（第一次会提示 Accessibility 权限）
2) 打开设置：新建 Work 组
3) 点 “Add by Click”，点击 Slack/VPN 图标
4) 点击菜单栏入口图标 → 展开 Work → 点 Slack/VPN → 菜单弹出
5) 展示“竖向列表不会被刘海横向挤爆”

---

## 8. 最小 FAQ（写在 README / 网站）
- Q：为什么要权限？  
  A：因为需要通过辅助功能 API 识别并触发别的 App 的菜单栏元素，这是系统层能力。
- Q：为什么不直接把图标搬进面板里？  
  A：MVP 只做代理入口，真正的菜单仍由原 App 绘制，避免复刻复杂菜单逻辑。
```

---

## 关键修正点（相对你原文档 v1.0 的“收敛 + 增稳”）

这些是我读完你文档后觉得**MVP 必须改**的点（不然会很容易卡死在边界问题里）：

1. **菜单栏只保留 1 个入口**
   你原文档里“每个组一个 status item”，对“图标多到爆炸”的用户会把横向空间继续吃掉。Demo 版强烈建议单入口。

2. **用 Capture 模式替代“全量枚举 + 拖拽分配”作为 P0**
   全量枚举在 macOS 上天然不稳（系统项、helper 进程、多实例、无 title 等）；Capture 模式让用户“用一次点击做标注”，最省工程、最稳。

3. **激活策略：优先 AXPress，失败再 CGEvent 点击**
   你原文档把“模拟点击”当默认，但从稳定性/不抢鼠标体验来说，能 press 就 press；不能 press 再点（而且 hit-test + press 可以绕过部分坐标问题）。([Apple Developer][1])

---

## 关键依据（你可以在网站上写“Based on Apple APIs”）

* `AXUIElementCopyElementAtPosition`：在**屏幕左上为原点**的坐标系下做 hit-test，返回该位置的可访问性对象。([Apple Developer][2])
* `AXUIElementPerformAction`：让一个可访问性对象执行指定 action（例如 `kAXPressAction`）。([Apple Developer][1])
* `kAXPositionAttribute`：明确说明可访问性对象的坐标 `(0,0)` 是**显示菜单栏的屏幕左上角**。([Apple Developer][3])
* Quartz 全局显示坐标系：显示器的 origin 通常以**左上角**描述（Quartz Display Services 文档）。([Leopard ADC][4])
* `kAXExtrasMenuBarAttribute`：系统提供的可访问性属性之一，可用于拿到应用的“extras menu bar”（状态栏图标）。（MVP 里我建议先不依赖它做全量扫描，但它是后续可扩展点。）([Apple Developer][5])

---

## 可复核步骤（你写完 MVP 后怎么验证“真的对”）

1. **权限**：启动时能检测/引导开启 Accessibility（没有就无法 capture/press）
2. **Capture**：进入 capture 模式 → 点击一个第三方菜单栏图标 → 组里立刻出现一个条目
3. **Press 打开菜单**：点条目 → 真实菜单弹出（能点选菜单项）
4. **Fallback 点击**：人为把 press 关掉/让它失败 → fallback 仍能点开（至少对部分图标）
5. **持久化**：重启 app → 组仍在（如果 item 失效，显示“需重新 capture”，但不崩）

---

如果你下一步要把这个 MVP 真的写出来，我建议我们再补一份**“失败处理状态机”**（capture/press/fallback/失效/重新 capture 的状态迁移图），因为这种系统级工具最怕“看起来都对，偶尔卡死”，状态机写清楚能救命。

[1]: https://developer.apple.com/documentation/applicationservices/1462091-axuielementperformaction?utm_source=chatgpt.com "AXUIElementPerformAction(_:_:)"
[2]: https://developer.apple.com/documentation/applicationservices/1462077-axuielementcopyelementatposition?utm_source=chatgpt.com "AXUIElementCopyElementAtPos..."
[3]: https://developer.apple.com/documentation/applicationservices/kaxpositionattribute?language=objc&utm_source=chatgpt.com "kAXPositionAttribute | Apple Developer Documentation"
[4]: https://leopard-adc.pepas.com/documentation/GraphicsImaging/Conceptual/QuartzDisplayServicesConceptual/QuartzDisplayServicesConceptual.pdf?utm_source=chatgpt.com "Quartz Display Services Programming Topics"
[5]: https://developer.apple.com/documentation/applicationservices/kaxextrasmenubarattribute?utm_source=chatgpt.com "kAXExtrasMenuBarAttribute"
