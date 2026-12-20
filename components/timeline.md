# 时间线 / Timeline

> 组件 · `id: timeline`

时间线按时间顺序排列事件，用时间和节点展示事情的先后经过。回顾设计项目时，可以从需求对齐一路看到原型评审，展开某个节点查看详情，也可以反转顺序先看最近的进展。

**别名:** 按时间排的记录 · 活动时间轴 · 事件进展记录 · activity timeline

**分类:** Data Display

## 适用场景

- 项目事件、订单流转和操作记录。
- 需要理解先后关系的叙事内容。

## 不适用场景

- 只需显示一个当前状态时使用徽标。
- 需要精确比较数值时使用表格或图表。

## 常见形式

- **连线时间轴** (Connected) — 节点与连线强调事件顺序。
- **事件卡片** (Event cards) — 独立卡片容纳较长事件描述。

## 实现要点

**CSS:** `border-inline-start` `position: relative` `display: grid`

用有序列表表达顺序，真实业务时间用 time 与 datetime。展开入口用按钮和 aria-expanded，排序改变时保留当前展开事件的稳定 ID。节点与连线只是装饰，不替代文字状态。

## 交给 Agent 的任务 Prompt

```text
先检查当前项目的组件与样式体系，复用已有能力实现时间线。
要求：
- 用有序列表表达顺序，真实业务时间用 time 与 datetime。展开入口用按钮和 aria-expanded，排序改变时保留当前展开事件的稳定 ID。节点与连线只是装饰，不替代文字状态。
- 切换顺序不改变事件与详情的对应关系。
- 折叠后仍保留时间和标题，按钮可被键盘操作。
- 窄屏可用，深浅色一致，尊重 reduced-motion。
- 不新增依赖。
运行项目现有检查，并列出修改文件及验证结果。
```

### 其余层级 Prompt

**Basic:** 创建时间线组件。项目事件、订单流转和操作记录。

**Design:** 设计时间线，以清楚的层级、可见的状态和明确的反馈为优先。节点与连线强调事件顺序。独立卡片容纳较长事件描述。切换顺序不改变事件与详情的对应关系。折叠后仍保留时间和标题，按钮可被键盘操作。

**Implementation:** 用有序列表表达顺序，真实业务时间用 time 与 datetime。展开入口用按钮和 aria-expanded，排序改变时保留当前展开事件的稳定 ID。节点与连线只是装饰，不替代文字状态。

## 相关概念

- [accordion](/interface-atlas-web/components/accordion/) — 相似概念
- [card](/interface-atlas-web/components/card/) — 相似概念
- [badge](/interface-atlas-web/components/badge/) — 相似概念

## 可搭配的风格

`vaporwave` `organic` `brutalism` `minimalism` `flat-design` `swiss-style` `neobrutalism` `editorial`

## Sources

- [MDN — HTML reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/time)

---

JSON: `/interface-atlas-web/api/concept/components/timeline.json` · 站点: /interface-atlas-web/components/timeline/
