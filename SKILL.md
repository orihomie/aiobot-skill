---
name: aiobot
version: 0.3.0
description: >
  UX Design System for building Telegram bot interfaces with aiogram 3.x + aiogram-dialog.
  Defines how to structure navigation, pagination, data input flows, multi-select, feedback,
  and error handling in chat-based UI. Use this skill whenever building or extending a Telegram
  bot — whether the user mentions "telegram bot", "aiogram", "dialog", "bot screen", "bot menu",
  "inline keyboard", "pagination", "bot flow", or asks to "add a screen", "create a form",
  "build a list view". Also triggers on commands: /aiobot, /aiobot new, /aiobot rework,
  /aiobot partial-rework. This is a UX reference that teaches the agent how to think about
  chat-based interfaces so the output follows a consistent, production-tested design language.
---

# Telegram Bot UX Design System

This document defines a design system for building Telegram bot interfaces. It is the product of iterating on a production bot and describes **how users interact with the bot** — navigation, data display, input collection, feedback, and error recovery.

The technical foundation is **aiogram 3.x** (bot framework) + **aiogram-dialog 2.x** (stateful dialog windows), but the UX principles apply broadly to any chat-based UI.

When building any Telegram bot feature, consult the relevant section below. For widget-level API details, read `references/widgets.md`. For implementation patterns (middlewares, repos, config), read `references/implementation.md`.

---

## Commands

This skill supports three commands. When invoked, follow the corresponding workflow.

### `/aiobot new`

**Goal:** scaffold a new bot project that follows this design system from the start.

1. Ask the user: what does the bot do? What are the main screens/features?
2. Create the `.aiodesign/` folder structure (`components/`, `windows/`, `flows/`).
3. Design the **screen map** — list every screen, group them into Dialogs, define StatesGroups.
4. Write wireframes for every screen in `.aiodesign/windows/`, reusable components in `components/`, and user journeys in `flows/`.
5. For each screen, decide which UX component it uses (list+pagination, input flow, multi-select, static menu).
6. Generate the project structure following `references/implementation.md` (dispatcher, routers, middlewares, config, repos).
7. Generate dialog modules — one per feature, with getters, handlers, and Window definitions. Add `# UX: .aiodesign/windows/<file>.md` comments. Add `## References` sections to wireframes.
8. Wire everything: routers into dispatcher, `setup_dialogs()`, middleware chain, reply keyboard.
9. Every generated screen must pass the **Screen Composition Checklist** (Section 12).

### `/aiobot rework`

**Goal:** audit and fully rebuild the UX of an existing bot to match this design system.

1. Scan the entire project — find all handlers, dialogs, keyboards, state groups.
2. Compare each pattern against this design system. Build a **gap report**:
   - Navigation: is RESET_STACK used for top-level? Are detail views pushed?
   - Pagination: manual `_paginate()` + `dialog_data` or something else?
   - Input flows: step-per-screen? Validation without advancing? Message cleanup?
   - Multi-select: toggle component with emoji checkboxes?
   - Feedback: callback.answer() on every click? Correct hierarchy?
   - Callback data: namespaced `category:action:id`?
   - Error handling: stale buttons, empty states, missing context?
   - i18n: string constants or hardcoded text?
3. Present the gap report to the user. **Do not change code yet.**
4. After user confirms, create `.aiodesign/` structure if it doesn't exist. Write wireframes for all existing screens.
5. Rewrite screen by screen, starting from navigation model and working inward. Update wireframes and add bidirectional references.
6. After each screen rewrite, verify against the Screen Composition Checklist.

### `/aiobot partial-rework`

**Goal:** rework a specific part of an existing bot's UX.

The user specifies what to rework — a single dialog, a component type, or a pattern. Examples:
- `/aiobot partial-rework` "переделай пагинацию в catalog.py"
- `/aiobot partial-rework` "добавь multi-select фильтр в список товаров"
- `/aiobot partial-rework` "проверь callback data на коллизии"

1. Read the target file(s) or scan for the target pattern.
2. Compare current implementation against the relevant section of this design system.
3. Show the user what will change and why (brief diff summary).
4. After user confirms, apply the changes.
5. Verify the changed screens against the Screen Composition Checklist.

---

## 1. Wireframe Notation & `.aiodesign/` Project Structure

### Overview

Every project using this design system maintains a `.aiodesign/` folder — a set of text wireframes that describe every screen, reusable component, and user flow. Wireframes are the **source of truth for UX intent**: they describe *what the user sees and can do*, not how the code implements it.

