# Task 2 — Colors, Typography and Styling Architecture

Difference between em and rem: em is relative to the font size of its parent or current element, while rem is always relative to the root html element's font size.

Why tokens are named by role (--color-primary) and not by value: Naming tokens by role keeps the design system semantic and easy to maintain, so the actual color value can be changed in one place without editing every CSS file.
