# 1. Premise:

The premise of this extension, is to add a great extent of customizability
to how tabs, and tab groups are managed, and to tie the bookmarks into the same system,
along with adding some functionality, such as unloading tabs from memory.

To facilitate that, all tab and tab group management will fall in under
a common system, primarily centered around cascading tags and "forms",
which could be called modes of display for objects.

# 2. Basic objects:

## 2.1. Tab:

A tab represents a "reference" to an object, such as a webpage,
a tab group, a bookmark, or a script to run on click.

Different types of tabs are represented by different subtypes of objects,
which are classified by user-immutable tags.

## 2.2. Group:

A group represents an ordered group of tabs and/or other groups, and
might include a controller, purpose of which will be outlined in a further section.


## 2.3. Panel:

A panel is a GUI object, with an associated group.
The only way it differs from groups is that it's displayed as a panel,
instead of as a group inside a panel/other group.

# 3. Forms:

Forms are, basically, GUI definitions for tabs with associated tagsets,
for example, an ordinary tab might modify no sets, while a compacted tab
might set a "unload instead of closing when closed" tag.

There exist two basic form types: Group forms, and tabs forms, although
both specialize further using tags. E.g. ButtonForm might only apply
to tabs tagged as `"tab-type": "button"`, whereas for website tabs,
the user is capable of freely switching between `HorizontalTab`, `Icon`,
and whatever custom forms can be applied to it.

Form creation is done via a basic GUI editor, where the user can add
captions, icons, buttons, number, text or dropdown input fields arranged
on a 16px grid, with optional "expand horizontally/vertically".
Built-in components are provided for displaying things such as tab title,
icon, preview.

As forms can be resizeable, it is possible to specify alternative layouts
for specific sizes.

## 3.1. Prepackaged tab forms:

Those include both basic necessary forms, and various useful/example ones.

 * `Button` - used for buttons of all kinds
 * `HorizontalTab` - used for "normal" tabs
 * `VerticalTab` - used for vertical tabs, e.g. default workspace(top-level group) tabs
 * `Icon` - used for minified tabs
 * `Preview` - contains preview of a website
 * `Search` - contains a search box, modifies contents of the group it's in as user types
 * `TODO` - contains a three-state(todo/wip/done) checkbox, cannot be closed until marked complete

## 3.2. Built-in group forms:

 * `VerticalPanel` - Vertical panel, e.g. workspace/page tabs on the left side
 * `HorizontalPanel` - Horizontal panel, e.g. top/bottom tabs, a toolbar
 * `MinimizableGroup` - Form minimizable to showing just one tab. Default group form
 * `ResizeableGroup` - Resizeable, scrollable group

# 4. Events:

Event handlers can be defined for tab and group forms, individual widgets, etc.

## 4.1. Tab events:

 * open - when the tab is opened
 * loaded - when the tab is loaded
 * unload - before the tab is unloaded from memory

## 4.2. Group events:

 * objMovedIn - when a group or tab is moved inside this group
 * objMovedOut - when a group or tab is moved outside this group
 * objOpened - when a group or tab is opened inside this group
 * objClosed - when a group or tab is closed
 * disband - before this group is disbanded and its contents put inside parent group

## 4.3. Group/tab events:

 * close - before this tab/group is closed
 * tagChanged - when a tag changes

## 4.4. GUI element events:

Often specific to various GUI elements, those are handled first by the
innermost element, then the tab/group they're contained in, and work up
all the way to the panel.

## 4.5. Special events:

Those events are handled in a special way

 * buildContextmenu - each element under cursor gets a say in what to add
   to the context menu.

# 5. Tags:

Aside from user defined tags existing for purposes of classification
and dispatching behavior based upon them, there exists an array of built-in tags.

Tags are getter/setter based, and changing them controls their behavior.

 * bookmarked: String - presence of this tag indicates being bookmarked, string is path
 * persistent: Bool - if true, the tab will be unloaded on close instead of closed
 * loaded: Bool - whether this tab is loaded into memory right now, or not
 * open: Bool - whether this tab is open right now. If set to false, it's moved to history
 * active: Bool - whether this tab is active right now
 * selected: Bool - whether this tab is selected right now. Used for multiple selection when moving.
 * group: Bool - group this tab/group is contained in
 * important: Bool - actions closing important tabs will prompt before they do. All user-opened/used tabs are important. Important for search stuff.

Additionally, the core itself indexes all elements by tag, for purpose of
dispatching events, searching, etc.

# 6. Widgets:

Widgets are all kinds of GUI elements that can be put on tab or group forms,
and include both basic widgets, and "convenience" ones with built-in functionality.

New widgets can be created, including being automatically assigned as "extra widgets"
based on tags.

Extra widgets are put into special "extra widget area" widgets, falling back
to the next widget if space limit is reached.

## 6.1. Built-in widgets:

 * PageTitle - a panel showing page's title
 * PageIcon - an image showing page's icon
 * CloseButton - a button for closing a webpage
 * ExtraWidgetButtons - an area into which "extra widgets" are put as buttons
 * ExtraWidgetDropdown - an area into which "extra widgets" are put as dropdown menu entries

## 6.2. Generic widgets:

 * Button
 * TextInput
 * Checkbox
 * ...

## 6.3. Extra widgetable widgets:

 * Button - displayed as menu entry in dropdown widget
 * Checkbox
 * DropdownMenu - displayed as submenu in dropdown widget
 * ...