When the agent builds or modifies a dialog, the workflow is:
1. Write/update the wireframe in `.aiodesign/`
2. Implement the code that renders it
3. Add bidirectional references between wireframe and code

### Folder Structure

```
.aiodesign/
├── components/          # Reusable UI blocks (paging, multi-select, etc.)
│   ├── paging.md
│   └── multi-select.md
├── windows/             # Individual screens (one file = one Window)
│   ├── main-menu.md
│   ├── market-list.md
│   └── offer-detail.md
└── flows/               # Multi-screen user journeys
    ├── create-offer.md
    └── onboarding.md
```

When `/aiobot new` is invoked, create this folder structure as part of project scaffolding. When `/aiobot rework` is invoked, generate `.aiodesign/` from the existing codebase.

### Wireframe Syntax

A wireframe describes one screen (window) or one component using a minimal text notation.

#### Elements

| Syntax | Meaning | Example |
|--------|---------|---------|
| `< text >` | Dynamic text (rendered from data) | `< You have {count} offers >` |
| `[ Button ]` | Tappable button | `[ ← Back ]` |
| `[ component.md ]` | Reference to a reusable component | `[ paging.md ]` |
| `+++` | Separator between content and button area | `+++` |
| `###` | Screen boundary (separates multiple screens in a flow) | `###` |
| Plain text | Static text, title, label | `Select a currency:` |

#### Layout rules

- Buttons on the **same line** render in a **single row**: `[ Help ]  [ Profile ]`
- Buttons on **separate lines** render in **separate rows**:
  ```
  [ Help ]
  [ Profile ]
  ```
- Grid layout is indicated by multiple buttons per line:
  ```
  [ ☑ USD ]  [ ☐ EUR ]  [ ☑ GBP ]
  [ ☐ JPY ]  [ ☑ CHF ]  [ ☐ AUD ]
  ```

#### Example window wireframe (`.aiodesign/windows/market-list.md`)

```
Market

< {count} offers available >

< Offer: {give} → {receive}, rate {ratio} >
< Offer: {give} → {receive}, rate {ratio} >
< ... >

[ paging.md ]

+++

[ Filters ]  [ My Offers ]
[ ← Main Menu ]
```

### Component Files

Components are reusable UI blocks that appear in multiple windows. A component file defines **states** — visual variations depending on context.

#### Example: `.aiodesign/components/paging.md`

```
# Paging

Paginated navigation for lists.

state:first
  [ 1/{total} ]  [ ▶ ]

state:middle
  [ ◀ ]  [ {page}/{total} ]  [ ▶ ]

state:last
  [ ◀ ]  [ {total}/{total} ]

state:single
  (hidden — no pagination shown)
```

#### Example: `.aiodesign/components/multi-select.md`

```
# Multi-Select

Grid of toggleable items with checkbox emoji.

state:some_selected
  [ ☑ {item} ]  [ ☐ {item} ]  [ ☑ {item} ]
  [ ☐ {item} ]  [ ☑ {item} ]  [ ☐ {item} ]
  [ Select All ]

state:all_selected
  [ ☑ {item} ]  [ ☑ {item} ]  [ ☑ {item} ]
  [ ☑ {item} ]  [ ☑ {item} ]  [ ☑ {item} ]
  [ Deselect All ]
```

### Flow Files

Flows describe multi-screen user journeys by referencing window files in sequence. They show the path a user takes and branching points.

#### Example: `.aiodesign/flows/create-offer.md`

```
# Create Offer Flow

Linear flow for publishing a new exchange offer.

### select-give.md
Select the currency you're giving.

### select-receive.md
Select the currency you're receiving.

### set-ratio.md
Enter the exchange rate.
→ validation error: stay on this screen
→ valid: advance

### set-minimum.md
Enter minimum transaction amount.

### offer-confirm.md
Review all details.
→ [ Confirm ]: publish and go to offer-detail.md
→ [ Edit ]: back to select-give.md
→ [ Cancel ]: back to market-list.md
```

### Bidirectional References

Every wireframe and its implementing code must reference each other.

**Code → Wireframe** (comment at the top of the dialog module):

```python
# UX: .aiodesign/windows/market-list.md
```

**Wireframe → Code** (section at the bottom of the wireframe file):

```markdown
## References

- Dialog: `app/dialogs/market/list.py`
- StatesGroup: `Market.market`
- Getter: `market_list_getter()`
```

This enables the agent to navigate in both directions: from a wireframe request to the code that needs changing, and from code to the UX intent it implements.

### Rules

