# Combobox / 可搜索选择框

> Components · `id: combobox`

A combobox pairs a text field with a list of choices. Type part of a style name to narrow the list, then click a result or press Enter to select it.

**Aliases:** 可以搜索的下拉框 · 输入筛选选项 · 自动补全选择 · autocomplete

**Category:** Form

## When to use

- Choose a city, team member or style from a sizable known set.
- Filter while typing while preserving a clear committed value.

## When not to use

- Use radios for only two or three choices.
- Use a plain input when there is no suggestion set.

## Variants

- **Editable** (可输入筛选) — Type to filter suggestions.
- **Select only** (只选不输) — Choose a fixed value without free-form input.

## Implementation

**CSS:** `position: relative` `overflow-y: auto` `:focus-visible`

Keep focus in the input and point aria-activedescendant at the active option. Connect aria-expanded, aria-controls, listbox and option semantics. Support arrows, Enter and Escape, and reset the active index when filtering changes.

## Agent task prompt

```text
Inspect existing components and tokens before implementing Combobox.
Requirements:
- Keep focus in the input and point aria-activedescendant at the active option. Connect aria-expanded, aria-controls, listbox and option semantics. Support arrows, Enter and Escape, and reset the active index when filtering changes.
- The active descendant must reference an existing option.
- Clearing restores options; Escape closes the list.
- Support narrow screens, both themes and reduced motion.
- Add no dependencies.
Run existing checks and list changed files and validation results.
```

### Other prompt layers

**Basic:** Create a Combobox component. Choose a city, team member or style from a sizable known set.

**Design:** Design a Combobox with clear hierarchy and state feedback. Type to filter suggestions. Choose a fixed value without free-form input. The active descendant must reference an existing option. Clearing restores options; Escape closes the list.

**Implementation:** Keep focus in the input and point aria-activedescendant at the active option. Connect aria-expanded, aria-controls, listbox and option semantics. Support arrows, Enter and Escape, and reset the active index when filtering changes.

## Related

- [input](/interface-atlas-web/en/components/input/) — Similar
- [select](/interface-atlas-web/en/components/select/) — Similar
- [command-palette](/interface-atlas-web/en/components/command-palette/) — Similar

## Applicable styles

`corporate-memphis` `cyberpunk` `bento-grid` `minimalism` `flat-design` `swiss-style` `neobrutalism` `neumorphism`

## Sources

- [W3C WAI — Accessible interaction patterns](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)

---

JSON: `/interface-atlas-web/api/concept/components/combobox.json` · Site: /interface-atlas-web/en/components/combobox/
