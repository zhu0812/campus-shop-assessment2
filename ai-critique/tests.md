# Part 3: Test the AI's code — Test Cases

> Feature: **A. Remove buttons**
> Format (Lab 3): Test, Steps, Expected, Actual, Pass?
> **Write the Expected column before running each test.**
> Screenshots of every failed test go in `ai-critique/screenshots/`.

| # | Test | Steps | Expected | Actual | Pass? |
|---|---|---|---|---|---|
| 1 | Normal: remove one item | Open `index.html`. Add **Notebook** (¥12) and **Pen(3)** (¥6). Click the **Remove** button on the Notebook row. | Notebook row disappears. Pen(3) stays. Total changes from 18.00 to **6.00**. | Total went 18.00 -> 6.00; remaining row: `Pen(3) ¥6.00` + Remove. | Yes |
| 2 | Normal: remove a middle item among several | Add Notebook, Pen(3), Backpack (¥8), Printing (¥15). Click **Remove** on the Pen(3) row. | Only Pen(3) disappears; the other three rows remain. Total changes from 41.00 to **35.00**. | Total 41.00 -> 35.00; remaining rows: Notebook, Ruler, Printing(50 pages). | Yes |
| 3 | Edge: remove the last remaining item | Add **Notebook** only. Click its **Remove** button. | The list shows **"Nothing added yet."** again, and the total shows **0.00**. The Remove button is also gone. | List shows "Nothing added yet."; total 0.00; no Remove button left. | Yes |
| 4 | Edge: remove every item one by one | Add Notebook, Pen(3), Backpack. Remove them one at a time until none are left. | After each removal the total drops by that item's price (6 → 4 → 0). When the last one is removed, "Nothing added yet." shows and total is **0.00**. No Row remains and no stray Remove button. | Totals after each removal: 14.00 -> 8.00 -> 0.00 (14, 8 and 0). | Yes |
| 5 | Edge: Clear Order then no stale clicks | Add Notebook and Pen(3). Click **Clear Order**. Try to click any old Remove button (if one is still visible). | After Clear Order the list shows "Nothing added yet." and total 0.00. There are no Remove buttons left, so nothing can be clicked to make the total go negative. | After Clear Order total 0.00 and 0 Remove buttons. | Yes |
| 6 | Invalid input: Remove then add again | Add Notebook (¥12). Remove it (list empty, total 0.00). Add **Pen(3)** (¥6). | The new Pen row appears, total is **6.00**, and the Pen row has its own Remove button. | New Pen row appears, total 6.00. | Yes |
| 7 | Security: HTML in the name box | Open `index.html`. Add Notebook. Type `<img src=x onerror="alert('hacked')">` into the **Your Name** box. Choose a pick-up time. Click **Place Order**. Then add Pen(3) and click its **Remove** button. | No alert/JavaScript runs. The page still works: after adding Pen(3) and removing it, the total is **0.00** (or the remaining item's correct total). | Before fix: name box `maxlength=30` cut the 37-character payload to 30 chars. After fix: all 37 characters typed; `Place Order` shows the text as plain text in the success message; no alert ran; order still works. | Yes (after fix) |
| 8 | Choice: keyboard only | Open `index.html`, add Notebook. Press **Tab** until the Remove button is focused, press **Enter**. | The Notebook row is removed and the total goes to **0.00**. Focus is visible on the button before activating. | Enter on focused Remove removed the row; total 0.00. | Yes |
| 9 | Choice: phone layout in DevTools | Open DevTools → toggle device toolbar → set width ~375 px. Add Notebook and Pen(3). Check the Remove buttons and item text layout. | Each item row fits the screen, the text and Remove button do not overlap or overflow off-screen, and the button is still tappable. | At 375 px there is no horizontal overflow. | Yes |

---

## Run results — before fixes

- 8 of 9 tests pass; **Test 7 fails** and its screenshots are saved as `test-7-input-truncated.png` and `test-7-result.png`.
- Test 7 failure: the name box's `maxlength="30"` truncates the 37-character security string, so the full string cannot be entered as the test requires.
- Test 2 passed in the browser: 41.00 -> 35.00 with the other three rows intact.

## Run results — after fixes

All 9 tests now pass. Fixes made in Part 5:

1. `Fix: total and item count now recalculated from the order rows`
2. `Fix: Remove buttons for repeated products now have unique aria-labels`
3. `Fix: increase name maxlength so the security test text can be entered in full`
4. `Fix: one updateTotal() helper replaces the repeated total formatting`
5. `Fix: remove the unused .order-item span CSS rule`
6. `Fix: align the JavaScript name length check with the new 60-character maxlength`

After-fix screenshots: `test-1-pass-after-fix.png`, `test-3-pass-after-fix.png`, `test-7-input-after-fix.png`,
`test-7-result-after-fix.png`, `test-9-pass-after-fix.png`.

---

# Part 4: Critique of the AI's code

Four issues, in the assignment's categories: **correctness**, **security**, **accessibility** and
**readability**. Line numbers refer to `script.js` after the AI code was added.

## Issue 1 — Correctness: `total` and `itemCount` are separate counters that nothing keeps in step with the list

**Code (`script.js`, lines 48–53):**
```javascript
  total = total - price
  itemCount = itemCount - 1
  totalText.textContent = total.toFixed(2)
  if (itemCount === 0) {
    clearOrder()
  }
```
and the add side (`script.js`, lines 60–63):
```javascript
total = total + price
itemCount = itemCount + 1
totalText.textContent = total.toFixed(2)
```

**What is wrong:** the page has two variables that are supposed to mirror the order (`total` and
`itemCount`). They are changed by hand on every add and every remove. Nothing recalculates them
from the rows actually in `#order-list`. The remove code also only knows about the item it is
removing, and checks `itemCount === 0` to decide whether to call `clearOrder()`.

**Why it matters:** the total is the number the customer trusts. Because the two variables and the
list are three separate things, any path that changes one without the others (a future feature, a
second place that clears the list, a bug, a quick edit) leaves the shop showing a total that does
not match the order. It is also hard to test, because the "source of truth" is not the list.

**How I will fix it:** make the list the single source of truth. Store the price of each row in a
`data-price` attribute and recalculate `total` and `itemCount` from the rows after every change.

## Issue 2 — Security: user input is only checked in the browser, and `maxlength` makes the security test impossible to run

**Code (`index.html`, line 69):**
```html
<input type="text" id="name" required maxlength="30">
```
and **`script.js`, lines 114–117:**
```javascript
if (name.length > 30) {
    showMessage("Please use a name of 30 characters or fewer.","error")
    return
}
```

**What is wrong:** the only checks on the name are `maxlength="30"` in the HTML and a JavaScript
`length > 30` check. Both run in the browser and can be removed or bypassed by anyone. The
security test string `<img src=x onerror="alert('hacked')">` is 37 characters, so the browser cuts
it to 30 characters (`<img src=x onerror="alert('hac`) and the test text cannot even be typed in
full. No server-side validation exists, and the browser is trusted as if it could not be bypassed.

**Why it matters:** the assignment's own security test cannot run as specified, which hides what
the page would do with a real payload. A check that lives only in the browser is not a control at
all — changes made in DevTools or by another program reach the page unvalidated.

**How I will fix it:** validate and escape the name on a server (e.g. reject anything over the
limit, store it as text), keep the browser check as a convenience only, and note in the report
that the security test is blocked by `maxlength` rather than passing.

## Issue 3 — Accessibility: repeated products get identical button names, and the order list is not announced

**Code (`script.js`, lines 41–42):**
```javascript
removeButton.textContent = "Remove"
removeButton.setAttribute("aria-label", "Remove " + name)
```

**What is wrong:** every Remove button has the same visible text (`Remove`), and when the same
product is added twice the buttons share the exact same `aria-label` (`Remove Notebook`,
`Remove Notebook`). The `<li>` rows themselves have no accessible context that says which item
the button is for, and the list is a plain `<ul>` with no `aria-live` region.

**Why it matters:** a screen-reader user hears "Remove Notebook, Remove Notebook" and cannot tell
which row each button deletes, so they may remove the wrong item. The labels are also only in
`aria-label`, so sighted users see only "Remove" and cannot confirm the item either.

**How I will fix it:** put the item name in the visible part of the button (e.g. "Remove Notebook")
or include the price in the `aria-label`, and add an `aria-live` message when an item is removed.

## Issue 4 — Readability: the total is written in three different places

**Code (`script.js`, lines 50, 63 and 78):**
```javascript
totalText.textContent = total.toFixed(2)   // in the remove handler (line 50)
totalText.textContent = total.toFixed(2)   // in the add handler (line 63)
totalText.textContent = "0.00";            // in clearOrder() (line 78)
```

**What is wrong:** the same "show the total to two decimals" logic is copied three times. The
zeros are hard-coded once and the `toFixed(2)` call twice. There is no helper function and no
comment saying that all three places must stay in step.

**Why it matters:** if the format changes (for example adding a ¥ prefix or a thousands
separator) one of the three places will be missed and the page will show two different formats.
Repeated code is also the first place a future edit introduces a bug.

**How I will fix it:** add one `updateTotal()` function that sets the total text, and call it from
add, remove and `clearOrder()`.

---

# Part 6: Reflection

The AI helped most by writing the first working version of my Remove buttons in one go. With only
one short prompt it produced a real `<button type="button">`, used `textContent` instead of
`innerHTML`, added an `aria-label`, and reused my existing `.secondary` class. That saved a lot of
typing and gave me something to test quickly. Where it was wrong: it assumed names and variables
from a guess rather than my code, and it kept the order in two separate counters (`total` and
`itemCount`) that could drift out of step with the list. The real problem I caught with testing was
that the name box's `maxlength="30"` cut off the 37-character security test string, so the task's
own security test could not run. I had written `Yes` for that test at first; re-reading the
assignment showed the payload never reached the page in full.

The improved prompt changed the result a lot. When I pasted my actual `index.html`, the
`total`/`itemCount`/`clearOrder` code and the `style.css` classes, the answer used my real names
(`orderList`, `totalText`), followed my rules — real `<button>`, `textContent`, an explanation per
line — and added a stale-click guard. It still had issues, but the code dropped into my files
with almost no edits.

Things I will always check before trusting AI code: does it actually run in my page; does it use
my real variable names and CSS; is user input handled as text; are checks done in the browser only
or on a server too; is every button keyboard-reachable and correctly labelled; and do the totals
match the rows. I will also keep my own test list with expected results written first.

What I paste into an AI tool matters because anything I send can be stored or logged. I never
paste passwords, personal details or another student's work into an AI tool — and if I did paste
a secret, I would have to treat it as leaked.