1. **No code in wireframes.** No widget IDs, no getter function names, no state names, no `switch_to()`. Wireframes describe *what the user sees*.
2. **One window = one wireframe file.** Even if a window is simple, it gets its own file. This keeps the mapping 1:1.
3. **Components are shared.** If two windows use pagination, they both reference `[ paging.md ]` — don't duplicate the pattern.
4. **Flows reference windows by filename.** Use `### filename.md` to point to the window wireframe. The flow describes the *journey*, not the screen details.
5. **Keep wireframes updated.** When code changes the UX of a screen, update its wireframe. When a wireframe changes, update the code.

---

## 2. Entry Points & Persistent Menu

### How Users Enter the Bot

There are four entry points into the bot. Each has its own logic:

| Entry | Trigger | Behavior |
|-------|---------|----------|
| `/start` | User taps "Start" or sends `/start` | Check user role, show main menu or entry gate |
| `/start <payload>` | Deep link (`t.me/bot?start=offer_42`) | Parse payload, route to specific screen (e.g., offer view) |
| Reply keyboard tap | User taps persistent bottom button | Match button text to action, start corresponding dialog |
| Notification callback | User taps button on a notification message | Parse callback data prefix, open relevant dialog |

Deep link payloads are parsed from the `/start` message text:
```python
parts = message.text.split(maxsplit=1)
payload = parts[1].strip() if len(parts) > 1 else ""
```

### Reply Keyboard (Persistent Bottom Menu)

The reply keyboard sits at the bottom of the chat and is always visible. It provides quick access to top-level sections:

```
┌─────────┬─────────┐
│  Help   │ Profile │
├─────────┴─────────┤
│      Market       │
└───────────────────┘
```

Implementation:
```python
def fast_menu():
    return ReplyKeyboardMarkup(
        keyboard=[
            [KeyboardButton(text="Help"), KeyboardButton(text="Profile")],
            [KeyboardButton(text="Market")],
        ],
        resize_keyboard=True,
    )
```

**Rules:**
- Attach the reply keyboard **once** — when the user first enters the bot (on `/start`).
- Reply keyboard buttons send **plain text messages**, not callbacks. Handle them in a message handler that matches the button text.
- Reply keyboard lives **in parallel** with dialog inline keyboards. Dialogs manage their own inline buttons; the reply keyboard is a separate persistent layer.
- Keep it to 2–4 buttons max. These are the most frequent actions.

---

## 3. Navigation Model

The bot UI is a **stack of screens**. Each screen is a `Window` inside a `Dialog`. The user moves through screens by pushing onto the stack (forward), popping (back), or resetting the stack (lateral navigation).

### Navigation Modes

| Mode | When to use | Effect |
|------|-------------|--------|
| `StartMode.RESET_STACK` | Top-level navigation (Menu → Market, Menu → Profile) | Clears entire history. User starts fresh. |
| `StartMode.NORMAL` (push) | Drilling into detail (list → item detail → edit) | Preserves back-navigation. User can return. |
| `switch_to()` | Parallel views within same context (tabs, filters, modes) | Stays in same dialog. No stack change. |
| `next()` | Linear multi-step form (step 1 → step 2 → step 3) | Advances to next state in sequence. |

### Rules

- **Main menu items always reset the stack.** When the user taps "Market" from the main menu, they land in a clean Market screen, not on top of whatever they were doing before.
- **Detail views push onto the stack.** Viewing an item from a list should allow the user to go back to the list.
- **Tabs and filters use `switch_to()`.** Toggling between "Rates" and "Subscriptions" within Market doesn't change the dialog — it switches the active window.
- **Linear flows use `next()`.** Multi-step forms advance through sequential states. Never skip states.

### Back Navigation

- Every non-root screen should have a "Back" button or equivalent.
- `Back()` widget pops one window within the dialog. `Cancel()` closes the entire dialog and returns to the previous dialog on the stack.
- After completing a destructive flow (e.g., publishing an offer), navigate to a result screen or back to the list — never leave the user in the form they just submitted.

### The Main Menu

The main menu dialog has `launch_mode=LaunchMode.ROOT` — it's always at the bottom of the stack. Its click handler dispatches by item ID:

```python
match item_id:
    case 'market': await manager.start(Market.market, mode=StartMode.RESET_STACK)
    case 'profile': await manager.start(Profile.profile, mode=StartMode.RESET_STACK)
```

---

## 4. List & Pagination Component

Any screen that displays a collection of items uses the **paging component** — a pattern for rendering a subset of items with prev/next navigation.

### Anatomy

