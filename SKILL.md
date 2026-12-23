---
name: math-sense-quiz
description: 设计并生成「数感小挑战」——一款面向学龄前儿童（约 5-6 岁）、在 PAD 上运行的数感竞赛模拟单文件 HTML 工具。覆盖题目自动生成、限时作答、即时对错反馈、结果结算与错题回顾。当需要复刻、改造或扩展同类儿童口算/数感计时练习工具时使用。
---

# 数感小挑战 · 工具设计 Skill

## 1. 定位与设计目标

面向幼儿园大班儿童（约 5-6 岁）的**数感竞赛模拟**工具，对标班里 20 题、A/B/C 三选一、限时 3 分半的纸笔竞赛，让孩子在 PAD 上练**做题速度与节奏感**。

核心设计原则：
- **单文件、离线可用**：一个 `.html`，无外部依赖、无需联网、无需安装 App，发到平板用浏览器打开即可。
- **触控优先**：大按钮、禁双指缩放、禁选中、禁回弹，适配 PAD 横竖屏。
- **保护兴趣优先于刷分**：一次只跑一套，鼓励语以「跟自己比」为主，不横向比较、不制造挫败感。
- **答错不即时泄题**：答题过程中只提示「答错了」，正确答案留到结算页的错题回顾里统一看，避免打断思考、也避免孩子靠试错猜答案。

## 2. 需求规格（功能对照）

| 需求 | 实现 |
|---|---|
| 20 道题，A/B/C 三选一 | 默认 20 题，点击选项即答并自动进入下一题 |
| 小数及大数加减、巧算 | 自动生成，覆盖小数字加减、两位数/三位数加减、凑整/凑十/整百减/交换凑整 |
| 限时 3 分 30 秒 | 倒计时，最后 30 秒温和变色+脉动，到点自动结算 |
| 结束显示做题数、答对数 | 结算页显示做题个数、答对题个数、用时（秒），附错题回顾 |
| 右下角对错提示，显示后消隐 | 答对绿色「✓ 答对啦！」、答错橙色「✕ 答错了，再想想～」，滑入→停留→淡出消隐 |

三档可调（默认值即竞赛同款）：
- 题数：10 / **20** / 30
- 限时：2:30 / **3:30** / 5:00
- 难度：基础 `easy` / **标准 `std`** / 挑战 `hard`

## 3. 题目生成算法

数据结构：`{expr, answer, choices, type, typeLabel}`，`choices` 为含正确答案的 3 个互异非负整数并打乱。

### 3.1 题型分布（`makeQuestion(level)`）
按 `roll = Math.random()` 决定大类 `small / big / trick`：

| 难度 | small | big | trick |
|---|---|---|---|
| `easy` | <0.65 | 0.65–0.85 | ≥0.85 |
| `std`（默认） | <0.30 | 0.30–0.65 | ≥0.65 |
| `hard` | <0.20 | 0.20–0.55 | ≥0.55 |

### 3.2 各题型参数
- **small（小数字）**：加法 `a,b∈[3,19]`；减法 `a∈[8,24], b∈[2,a-1]`（保证非负）。
- **big（大数）**：加法 `a∈[28,199], b∈[16,99]`；减法 `a∈[60,260], b∈[18,min(120,a-5)]`。
- **trick（巧算，5 选 1）**：
  1. 凑整百：`a∈[88,99], b∈[23,79]`，如 98+47
  2. 互补凑整：`target∈{100,200}`，`a∈[0.25t,0.75t], b=t-a`，如 46+54
  3. 整百减：`a∈{100,200,300}, b∈[18,88]`，如 100−37
  4. 凑十连加：`a∈[6,9], b∈[3,8], c=10-a`，如 8+5+2
  5. 交换凑整：`a=末位5的两位数, b∈[12,39], c=100-a`，如 25+18+75

> 边界注意：互补凑整不要再叠加 `b<10` 补 100 之类的逻辑，否则会产生不适龄的大数；`target` 与 `a` 的取值已天然保证 `b` 合理。

### 3.3 干扰项构造
从 `deltas = [1,-1,2,-2,10,-10,9,-9,11,-11,20,-20]` 洗牌后依次取 `answer+d`，过滤掉负数、等于答案、重复项，取满 2 个；不足则用 `answer+2+pool.length` 补足。最后 `[answer].concat(pool)` 洗牌。

### 3.4 去重与打乱（`buildQuestions(count, level)`）
用 `seen[expr]` 去重，`guard < count*40` 防止死循环，生成后整体 `shuffle` 返回。每次题目都不同。

## 4. UI 设计规范

儿童向、明快但不刺眼，配色集中在 `:root` 变量，便于整体换肤：

```css
--bg1:#eef4ff; --bg2:#f6f0ff; --bg3:#fff5e9;   /* 渐变背景 */
--brand:#4a7cf0; --brand2:#7c5cff;              /* 主色蓝→紫 */
--ok:#27b07c; --ok-soft:#e4f8ef;                /* 答对绿 */
--warn:#f0932b; --warn-soft:#fff3e2;            /* 答错/紧急橙 */
--ink:#243247; --muted:#6b7a90; --line:#e6ecf7;
```

