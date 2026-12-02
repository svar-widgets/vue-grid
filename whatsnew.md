## 2.7.8

### Fixes

- Double click in an open inline editor jumps to the first editable column
- Error when an inline editor is saved after it has been closed
- Error in the header or footer when a column is removed
- Focus leaves the dragged row after a drop
- Collapsed columns have wrong height in headers with rowspan
- Header cells of the right split disappear when header spans are scrolled out of view
- A collapsed column overflows the last row when the grid has no footer
- A collapsed column in the right split isn't styled as fixed

## 2.7.7

### Fixes

- Sort placeholder is rendered for columns that are neither sortable nor sorted
- Row selecting after resize
- Error in Toolbar when the "paste-row" button is checked before the api is ready
- The store uses its own copy of lib-dom, so its hotkeys are not shared with other SVAR widgets

## 2.7.6

### Fixes

- Cells with object values render as "[object Object]" instead of blank
- Prohibited `aria-label` on the column resize grip

## 2.7.5

### Fixes

- Header menu keeps showing the columns of the first grid when its `api` changes
- Use latest lib-vue, lib-state and lib-data-provider

## 2.7.4

### Fixes

- Cell focus not restored after closing a popup editor 

## 2.7.3

### Updates

- Ability to use native HTML5 drag-n-drop with grid rows

### Fixes

- Inconsistent focus behavior and redundant "update-cell" event on inline editors
- Incorrect grid height on the first render when `autoRowHeight` is enabled

## 2.7.2

### Fixes

- Incorrect dependencies

## 2.7.1

### Fixes

- Header colspans are clipped when start column is hidden
- Grid cell focus is lost during key navigation
- Resize marker goes above the fixed column
- Horizontal scroll is corrupt if at least one column is flexible
- Vertical header cell is missing when collapsing a pinned column

## 2.7.0

### New features

- Multi-select filter for Grid columns
- Scroll-to action to force and listen to scroll movements

### Updates

- Extra Tooltip settings: arrow, delay, at, overlow, etc
- Ability to set input type for "text" editor

### Fixes

- Closing an inline editor by clicking on another cell doesn't focus the cell clicked
- Incorrect type for header cells
- Columns flicker when a new row is added in a Grid with flexgrow
- Incorrect type for `filterValues`
- Multiselect editor value is not applied

### Breaking changes

- Parameters of Tooltip content component changed from `{ row, column }` to `{ data: row, column } `

## 2.6.0

### Initial features

Provides all the same functionality as Svelte Grid 2.6.0