```
┌──────────────────────────────┐
│  Title / summary text        │
│                              │
│  ☐ Item 1                    │  ← Select widget (tappable items)
│  ☐ Item 2                    │
│  ...                         │
│  ☐ Item N                    │
│                              │
│  ◀    2/5    ▶               │  ← Pagination row
│                              │
│  ← Back                     │  ← Navigation
└──────────────────────────────┘
```

### How It Works

1. **Page state lives in `dialog_data`.** Store a pagination sub-dict with `current_page` and `total_pages`:
   ```python
   pagination = dialog_data.setdefault("my_pagination", {})
   ```

2. **The `_paginate()` helper** slices the full list:
   ```python
   def _paginate(items, page, page_size):
       total_pages = max(1, ceil(len(items) / page_size)) if items else 1
       page = max(1, min(page, total_pages))  # clamp
       start = (page - 1) * page_size
       return items[start:start + page_size], page, total_pages
   ```

3. **The getter** returns page items and pagination flags:
   ```python
   return {
       "items": page_items,
       "has_prev_page": current_page > 1,
       "has_next_page": current_page < total_pages,
       "show_pagination": total_pages > 1,
       "current_page_label": f"{current_page}/{total_pages}",
   }
   ```

4. **Prev/Next buttons** are conditionally visible via `when=`. The page counter sits between them.

5. **Click handler** updates page number, then re-renders:
   ```python
   if button.widget_id == "prev_page":
       pagination["current_page"] -= 1
   elif button.widget_id == "next_page":
       pagination["current_page"] += 1
   ```

### Empty State

When a list has zero items, show a contextual message instead of the list and pagination:
```python
# In getter:
return {
    "items": [],
    "is_empty": True,
    "empty_text": "No offers found. Try adjusting your filters.",
    "show_pagination": False,
}

# In Window:
Format("{empty_text}", when="is_empty"),
Select(..., when=lambda data, *_: not data.get("is_empty")),
```

Never show an empty list with pagination buttons. The `is_empty` flag hides both the list widget and the pagination row.

### Page Sizes

Choose page size based on item density:
- **5 items** — items with long labels or multi-line descriptions
- **9 items** — default for compact items (one line each)
- **15 items** — very short labels (currency codes, tags)

### Why Not ScrollingGroup?

aiogram-dialog has a built-in `ScrollingGroup` widget. We avoid it because:
- No control over the page counter display
- Can't customize button appearance
- Limited flexibility for conditional rendering
- Manual pagination gives full control over UX

---

## 5. Multi-Select / Toggle Component

When users need to select multiple items from a list (currencies, filters, categories), use the **toggle component** — a list of buttons with checkbox emoji that flip on/off.

### Anatomy

```
┌──────────────────────────────┐
│  Select currencies:          │
│                              │
│  ☑ USD    ☑ EUR    ☐ GBP    │  ← Group(width=3) with Select
│  ☐ JPY    ☑ CHF    ☐ AUD    │
│                              │
│  Proceed →                   │  ← when="has_selection"
│  ← Back                     │
└──────────────────────────────┘
```

### How It Works

1. **Selection state is a dict** in `dialog_data`, mapping item IDs to booleans:
   ```python
   selections = dialog_data.setdefault("currency_selections", {
       "USD": False, "EUR": False, "GBP": False,
   })
   ```

2. **The getter** builds display items with checkbox emoji:
   ```python
   display_items = [
       {"id": key, "text": f"{'☑' if selected else '☐'} {key}"}
       for key, selected in selections.items()
   ]
   ```

3. **Click handler** toggles the item and re-renders:
   ```python
   async def toggle_item(callback, widget, manager, item_id):
       selections = manager.dialog_data["currency_selections"]
       selections[item_id] = not selections[item_id]
       await manager.switch_to(CurrentState.select_currencies)
   ```

4. **Layout**: Use `Group(..., width=3)` for grid display of toggles.

### "Select All" Pattern

Add a special "All" toggle that enables/disables everything:
```python
if item_id == "all":
    enable_all = not all(selections.values())
    for key in selections:
        selections[key] = enable_all
else:
    selections[item_id] = not selections[item_id]
    # Update "all" flag
    non_all = [k for k in selections if k != "all"]
    selections["all"] = all(selections[k] for k in non_all)
```

### Minimum Selection Guard

Prevent deselecting the last item:
```python
if current and sum(1 for v in selections.values() if v) <= 1:
    await callback.answer("At least one option must be selected", show_alert=True)
    return
```

### Single Toggle (On/Off Switch)

