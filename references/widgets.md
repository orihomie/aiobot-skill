# aiogram-dialog Widget Reference

Quick reference for all widgets used in the UX Design System.

---

## Text Widgets

| Widget | Usage |
|--------|-------|
| `Const("text")` | Static string |
| `Format("{var}")` | Template with getter variables — `Format("{username} has {count} items")` |
| `I18NText(STRING_KEY)` | Auto-translating text using current language context |
| `Multi(Const("a"), Format("{b}"))` | Multiple text parts joined |
| `Case({True: Const("yes"), False: Const("no")}, selector="flag")` | Conditional text based on getter value |

---

## Button Widgets

### Button — Single Action
```python
Button(Const("Click me"), id="my_btn", on_click=handler)
# handler: async def handler(callback, button, manager: DialogManager)
```

### Select — List of Items as Buttons
```python
Select(
    Format("{item[label]}"),
    id="my_select",
    item_id_getter=lambda x: str(x["id"]),
    items="my_list",             # key from getter return dict
    on_click=item_selected,      # receives item_id: str
)
```

### Radio — Single Selection
```python
Radio(
    Format("● {item[0]}"),   # selected state
    Format("○ {item[0]}"),   # unselected state
    id="my_radio",
    item_id_getter=operator.itemgetter(1),
    items="options",
)
# Read: manager.find("my_radio").get_checked()
```

### Checkbox — Toggle
```python
Checkbox(Const("☑ Active"), Const("☐ Active"), id="is_active")
# Read: manager.find("is_active").is_checked()
```

---

## Navigation Widgets

```python
Back(Const("← Back"))       # pop one window (go back)
Cancel(Const("✕ Cancel"))   # close dialog, return to previous dialog
Start(Const("Open Market"), id="go", state=Market.market)  # start new dialog
```

---

## Input Widgets

### TextInput — Free Text
```python
from aiogram_dialog.widgets.input import TextInput

TextInput(
    id="nickname_input",
    on_success=nickname_entered,   # async def handler(message, widget, manager, value: str)
)
```

### MessageInput — Any Message Type
```python
from aiogram_dialog.widgets.input import MessageInput
from aiogram.types import ContentType

MessageInput(handler, content_types=[ContentType.TEXT])
MessageInput(photo_handler, content_types=[ContentType.PHOTO])
```

---

## Layout Widgets

### Column — Vertical Stack
```python
Column(Button(...), Button(...), Button(...))
# Each button on its own row
```

### Row — Horizontal Line
```python
Row(Button(...), Button(...))
# All buttons in one row
```

### Group — Grid
```python
Group(Button(...), Button(...), Button(...), width=2)
# Arranges in 2 columns
```

---

## Standalone Keyboards (Outside Dialogs)

Notifications, deep-link handlers, and other non-dialog contexts need manually built keyboards. Use `InlineKeyboardBuilder` instead of constructing `InlineKeyboardMarkup` by hand:

```python
from aiogram.utils.keyboard import InlineKeyboardBuilder

def build_notification_keyboard(offer_id: int) -> InlineKeyboardMarkup:
    builder = InlineKeyboardBuilder()
    builder.button(text="View", callback_data=f"offer:view:{offer_id}")
    builder.button(text="Dismiss", callback_data="hide_notification")
    builder.adjust(1)  # 1 button per row
    return builder.as_markup()
```

`adjust(N)` distributes buttons into rows of N. Multiple calls create variable-width rows:
```python
builder.adjust(3, 2)  # first row: 3 buttons, second row: 2 buttons
```

Use `InlineKeyboardBuilder` for:
- Notification messages (sent outside dialog context)
- Deep-link welcome screens before dialog starts
- One-shot callback handlers (confirm/cancel prompts)

Inside aiogram-dialog windows, always use dialog widgets (`Button`, `Select`, `Group`) instead.

---

## Conditional Rendering: `when`

Any widget accepts `when=`:

```python
Button(Const("Delete"), id="delete", when="can_delete")
# Renders only when getter returns {"can_delete": True}

# Or with a callable:
Button(..., when=lambda data, widget, manager: data.get("role") == "admin")
```

This is how the paging component hides prev/next buttons when not needed:
```python
Button(Const("◀"), id="prev", when="has_prev_page")
Button(Const("▶"), id="next", when="has_next_page")
```

---

## Pagination Row (Reusable Pattern)

```python
Group(
    Button(Const("◀"), id="prev_page", on_click=page_clicked, when="has_prev_page"),
    Button(Format("{current_page_label}"), id="current_page", on_click=page_clicked, when="show_pagination"),
    Button(Const("▶"), id="next_page", on_click=page_clicked, when="has_next_page"),
    width=3,
    when="show_pagination",
)
```

The getter must return:
```python
{
    "has_prev_page": current_page > 1,
    "has_next_page": current_page < total_pages,
    "show_pagination": total_pages > 1,
    "current_page_label": f"{current_page}/{total_pages}",
}
```
