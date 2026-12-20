# 评分 / Rating

> 组件 · `id: rating`

评分让用户从有限的等级中选择一档来表达满意程度，每一档都可以配上文字说明。评价使用体验时，悬停在星星上可以预览对应的评价，点选星级后再提交这次反馈。

**别名:** 点星星评分 · 五颗星评价 · 满意度打分 · star rating

**分类:** Feedback

## 适用场景

- 收集一次服务或产品体验的满意度。
- 有明确等级定义的轻量反馈。

## 不适用场景

- 需要解释问题原因时还应提供文本反馈。
- 精确的数量或测量值应使用数字输入。

## 常见形式

- **星级评分** (Stars) — 五级星标，每档带文字说明。
- **感受评分** (Sentiment) — 用表情或符号表达满意程度。

## 实现要点

**CSS:** `:checked` `:focus-visible` `transform: scale()`

单选评分可使用同名 radio。每档设置可访问名称，悬停预览不能覆盖已确认分值。未评分时禁用提交；尊重 reduced-motion。只读星级不要使用可交互角色。

## 交给 Agent 的任务 Prompt

```text
先检查当前项目的组件与样式体系，复用已有能力实现评分。
要求：
- 单选评分可使用同名 radio。每档设置可访问名称，悬停预览不能覆盖已确认分值。未评分时禁用提交；尊重 reduced-motion。只读星级不要使用可交互角色。
- 悬停只预览，移开后恢复已选分数。
- 零分值代表未选择，提交后有明确反馈。
- 窄屏可用，深浅色一致，尊重 reduced-motion。
- 不新增依赖。
运行项目现有检查，并列出修改文件及验证结果。
```

### 其余层级 Prompt

**Basic:** 创建评分组件。收集一次服务或产品体验的满意度。

**Design:** 设计评分，以清楚的层级、可见的状态和明确的反馈为优先。五级星标，每档带文字说明。用表情或符号表达满意程度。悬停只预览，移开后恢复已选分数。零分值代表未选择，提交后有明确反馈。

**Implementation:** 单选评分可使用同名 radio。每档设置可访问名称，悬停预览不能覆盖已确认分值。未评分时禁用提交；尊重 reduced-motion。只读星级不要使用可交互角色。

## 相关概念

- [radio](/interface-atlas-web/components/radio/) — 相似概念
- [slider](/interface-atlas-web/components/slider/) — 相似概念
- [button](/interface-atlas-web/components/button/) — 相似概念

## 可搭配的风格

`retro-futurism` `y2k` `memphis` `flat-design` `minimalism` `neobrutalism` `neumorphism` `organic`

## Sources

- [W3C WAI — Accessible interaction patterns](https://www.w3.org/WAI/ARIA/apg/patterns/radio/)

---

JSON: `/interface-atlas-web/api/concept/components/rating.json` · 站点: /interface-atlas-web/components/rating/
