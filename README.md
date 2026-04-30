# 🏠 CSS Selectors — House Layout Assignment

A beginner-friendly project to understand and practice CSS selectors
using a simple House Layout with three rooms.

## 🔗 Live Demo
👉 https://nfizza01-svg.github.io/CSS-Selectors-House-Layout/

## 📋 About
This project demonstrates how different CSS selectors target HTML
elements using only `color` and `background-color` properties.

## 🏗️ House Structure
The page contains a House with 3 rooms:
- 🛋️ **Living Room** — A bright and cozy space to relax and unwind.
- 🍳 **Kitchen** — Where delicious meals are prepared every day.
- 🛏️ **Bedroom** — A peaceful retreat for rest and sweet dreams.

## 🎯 CSS Selectors Used

| # | Selector | Targets | Effect |
|---|----------|---------|--------|
| 1 | `h2` (Type) | All room headings | Text color → Blue |
| 2 | `.bedroom` (Class) | Bedroom div | Background → Light Blue |
| 3 | `#kitchen` (ID) | Kitchen div | Text color → Orange |
| 4 | `#house > .room` (Child) | Direct children of house | Background → Light Gray |
| 5 | `#living-room + .room` (Adjacent Sibling) | Room after Living Room | Background → Light Green |
| 6 | `#kitchen ~ .room` (General Sibling) | All rooms after Kitchen | Background → Light Pink |

## 📁 Files
- `index.html` — HTML structure of the house layout
- `style.css` — All CSS selector styles

## 💡 Key Learnings
- Difference between type, class, and ID selectors
- How combinator selectors (child, sibling) work
- How CSS cascade and specificity affects styling