For a single boolean option (e.g., "Post to group chats"):
```python
async def toggle_option(callback, button, manager):
    current = bool(manager.dialog_data.get("post_to_chats", False))
    manager.dialog_data["post_to_chats"] = not current
    await manager.switch_to(CurrentState.recap)
```

Display with conditional text:
```python
Button(Format("{'☑' if post_to_chats else '☐'} Post to chats"), id="toggle_post", ...)
```

---

## 6. Data Input Flows

When the bot needs to collect structured input (e.g., creating an offer, editing a profile), use a **linear multi-step flow**.

### Structure

Each step is a separate `State` in a `StatesGroup`. The user progresses sequentially:

```
CreateOffer.set_give → .set_receive → .set_ratio → .set_min → .confirm
```

### Rules

1. **Each step collects ONE piece of information.**

2. **Validate in the message handler.** When the user sends text input:
   - Parse and validate
   - If invalid: `await message.answer("Error message")` and **return** — user stays on same screen
   - If valid: store in `dialog_data`, call `await manager.next()`

3. **Delete user input messages.** After processing, call `_delete_user_message(message)` and set `manager.show_mode = ShowMode.DELETE_AND_SEND`. This replaces the raw input with a clean dialog view:
   ```python
   async def _delete_user_message(message):
       try:
           await message.delete()
       except Exception:
           return

   # In handler:
   await _delete_user_message(message)
   manager.show_mode = ShowMode.DELETE_AND_SEND
   await manager.next()
   ```

4. **Show previous input.** On each step, display what the user entered in previous steps:
   ```
   Give: USD
   Receive: EUR
   Rate: _enter below_
   ```

5. **Track step completion.** Store a dict like `dialog_data["form_steps"] = {"give": True, "receive": True}`. Use it with `when=` to conditionally show "Proceed" buttons.

6. **End with a confirmation screen.** Show a recap of all data. Two buttons: "Confirm" and "Edit".

### ShowMode: DELETE_AND_SEND vs EDIT

| Mode | When to use | Effect |
|------|-------------|--------|
| `ShowMode.DELETE_AND_SEND` | After text input from user | Deletes the current dialog message and sends a new one. Creates a clean break after user input. |
| `ShowMode.EDIT` (default) | Button clicks, navigation | Edits the existing dialog message in place. Smooth, no flicker. |

Set `show_mode` before calling `next()` or `switch_to()`:
```python
manager.show_mode = ShowMode.DELETE_AND_SEND
await manager.next()
```

### Input Widgets

- **Free text**: `MessageInput(handler, content_types=[ContentType.TEXT])`
- **Selection from list**: `Select` widget with predefined options
- **Toggle/multi-select**: See Section 4

---

## 7. Feedback & Communication

### Feedback Hierarchy

| Type | When to use | UX |
|------|-------------|-----|
| Silent `callback.answer()` | Button click acknowledged, no news | No visible feedback |
| Toast `callback.answer(text)` | Brief status update | Small popup, auto-disappears |
| Alert `callback.answer(text, show_alert=True)` | Important info user must acknowledge | Modal popup with OK |
| Inline message `message.answer(text)` | Validation error, retry prompt | New message in chat, persists |
| Screen transition | Action completed, show result | Dialog moves to new state |

### Rules

- **Every button click must call `callback.answer()`.** Telegram shows a loading spinner until you do.
- **Toasts** for minor confirmations — "Added to favorites", "Copied".
- **Alerts** for warnings — "At least one option must be selected", "Offer expired".
- **Inline messages** for validation errors — "Please enter a number", "Currency not supported". These persist so the user can read while retrying.
- **Screen transitions** for major actions — after publishing an offer, show the result screen.

### Notifications (Outside Dialog Context)

Background events (price alerts, transaction updates) send standalone messages with manually built `InlineKeyboardMarkup`. Always include a "Dismiss" button:

```python
InlineKeyboardMarkup(inline_keyboard=[
    [InlineKeyboardButton(text="View", callback_data="offer:view:42")],
    [InlineKeyboardButton(text="Dismiss", callback_data="hide_notification")],
])
```

The dismiss handler deletes the notification message:
```python
@router.callback_query(F.data == "hide_notification")
async def hide(callback: CallbackQuery):
    await callback.message.delete()
    await callback.answer()
```

### Callback Data Namespacing

All callback data strings follow the pattern `category:action:id`:

```
offer:view:42        — view offer #42
sub:edit:7           — edit subscription #7
sub:manage           — open subscription manager (no ID)
hide_notification    — dismiss notification
entry_lang:ru        — select Russian language
```

