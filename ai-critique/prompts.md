# Part 1: Prompt the AI — Prompts and Answers

> Feature chosen: **A. Remove buttons**

---

## Prompt 1 (first, simple)

Add a remove button to each item in the "Your Order" list of my web shop, so clicking it removes that item and updates the total. Use JavaScript.

### AI answer 1
I couldn't find your web shop's files in this workspace — there's no `index.html`, `script.js`, or `style.css` here (only your notes and assignment files). So I can't edit your actual shop directly. Below is the complete answer for **Prompt 1** in [prompts.md](<prompts.md>), written to match the code your assignment shows. Your instructions say to paste the full AI answer into `ai-critique/prompts.md`; I can do that for you if you'd like.

## Add a Remove button to each item in "Your Order"

Each order item gets its own **Remove** button. Clicking it deletes that item, subtracts its price from `total`, and updates the displayed total.

### `index.html`

Nothing in the "Your Order" HTML needs changing. Each `li` in `#order-list` will be created by JavaScript. The Remove `<button>` is also created by JavaScript and placed inside that `li`.

### `script.js`

Change where each item is added so that it is stored as an object with its name and price:

```javascript
const listItem = document.createElement("li")

const label = document.createElement("span")
label.textContent = name + " ¥" + price.toFixed(2)
listItem.appendChild(label)

const removeButton = document.createElement("button")
removeButton.type = "button"
removeButton.className = "secondary remove"
removeButton.textContent = "Remove"
removeButton.setAttribute("aria-label", "Remove " + name)
removeButton.addEventListener("click", function () {
  orderList.removeChild(listItem)
  total = total - price
  itemCount = itemCount - 1
  totalText.textContent = total.toFixed(2)
  if (itemCount === 0) {
    clearOrder()
  }
})

listItem.appendChild(removeButton)
orderList.appendChild(listItem)
```

Replace the two existing lines:

```javascript
const listItem = document.createElement("li")
listItem.textContent = name + " ¥" + price.toFixed(2)
orderList.appendChild(listItem)
```

with the full block above, and leave the rest of the `click` handler as it is.

### `style.css`

The Remove button reuses the existing `.secondary` style. If you want it to sit on the right side of the item row, add a small amount of CSS:

```css
#order-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
}

.remove {
  font-size: 0.85rem;
  padding: 0.25rem 0.6rem;
}
```

### How it works

- **Item text:** The product name and price go in a `<span>`, created with `textContent` (no `innerHTML`).
- **Remove button:** It is a real `<button type="button">`, so it is keyboard-accessible and does not submit the order form. `aria-label` tells screen readers which product it removes.
- **Click handler:** The handler closes over the specific `listItem` and `price`, so it removes only that item, subtracts its price, decrements `itemCount`, and updates `#total` to two decimal places.
- **Last item removed:** When `itemCount` reaches 0, `clearOrder()` runs. This shows "Nothing added yet." again and resets the total to `0.00`.
- **Existing behaviour:** `total`, `itemCount`, `clearOrder()`, and the order summary button keep working because the handler uses the same shared variables.

Two edge cases worth knowing: if two items have the same price, the handler's closure still subtracts the correct price. And after `clearOrder()`, the old items are gone from the list, so their buttons can't be clicked again.

Would you like me to copy this answer into [prompts.md](<prompts.md>) under **AI answer 1**?

---

## Prompt 2 (improved, with context)

You are helping me add a "Remove buttons" feature to my Campus Stationery shop.

My current code:

**index.html (relevant part)**
```html
<section id="order">
  <h2>Your Order</h2>
  <ul id="order-list">
    <li class="empty">Nothing added yet.</li>
  </ul>
  <p class="total">Total: ¥<span id="total">0</span></p>
  <button type="button" id="clear" class="secondary">Clear Order</button>
  <form id="order-form">
    <label for="name">Your Name</label>
    <input type="text" id="name" required maxlength="30">
    <label for="pickup">Pick-up time</label>
    <select id="pickup">
      <option value="">Choose a time</option>
      <option>12:00</option>
      <option>12:15</option>
      <option>12:30</option>
      <option>12:45</option>
    </select>
    <button type="submit">Place Order</button>
  </form>
  <p id="message" class="message" hidden></p>
</section>
```

