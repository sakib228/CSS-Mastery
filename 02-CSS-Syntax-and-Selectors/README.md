<div align ="center"> <h1># 🎨 Phase 02 — CSS Introduction & Fundamentals</h1>
**Building a Strong Foundation in CSS Before Styling Real Interfaces**

<br/><br>

<p align="center">
  <img src="https://img.shields.io/badge/Phase-02-6C63FF?style=for-the-badge" alt="Phase 02">
  <img src="https://img.shields.io/badge/Topics-14%20Lessons-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="14 Lessons">
  <img src="https://img.shields.io/badge/Level-Beginner-00A98F?style=for-the-badge" alt="Beginner">
  <img src="https://img.shields.io/badge/Language-English%20%2B%20বাংলা-FF6B6B?style=for-the-badge" alt="English and Bangla">
</p>
</div>

A structured, beginner-to-intermediate reference repository covering CSS syntax, selectors, combinators, attribute matching, native CSS nesting, and hands-on practice exercises—with concise Bengali explanations, common mistakes, and interview questions.

## 📚 Table of Contents
- [Folder Structure](#folder-structure)
- [Topics & Notes](#topics--notes)
- [Quick Selector Reference](#quick-selector-reference)
- [How to Use This Repo](#how-to-use-this-repo)

---

## Folder Structure

```text
css-selectors/
├── README.md
├── 01.%20CSS%20Syntax.md
├── 02.%20Universal%20Selector.md
├── 03.%20Element%20Selector.md
├── 04.%20Class%20Selector.md
├── 05.%20ID%20Selector.md
├── 06.%20Grouping%20Selector.md
├── 07.%20Descendant%20Selector.md
├── 08.%20Child%20Selector.md
├── 09.%20Adjacent%20Sibling%20Selector.md
├── 10.%20General%20Sibling%20Selector.md
├── 11.%20Attribute%20Selectors.md
├── 12.%20Combining%20Selectors.md
├── 13.%20CSS%20Nesting%20Basics.md
└── 14.%20CSS%20Selector%20Practice.md
```

> **Tip:** তোমার repo-তে ফাইলগুলোর নাম যদি `01-css-syntax.md` বা `01_CSS_Syntax.md` হয়, তাহলে নিচের লিংকগুলোর `href` শুধু সেই অনুযায়ী বদলে নিলেই হবে।

---

## Topics & Notes

| # | Topic | Focus Area | File |
| :-: | :--- | :--- | :--- |
| 01 | CSS Syntax | Rules, declarations, comments, browser rendering | [01. CSS Syntax.md](./01.%20CSS%20Syntax.md) |
| 02 | Universal Selector | `*`, CSS reset, `box-sizing: border-box` | [02. Universal Selector.md](./02.%20Universal%20Selector.md) |
| 03 | Element Selector | Tag-based styling (`h1`, `p`, `button`) | [03. Element Selector.md](./03.%20Element%20Selector.md) |
| 04 | Class Selector | `.class`, reuse, multiple & modifier classes | [04. Class Selector.md](./04.%20Class%20Selector.md) |
| 05 | ID Selector | `#id`, uniqueness, ID vs Class | [05. ID Selector.md](./05.%20ID%20Selector.md) |
| 06 | Grouping Selector | Comma-separated shared rules | [06. Grouping Selector.md](./06.%20Grouping%20Selector.md) |
| 07 | Descendant Selector | Space combinator (`A B`) at any depth | [07. Descendant Selector.md](./07.%20Descendant%20Selector.md) |
| 08 | Child Selector | Direct child combinator (`A > B`) | [08. Child Selector.md](./08.%20Child%20Selector.md) |
| 09 | Adjacent Sibling Selector | Immediate next sibling (`A + B`) | [09. Adjacent Sibling Selector.md](./09.%20Adjacent%20Sibling%20Selector.md) |
| 10 | General Sibling Selector | All following siblings (`A ~ B`) | [10. General Sibling Selector.md](./10.%20General%20Sibling%20Selector.md) |
| 11 | Attribute Selectors | `=`, `^=`, `$=`, `*=`, `~=`, `\|=`, `i` flag | [11. Attribute Selectors.md](./11.%20Attribute%20Selectors.md) |
| 12 | Combining Selectors | Compound, nested, grouped & attribute combos | [12. Combining Selectors.md](./12.%20Combining%20Selectors.md) |
| 13 | CSS Nesting Basics | Native nesting, `&`, pseudo-classes, media queries | [13. CSS Nesting Basics.md]([./13.%20CSS%20Nesting%20Basics.md](https://github.com/sakib228/CSS-Mastery/blob/main/02-CSS-Syntax-and-Selectors/13.%20CSS%20Nesting%20Basics)) |
| 14 | CSS Selector Practice | 20 problems, solutions & playground project | [14. CSS Selector Practice.md](./14.%20CSS%20Selector%20Practice.md) |

---

## Quick Selector Reference

| Pattern | Meaning |
| :--- | :--- |
| `*` | Every element |
| `div` | All `div` elements |
| `.card` | Elements with class `card` |
| `#header` | Element with ID `header` |
| `h1, p` | Grouped selectors |
| `div p` | Any `p` inside `div` |
| `div > p` | Direct child `p` of `div` |
| `h2 + p` | First `p` immediately after `h2` |
| `h2 ~ p` | Any `p` after `h2` (same parent) |
| `[attr^="val"]` | Attribute starts with `val` |
| `[attr$="val"]` | Attribute ends with `val` |
| `[attr*="val"]` | Attribute contains `val` |

---

## How to Use This Repo

1. Read notes **01 → 13** in order and test the snippets in a local HTML/CSS file.
2. Solve Problems **01–20** in [14. CSS Selector Practice.md](./14.%20CSS%20Selector%20Practice.md) before checking the solutions.
3. Build the **CSS Selector Playground** challenge project to lock in the concepts.