- **背景**：多层 `radial-gradient` 光斑 + `linear-gradient` 底色；卡片圆角 26px、顶部 6px 渐变彩条、柔和阴影。
- **开始页**：🚀 徽章 + 蓝紫渐变标题 + 三个浅色设置卡 + 渐变主按钮。
- **答题页**：计时器胶囊（最后 30 秒 `.urgent` 脉动）、进度条 + 跟随的 🚀 小火箭、题型胶囊、大号题目（`.pop` 弹入）、A/B/C 三列大按钮（字母标蓝/紫/橙）。
- **右下角 toast**：`position:fixed; right:22px; bottom:22px`，`show` 滑入、`leave` 上移淡出、`hide` 隐藏，`pointer-events:none` 不挡点击。
- **结果页**：🏆 奖杯 + 三色统计卡（做题数蓝 / 答对数绿 / 用时紫）+ 鼓励语 + 错题回顾 + 再来一套。
- **响应式**：`@media (max-width:480px)` 收紧内边距与选项高度。

## 5. 交互状态机

三页切换：`show('page-start' | 'page-quiz' | 'page-result')`，通过 `.hide` 控制显隐。

`state` 关键字段：
```
count, seconds, level, questions, idx, done, correct,
results[], startAt, endAt, timerId, locked, finished
```

- **start()**：读取设置 → `buildQuestions` → 重置全部计数与 `locked=false, finished=false` → 显示答题页 → 启动 `setInterval(tick, 200)`。
- **tick()**：`left = seconds - floor((now - startAt)/1000)`；`left<=0` 调 `finish()`；`left<=30` 加 `.urgent`。
- **answer(idx)**：`if(locked||finished) return` → 判定 `ok` → 累加 `done/correct`、记录 `results` → `locked=true` → 选中项加 `.pick-ok/.pick-no` → `showToast(ok, stay)` → `setTimeout` 后进入下一题（或 `finish()`）。
  - 停留节奏：`stay = ok ? 380 : 520`（毫秒），提示在 `stay+260` 隐藏，下一题在 `stay+240` 渲染——既看得清又不拖慢竞赛节奏。
  - **答错不显示正确答案、不高亮正确选项**，只把所选标错。
- **showToast(ok, stayMs)**：清除旧定时器 → 设文案与配色 → 强制回流 `void t.offsetWidth` 触发入场 → `setTimeout` 加 `.leave` 与 `.hide`。
- **finish()**：`if(finished) return` 幂等守卫 → 停计时、清 toast 定时器 → 计算用时 `min(seconds, round((endAt-startAt)/1000))` → 按正确率给鼓励语 → 渲染错题回顾（此处显示正确答案）→ 显示结果页。
  - `state.finished` 同时防止「计时到点」与「答完最后一题」两条路径重复结算，以及答题 `setTimeout` 回调在结算后再推进题目。

## 6. PAD 适配要点

- `viewport`：`maximum-scale=1.0, user-scalable=no, viewport-fit=cover`
- `body`：`touch-action:manipulation; overscroll-behavior:none; user-select:none`
- 监听 `gesturestart` 并 `preventDefault()` 阻止双指缩放
- 选项 `min-height:118px`、数字 `clamp(28px,4.8vw,40px)`，保证手指点按面积
- `-webkit-tap-highlight-color:transparent` 去除点击高亮

## 7. 校验方法

用 Node 抽出 `<script>` 做纯函数校验（`makeQuestion` / `buildQuestions` / `fmtTime`），对每个难度各生成 20 题，检查：
1. 表达式可解析、计算结果 === `answer`
2. `choices.length === 3` 且三者互异、`answer ∈ choices`
3. 无负数选项、同套内无重复表达式
4. `new Function(code)` 语法检查、所有 `$('id')` 引用的 id 均存在于 HTML

基线结果：3 难度 × 20 题，答案/表达式错误 0、重复选项 0、负选项 0。

## 8. 扩展方向

- 专项模式：只练巧算 / 只练大数（改 `makeQuestion` 的 `kind` 分布或加过滤参数）
- 鼓励机制：连对 N 题给小星星（在 `state` 加 `streak` 计数）
- Whitelist 题型：按教学进度固定某几类巧算
- 部署：复制为发布目录的 `index.html`，注入访问统计脚本后发布为静态站点，可得到平板可直接打开的在线链接

## 9. 育儿向设计说明

本工具服务于「检验做题速度与节奏感」，不是刷题机。建议一次只跑一套（3 分半）即停，鼓励「这周比上周多做对 1 题」。即时反馈只给对错不给答案，是为了让孩子先自己想、不形成试错依赖；正确答案集中在结算后回顾，配合正面鼓励语，减少「慢/错」与负面情绪的绑定。