**script.js (relevant part)**
```javascript
const addButtons = document.querySelectorAll(".add")
const orderList = document.querySelector("#order-list")
const totalText = document.querySelector("#total")
const clearButton = document.querySelector("#clear")
const form = document.querySelector("#order-form")
const message = document.querySelector("#message")

let total = 0
let itemCount = 0

addButtons.forEach(function (button) {
  button.addEventListener("click", function () {
    const name = button.dataset.name
    const price = Number(button.dataset.price)

    if (itemCount === 0) {
      orderList.textContent = " ";
    }

    const listItem = document.createElement("li")
    listItem.textContent = name + " ¥" + price.toFixed(2)
    orderList.appendChild(listItem)

    total = total + price
    itemCount = itemCount + 1
    totalText.textContent = total.toFixed(2)
  });
});

function clearOrder() {
  total = 0;
  itemCount = 0;
  totalText.textContent = "0.00";
  orderList.textContent = "";
  const empty = document.createElement("li");
  empty.className = "empty";
  empty.textContent = "Nothing added yet.";
  orderList.appendChild(empty);
}
clearButton.addEventListener("click", clearOrder);
```

**style.css (available colours and classes)**
- Colours (CSS variables): `--paper` #F8FAFC, `--blue` #1E3A8A, `--teal` #0F766E, `--text` #1E293B, `--card` #FFFFFF
- Buttons: `button` (teal background, white text), `.secondary` (white background, teal text, blue border)
- Order layout: `#order`, `.total`, `.message`, `.success`, `.error`

Rules:
- Use the existing classes and colours in `style.css` where possible; only add a small amount of new CSS if needed.
- The Remove button must be a real `<button>` element, so it is keyboard-accessible.
- Use `textContent` for any text that comes from user input; never use `innerHTML` for user input.
- Keep the existing `total`, `itemCount`, `clearOrder()` behaviour working: the Order summary button must stay correct after removals.
- Do not rename or remove existing variables or functions.
- Put the Remove button inside each order list item, and make it remove only that item, subtracting its price from `total` and decreasing `itemCount` by 1.
- Explain each line of code you add and where to put it.

### AI answer 2

## What changes and where

| File | Change |
|---|---|
| `index.html` | Nothing. The Remove button is created by JavaScript inside each `li`. |
| `script.js` | One block added inside the `.add` click handler, replacing the two lines that build `listItem`. |
| `style.css` | A small amount of new CSS at the end of the file. |

---

## 1. `script.js`

Inside the `.add` click handler, **replace these two lines**:

```javascript
const listItem = document.createElement("li")
listItem.textContent = name + " ¥" + price.toFixed(2)
orderList.appendChild(listItem)
```

**with this block** (everything else in the handler stays exactly as it is):

```javascript
const listItem = document.createElement("li")
listItem.className = "order-item"

const label = document.createElement("span")
label.textContent = name + " ¥" + price.toFixed(2)
listItem.appendChild(label)

const removeButton = document.createElement("button")
removeButton.type = "button"
removeButton.className = "secondary remove"
removeButton.textContent = "Remove"
removeButton.setAttribute("aria-label", "Remove " + name)
removeButton.addEventListener("click", function () {
  if (!listItem.parentNode) {
    return
  }
  orderList.removeChild(listItem)
  total = total - price
  itemCount = itemCount - 1
  totalText.textContent = total.toFixed(2)
  if (itemCount === 0) {
    clearOrder()
  }
})

listItem.appendChild(removeButton)
orderList.appendChild(listItem)
```

Then `clearOrder()` stays unchanged.

### Line-by-line explanation