**Rules:**
- Lowercase, colon-separated
- Category groups related actions (all subscription actions start with `sub:`)
- ID is always the last segment — extract with `callback.data.split(":")[-1]`
- Actions without an ID omit the trailing colon
- Register handlers with `F.data.startswith("prefix:")` for parameterized callbacks

---

## 8. Error Handling & Edge Cases

### Stale Data

The user taps a button for an item that no longer exists (offer taken, order cancelled):
1. **Re-fetch the item** before acting on it
2. **Compare with cached version** — if changed, show a contextual message
3. **Never crash** — show a "not found" screen with a path back to the list

### Stale Buttons

After a bot restart, old inline keyboards remain in chat:
- `UnknownIntent` from aiogram-dialog — catch in middleware, redirect to main menu
- "Query is too old" from Telegram — catch `TelegramBadRequest`, show "This button has expired"

### Validation Failures

- **Stay in the current state.** Never advance the flow on invalid input.
- **Show the error inline** via `message.answer()`.
- **Be specific** — "Enter a number between 1 and 1000", not "Invalid input".

### Missing Context

If a dialog expects data in `start_data` that isn't there:
- Show a fallback screen explaining what happened
- Provide a button back to a known-good state (main menu)

### Empty States

When a list has zero items:
- Show a descriptive message ("No offers match your filters")
- Hide the list widget and pagination row via `when=` conditions
- Optionally show an action button ("Create your first offer")

---

## 9. State Management

### Two Storage Tiers

| Storage | Scope | Mutability | Use for |
|---------|-------|------------|---------|
| `dialog_data` | Current dialog session | Read/write | Pagination, form values, toggle selections, UI state |
| `start_data` | Passed when dialog opens | Read-only | Context from caller (item ID, mode flag) |

### Rules

- **Initialize early** — in the getter or `on_start`, set up defaults:
  ```python
  dialog_data.setdefault("pagination", {"current_page": 1})
  dialog_data.setdefault("form", {"give": "", "receive": []})
  ```

- **Namespace pagination** — if a dialog has multiple lists, prefix:
  ```python
  dialog_data["offers_pagination"] = {"current_page": 1}
  dialog_data["history_pagination"] = {"current_page": 1}
  ```

- **Pass minimal `start_data`** — only IDs and flags. Let the receiving dialog fetch full objects.

- **Clean up on exit** — when a flow completes, clear `dialog_data` so re-entering starts fresh.

### Re-rendering

To refresh the current screen without changing state, call:
```python
await manager.show()  # Re-renders current window with fresh getter data
```

Use this after:
- External data changes (e.g., rates refresh button)
- Toggling a filter that affects the current view
- Any action that changes what the getter returns but doesn't move to a new state

---

## 10. Architecture: Bot as Frontend

The bot is a **frontend** — it handles UX and Telegram API. Business logic lives in a **separate backend service**.

### Bot Layer (this design system)
- Dialog state machines and screen rendering
- User input validation (format checks, not business rules)
- Pagination, navigation, keyboard construction
- i18n and language preferences
- Telegram API calls

### Backend Service
- Business rule validation (can this user create an offer? is the price valid?)
- Data persistence and queries
- Cross-entity operations (create offer + notify subscribers)
- Background processing

### Communication Contract

The bot calls the backend via an HTTP client with:
- **Base URL** from config (`CORE_BACKEND_BASE_URL`)
- **Auth** via `X-Internal-Token` header
- **Idempotency** — write operations (POST/PUT/PATCH/DELETE) include `Idempotency-Key: <uuid>` header
- **Timeout** — configurable, default 10 seconds

**API structure**: RESTful under `/v1/`:
```
GET    /v1/offers?seller_id=42
POST   /v1/offers
GET    /v1/users/:id
PUT    /v1/subscriptions/:id
```

**Error envelope**:
```json
{
  "code": "offer_not_found",
  "message": "Offer with id 42 does not exist",
  "details": {}
}
```

**Bot-side error handling**:
```python
try:
    offer = await offers_client.create_offer(data)
except CoreBackendError as e:
    if e.code == "validation_error":
        await message.answer(e.message)  # Show backend error to user
        return
    raise  # Unexpected errors bubble up
```

**The boundary rule**: if you catch yourself writing `if price > max_price` in a dialog handler — that belongs in the backend.

### Typed API Clients

Each domain has a typed client wrapper over the raw HTTP client:
```python
class OffersBackendClient:
    async def create_offer(self, data: OfferCreateDTO) -> OfferApiModel: ...
    async def get_offer(self, offer_id: int) -> OfferApiModel: ...
```

