# Multi-Select

Grid of toggleable items with checkbox emoji. Referenced as `[ multi-select.md ]` in window wireframes.

state:some_selected
  [ ☑ {item} ]  [ ☐ {item} ]  [ ☑ {item} ]
  [ ☐ {item} ]  [ ☑ {item} ]  [ ☐ {item} ]
  [ Select All ]

state:all_selected
  [ ☑ {item} ]  [ ☑ {item} ]  [ ☑ {item} ]
  [ ☑ {item} ]  [ ☑ {item} ]  [ ☑ {item} ]
  [ Deselect All ]

state:min_reached
  Attempting to deselect shows alert: "At least one option must be selected"