- `const listItem = document.createElement("li")` — creates the order row (unchanged).
- `listItem.className = "order-item"` — gives the row a class so the new CSS can lay out the label and button side by side. Text content is no longer set directly on the `li`.
- `const label = document.createElement("span")` — holds the "name ¥price" text.
- `label.textContent = name + " ¥" + price.toFixed(2)` — uses `textContent` (not `innerHTML`), so a product name containing `<` or `&` is shown as plain text and cannot inject HTML.
- `listItem.appendChild(label)` — puts the text span inside the row.
- `const removeButton = document.createElement("button")` — a real `<button>` element, so it is focusable and can be activated with Enter or Space.
- `removeButton.type = "button"` — prevents the button from submitting `#order-form` if it is ever nested in a form.
- `removeButton.className = "secondary remove"` — reuses your existing `.secondary` style and adds `.remove` for the small sizing rule.
- `removeButton.textContent = "Remove"` — the visible button label.
- `removeButton.setAttribute("aria-label", "Remove " + name)` — screen readers announce "Remove Eraser" (for example) instead of a bare "Remove", so the user knows which item.
- `removeButton.addEventListener("click", function () {` — attaches one handler per item.
- `if (!listItem.parentNode) { return }` — safety guard: if the item was already removed (for example, Clear Order ran in between), the handler does nothing, so `total` and `itemCount` cannot be decremented twice.
- `orderList.removeChild(listItem)` — removes **only this row** from the list.
- `total = total - price` — subtracts this item's price (captured in the closure) from the shared `total`.
- `itemCount = itemCount - 1` — keeps the count in step.
- `totalText.textContent = total.toFixed(2)` — updates the visible total to two decimals.
- `if (itemCount === 0) { clearOrder() }` — when the last item is removed, shows the "Nothing added yet." placeholder and resets `total` to `0.00` through your existing function.
- `listItem.appendChild(removeButton)` — puts the button **inside** the `<li>`, after the label.
- `orderList.appendChild(listItem)` — adds the finished row to the order list.

**Why the Order summary button stays correct:** `total` and `itemCount` are the same shared variables the summary reads. Removal adjusts both, so the summary always matches the rows actually shown.

---

## 2. `style.css`

Add this small block at the end of `style.css`:

```css
.order-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
}

.order-item .remove {
  font-size: 0.85rem;
  padding: 0.25rem 0.6rem;
  flex-shrink: 0;
}

.order-item span {
  white-space: pre-line;
}
```

### Line-by-line explanation

- `.order-item` — turns each row into a flex container so the product text sits on the left and the Remove button on the right.
- `display: flex` — lays out the label and button in one line.
- `justify-content: space-between` — pushes the button to the far right of the row.
- `align-items: center` — vertically centres the button with the text.
- `gap: 0.5rem` — keeps a little space between long product names and the button.
- `.order-item .remove` — small sizing override so the button is compact next to the item text.
- `font-size: 0.85rem` — slightly smaller text than a main action button.
- `padding: 0.25rem 0.6rem` — smaller hit area that still fits your button styling.
- `flex-shrink: 0` — stops the button from being squashed on narrow screens.
- `.order-item span` — text-wrap rule for the product label only; `.empty` rows are not affected.

The button keeps `.secondary`'s existing colours (white background, teal text, blue border), so no new colour values are introduced.

---

## Result

- Each added item shows: **`Eraser ¥2.50`** on the left and a **Remove** button on the right.
- Clicking **Remove** deletes that one row, lowers the total, and updates `itemCount`.
- Removing the last item restores the "Nothing added yet." placeholder and total `0.00`.
- **Clear Order** and placing an order keep working exactly as before; after a clear, any stale remove clicks are ignored by the parent check.

One thing to check in your page: the lines `orderList.textContent = " "` in the add handler clear the empty placeholder the same way `clearOrder()` does, so behaviour is consistent. And since `orderList` only ever contains order rows after the first `add`, `clearOrder()` resets it to the placeholder correctly after removals.

---

## Comparison (Prompt 1 vs Prompt 2)

### My comparison

The first prompt produced a short, generic answer: it guessed how the order is built and only showed a remove-click block to replace existing code. The second prompt included my real index.html markup, the `total` / `itemCount` / `clearOrder()` functions and the existing `style.css` classes. The answer then used my actual variable names (`orderList`, `totalText`), reused the `.secondary` style and followed my rules: a real `<button type="button">`, `textContent` for the item text, an `aria-label` naming the item, a guard so a stale click cannot decrement the total twice, and a line-by-line explanation. It also added a small `.order-item` CSS rule instead of inventing new colours. The main improvement is fit and safety: the code drops straight into my files and handles clear-order and last-item edge cases better.
