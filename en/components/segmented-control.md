# Segmented Control / 分段控制器

> Components · `id: segmented-control`

A segmented control groups a few visible choices and applies one at a time. Switch between week, month and year to change the range of a task chart.

**Aliases:** 分段选择 · 几个按钮连在一起 · 周月年切换 · segmented buttons

**Category:** Selection

## Name disambiguation

A segmented control is a compact mutually-exclusive switch for modes or filters. Tabs swap content panels. Radio is in-form single choice.

## When to use

- Choose a week, month or year for a chart.
- Change density or ordering in one view.

## When not to use

- Use a select for many or lengthy options.
- Use checkboxes for multiple selections.

## Variants

- **Filled** (填充分段) — A shared surface with a raised selection for utility interfaces.
- **Outlined** (描边分段) — An outer border with an accented selection.

## Implementation

**CSS:** `display: flex` `:checked` `:focus-visible`

Use native radios with the same name to retain arrow-key navigation. Give the group an accessible name and make selection visible beyond color. Aim for a 40px target height and update the result immediately.

## Agent task prompt

```text
Inspect existing components and tokens before implementing Segmented Control.
Requirements:
- Use native radios with the same name to retain arrow-key navigation. Give the group an accessible name and make selection visible beyond color. Aim for a 40px target height and update the result immediately.
- The selected option must agree with the displayed result.
- Exactly one option is selected; arrow keys move through the group.
- Support narrow screens, both themes and reduced motion.
- Add no dependencies.
Run existing checks and list changed files and validation results.
```

### Other prompt layers

**Basic:** Create a Segmented Control component. Choose a week, month or year for a chart.

**Design:** Design a Segmented Control with clear hierarchy and state feedback. A shared surface with a raised selection for utility interfaces. An outer border with an accented selection. The selected option must agree with the displayed result. Exactly one option is selected; arrow keys move through the group.

**Implementation:** Use native radios with the same name to retain arrow-key navigation. Give the group an accessible name and make selection visible beyond color. Aim for a 40px target height and update the result immediately.

## Related

- [radio](/interface-atlas-web/en/components/radio/) — Similar
- [tabs](/interface-atlas-web/en/components/tabs/) — Similar
- [switch](/interface-atlas-web/en/components/switch/) — Similar

## Confusable

- [tabs](/interface-atlas-web/en/components/tabs/) — Tabs map to content panels; segmented control to state or mode.
- [radio](/interface-atlas-web/en/components/radio/) — Radio is a form field; segmented control is a view switch.
- [switch](/interface-atlas-web/en/components/switch/) — A switch is on/off; a segmented control picks one of several.

## Applicable styles

`minimalism` `neobrutalism` `glassmorphism` `flat-design` `swiss-style` `neumorphism` `organic` `cyberpunk`

## Sources

- [W3C WAI — Accessible interaction patterns](https://www.w3.org/WAI/ARIA/apg/patterns/radio/)

---

JSON: `/interface-atlas-web/api/concept/components/segmented-control.json` · Site: /interface-atlas-web/en/components/segmented-control/