These live in `app/core/backend_clients/` and are imported as singletons from `app/core/repo.py`.

---

## 11. Internationalization (i18n)

### Approach

- All user-facing strings are **constants** with a translation key.
- Translations live in a map: `{ "ru": { "key": "Перевод" }, "en": { "key": "Translation" } }`.
- The current language is injected by `LanguageMiddleware` into `middleware_data["i18n_lang"]`.
- Dialog windows use `I18NText(STRING_CONSTANT)` which auto-translates.
- Getters read `lang` from middleware data and call `translate(key, lang)`.

### Rules

- Never hardcode user-facing strings. Use a string constant.
- Language preference is per-user, stored in the database.
- The settings screen offers a language picker; changing it updates DB and re-renders.
- Format strings use positional or named arguments: `translate(GREETING, lang, username)`.

---

## 12. Subscription & Payment Flows

Subscription and payment screens follow the general patterns of this design system (linear flow, confirmation screens, feedback hierarchy) but add specific conventions for pricing display, tier comparison, downgrade guards, and async payment states.

### Screen Map

A full subscription flow consists of up to 7 screens:

```
tier-select → tier-actions → plan-timespans → [downgrade-confirm] → payment-method → [usdt-wait]
                   ↓
             tier-features → feature-detail
```

### 1. Tier Selection Screen

Displays available subscription tiers as a selectable list. The **current tier is visually marked** with a leading indicator (e.g., `👉`) — not just highlighted but explicitly labeled so the user always knows their starting point.

```
Your subscription

< 👉 Base — free forever >
< Dealer — marketplace access >
< Guru — full access >

[ 🎁 Try Guru free for 7 days ]   ← conditional: demo available

+++

[ ← Back ]
```

**Rules:**
- Show all tiers, not just upgrades. Downgrade is allowed but guarded (see §12.3).
- Demo/trial button is **on the tier screen**, not inside the tier. It's a top-level entry point, not a plan option.
- Demo button is **conditional** (`when="demo_available"`) — shown only if the user hasn't used it and is eligible.
- The current tier indicator comes from the getter, not hardcoded.

### 2. Tier Actions Menu

After selecting a tier, show a compact menu of what the user can do with that tier. This is an **intermediate hub screen** — it doesn't collect input, just routes.

```
< Tier: {tier_name} >

< Currently active / Your current plan >

+++

[ ✨ Features ]
[ 🧾 Plans & Pricing ]
[ 🕒 Pending payment ]   ← conditional: pending payment exists

[ ← Back ]
```

**Rules:**
- "Pending payment" button is **conditional** (`when="has_pending_payment"`). It routes back to the async wait screen for incomplete transactions.
- If the selected tier is the base/free tier, skip the plans hub — go directly to plan selection or show only a "forever / free" confirmation.

### 3. Plan Duration Selection

Lists available plan durations (1 month / 3 months / 1 year) with prices. Each item is a button showing both duration and price in a single label.

```
< {tier_name} — choose a plan >

< 1 Month — $9 >
< 3 Months — $24 >
< 1 Year — $84 >

+++

[ ← Back ]
```

**Rules:**
- Format prices as `${amount}` — no cents if a whole number.
- Prices come from the getter — never hardcoded in the window. Backend may have admin-set overrides.
- Before advancing to payment, compare the selected tier rank with the current tier rank. If lower → trigger downgrade confirmation (§12.3).
- Free plans (price = 0) skip payment method selection and activate directly with a toast/alert.

### 4. Downgrade Confirmation Guard

When the user selects a **lower tier than their current one**, stop the flow and show a warning screen before proceeding.

```
⚠️ Downgrade confirmation

< You are switching from {current_tier} to {target_tier}. >
< You will lose access to: >
< • {lost_feature_1} >
< • {lost_feature_2} >

+++

[ ✅ Continue with downgrade ]
[ ↩️ Keep current tier ]
```

**Rules:**
- Show the **specific features that will be lost** — not a generic warning. The user needs to make an informed decision.
- "Keep current tier" returns to the plan screen **without triggering any state change**.
- "Continue" proceeds to payment method selection.
- Never skip this screen when downgrading, even if the price difference seems obvious.

### 5. Payment Method Selection

Shows available payment methods for the selected tier + plan. Methods are **conditionally shown** based on config flags.

```
< {tier_name} — {plan_duration} >
< Total: ${price_usd} >

+++

[ ⭐ Pay with Telegram Stars ({stars_count} ⭐) ]   ← conditional: stars_enabled
[ 💲 Pay with USDT ]

[ ← Back ]
```

