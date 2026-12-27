# CSE1IIT-BFSU 2026 — AI-Assisted Development and Critique (15%)

**Feature: A. Remove buttons**
**Repository link:** (replace with your GitHub/Gitee repository URL, e.g. https://github.com/zhu0812/campus-shop)

---

## 1. My feature

I chose **A. Remove buttons** for the Campus Stationery shop. Each item in the "Your Order"
list now has a Remove button that deletes that item and updates the total. The working feature is
in `index.html`, `script.js` and `style.css` of the repository; my evidence is in
`ai-critique/`.

---

## 2. Prompting

**Prompt 1 (short):**
> Add a remove button to each item in the "Your Order" list of my web shop, so clicking it
> removes that item and updates the total. Use JavaScript.

**Prompt 2 (with context):** the same request plus my real `index.html` order markup, the
`script.js` add/clear functions and `total` / `itemCount` variables, the `style.css` colour
variables and classes, and rules: use a real `<button>`, use `textContent` for user text, do not
rename existing variables, and explain each line.

**What changed when I added context:** the first answer was generic and guessed my variable names.
The second used my actual names (`orderList`, `totalText`, `clearOrder()`), reused `.secondary`,
followed the safety rules (a real `<button type="button">`, `textContent`, an `aria-label`), added
a guard against stale clicks, and explained every line. It fitted my shop with almost no edits.
See `ai-critique/prompts.md` for both prompts and the full answers.

---

## 3. Testing

All tests were written with the expected result first (Lab 3 format). Summary:

| # | Type | Expected | Before fix | After fix |
|---|---|---|---|---|
| 1 | Normal – remove one item | 18.00 -> 6.00, Pen stays | Pass | Pass |
| 2 | Normal – remove middle item | 41.00 -> 35.00, 3 rows stay | Pass | Pass |
| 3 | Edge – remove last item | "Nothing added yet.", 0.00 | Pass | Pass |
| 4 | Edge – remove all one by one | 14 -> 8 -> 0, empty list | Pass | Pass |
| 5 | Edge – Clear Order then no stale buttons | 0.00, 0 Remove buttons | Pass | Pass |
| 6 | Invalid input – remove then add again | new row, 6.00 | Pass | Pass |
| 7 | Security – HTML in the name box | no alert, full text shown, page works | **Fail** – `maxlength="30"` cut the 37-character payload | Pass |
| 8 | Keyboard only | Remove button works with Tab + Enter | Pass | Pass |
| 9 | Phone layout (375 px) | no overflow, button tappable | Pass | Pass |

Full table and screenshots are in `ai-critique/tests.md` and `ai-critique/screenshots/`.

---

## 4. Critique

**Issue 1 – Correctness: two counters that can drift from the list.**
Code: `total = total - price`, `itemCount = itemCount - 1`, `if (itemCount === 0) clearOrder()`
(`script.js` lines 48–53) and the add side (`total = total + price`, `itemCount = itemCount + 1`).
The total and count are changed by hand and nothing recalculates them from the rows actually in
`#order-list`. The total is the number the customer trusts, so if the counters ever disagree with
the page the shop shows the wrong amount. **Fix:** store each row's price in `data-price` and add
`recalculateOrder()`, which recounts `total` and `itemCount` from the rows after every change
(commit `Fix: total and item count now recalculated from the order rows`).

**Issue 2 – Security: checks happen only in the browser, and `maxlength` blocked the test.**
Code: `<input type="text" id="name" required maxlength="30">` (`index.html` line 69) and
`if (name.length > 30) { showMessage(...); return }` (`script.js` lines 114–117). The only checks
on the name are HTML/JS that anyone can bypass, and the 37-character security string
`<img src=x onerror="alert('hacked')">` was cut to 30 characters so the assignment's own security
test could not be typed in full. That hides what the page would do with a real payload.
**Fix:** raised `maxlength` to 60 and the JavaScript limit to match, so the full test string can
be entered; the page shows it as plain text via `textContent` and no alert runs. (A real site
would also validate and escape on a server.) Commits:
`Fix: increase name maxlength so the security test text can be entered in full` and
`Fix: align the JavaScript name length check with the new 60-character maxlength`.

**Issue 3 – Accessibility: repeated products get identical button names.**
Code: `removeButton.textContent = "Remove"` and
`removeButton.setAttribute("aria-label", "Remove " + name)` (`script.js` lines 41–42). When the
same product is added twice both buttons are announced as "Remove Notebook", so a screen-reader
user cannot tell which row each deletes. **Fix:** the label now includes the row number,
`"Remove " + name + " (item " + (itemCount + 1) + ")"` (commit
`Fix: Remove buttons for repeated products now have unique aria-labels`).

**Issue 4 – Readability: the total is formatted in three places.**
Code: `totalText.textContent = total.toFixed(2)` (lines 50 and 63) and
`totalText.textContent = "0.00"` in `clearOrder()` (line 78). If the format changes one place
will be missed. **Fix:** one `updateTotal()` helper used by add, remove and `clearOrder()`
(commit `Fix: one updateTotal() helper replaces the repeated total formatting`).

**Issue 5 – Design: dead CSS rule.**
Code: `.order-item span { white-space: pre-line; }` in `style.css`. It has no effect on the
single-line product names and adds noise. **Fix:** removed it (commit
`Fix: remove the unused .order-item span CSS rule`).

---

## 5. Reflection

The AI helped most by writing the first working version of my Remove buttons in one go: it used
a real `<button type="button">`, `textContent` instead of `innerHTML`, an `aria-label`, and my
existing `.secondary` class. Where it was wrong: it guessed variable names, kept the order in two
separate counters that could drift from the list, and its `maxlength="30"` cut off the
37-character security test string so the assignment's security test could not run — I had wrongly
marked it as passing at first. The improved prompt changed the result a lot: with my real HTML,
JS and CSS the answer used my actual names, followed my rules and needed almost no edits.
Before trusting AI code I will always check that it runs in my page, uses my real names and
styles, treats user input as text, does validation beyond the browser, is keyboard-reachable and
labelled, and keeps totals consistent with the rows. What I paste matters because anything sent
to an AI tool can be stored or logged — I never paste passwords, personal details or another
student's work.

---

## 6. AI use statement

I used **DeepSeek** (DeepSeek Harness, model **deepseek-flash**) as the AI assistant for Prompts 1
and 2 to produce the first version of the Remove buttons code. I wrote the tests, critique,
fixes and this report myself, using its output only as the starting point.
