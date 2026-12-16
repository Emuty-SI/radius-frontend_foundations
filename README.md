# Task 3 — Positioning and Interactive States

**Why the card needs position: relative for the badge:** It makes the card the positioned containing block for the absolutely positioned .card\_\_badge, so the badge stays anchored to the card's top-right corner instead of the page.

**Why the required attribute is still needed next to the ::after asterisk:** The ::after asterisk is only a visual CSS marker, while the HTML required attribute is still required to enforce browser validation and tell assistive technologies that the field must be filled.