**Rules:**
- Stars price is shown in the button label, derived from the USD price at a fixed conversion rate.
- Stars button is hidden (`when="stars_enabled"`) when Stars payments are disabled in config.
- If there's an existing pending USDT payment, show a "🕒 Pending payment" button instead of (or alongside) the USDT button — letting the user resume or see the existing transaction.
- Telegram Stars payment is synchronous — invoice is sent immediately, result comes back via `pre_checkout_query` + `successful_payment` handlers.
- USDT payment is asynchronous — advances to the wait screen (§12.6).

### 6. Async Payment Wait Screen (USDT)

For payment methods that require external confirmation (crypto, bank transfer), show a **dedicated waiting screen** with a manual "Check" button.

```
< Payment created >

< Send exactly {amount} USDT to: >
< {wallet_address} >

< Status: {status} >

+++

[ ✅ Check payment status ]
[ ✖ Cancel payment ]

[ ← Back ]
```

**Rules:**
- **Never auto-poll.** Checking payment status is user-initiated via the "Check" button. Avoid background polling that re-renders unexpectedly.
- After tapping "Check":
  - If confirmed: show success alert (`show_alert=True`) with activation end date, then navigate to tier-select screen.
  - If failed/expired: show failure alert, clear the pending record, return to payment method screen.
  - If still pending: show toast with current status — user stays on the wait screen.
- "Cancel payment" clears the pending record and returns to payment method.
- The wallet address and amount are **read-only** — no user input on this screen.

### 7. Successful Activation Feedback

After any successful activation (Stars, USDT confirmed, free plan, demo):

1. Show a **modal alert** (not a toast): `callback.answer("🎉 Active until: 15 Mar 2027", show_alert=True)`
2. Navigate back to the **tier selection screen** — let the user see their new status with the `👉` indicator updated.

**Rules:**
- Use `show_alert=True` for activation — this is a major action, not a minor confirmation.
- Format the end date as human-readable (`15 Mar 2027`). Use `∞` for unlimited/forever plans.
- Never leave the user on the payment screen after success.

### 8. Feature Browser

Accessible from the Tier Actions hub. A scrollable list of features included in the selected tier, each tappable for detail.

```
< {tier_name} features >

< ✨ Feature One >
< 📊 Feature Two >
< 🔒 Feature Three >
< ... >

[ paging.md ]

+++

[ ← Back ]
```

Feature detail screen:

```
< {feature_title} >

< {feature_description} >

< [image or media preview] >

+++

[ ← Back ]
```

**Rules:**
- Feature list is **informational**, not selectable for action — tap opens detail only.
- Detail screen may include a media URL (image, GIF). Render as a photo message if present.
- Features are defined in the tier catalog — never hardcoded in the dialog.

### State Diagram

```
tier-select
  ↓ select tier
tier-actions
  ├─[Features]→ tier-features → feature-detail
  └─[Plans]→ plan-timespans
               ↓ select plan
             [downgrade?] → downgrade-confirm → [cancel: back] / [confirm: ↓]
               ↓
             payment-method
               ├─[Stars]→ invoice sent → successful_payment handler → alert + tier-select
               └─[USDT]→ usdt-wait
                           ├─[Check: pending]→ toast, stay
                           ├─[Check: confirmed]→ alert + tier-select
                           ├─[Check: failed]→ alert + payment-method
                           └─[Cancel]→ payment-method
```

---

## 13. Screen Composition Checklist

When building a new screen, verify:

- [ ] **Wireframe**: `.aiodesign/windows/<name>.md` exists and matches implementation
- [ ] **References**: Code has `# UX:` comment, wireframe has `## References` section
- [ ] **Text**: Title/description using `I18NText` or `Format`
- [ ] **Primary action**: What can the user do? (Select, input text, confirm)
- [ ] **Navigation**: Back / Cancel / explicit "Go to X"
- [ ] **Conditions**: Which elements are conditional? `when=` with getter flags
- [ ] **Pagination**: If showing a list — add paging component with empty state
- [ ] **Multi-select**: If selecting multiple — use toggle component with min-selection guard
- [ ] **Error states**: What if data is missing? Item deleted? Show fallback screen.
- [ ] **Feedback**: Every callback answered. Major actions show confirmation screen.
- [ ] **Message cleanup**: Text input → delete message, set `ShowMode.DELETE_AND_SEND`
- [ ] **State**: What in `dialog_data`? What from `start_data`? Namespaced?
- [ ] **Callback data**: Namespaced with `category:action:id` pattern
- [ ] **i18n**: All strings use translation constants
