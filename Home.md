# Simple Elements

Version 0.18.0 adds avatars and media components and contains breaking navigation and theme changes. Read the [v0.18.0 migration guide](migration-0.18.0.

Install directly from GitHub:

```sh
npm install github:DirkDoes/simple-elements
```

Then import `simple-elements` and its precompiled `simple-elements/styles.css`, and use the elements in ordinary HTML. The CSS is built with Tailwind, but consuming applications need no Tailwind configuration. Set `data-theme="light"` or `data-theme="dark"` on `<html>`.

Flat is the default visual theme. Use `data-se-theme="clean"` for Clean, or follow the theme guide for a Clean-only stylesheet and user preferences.

Edge is an optional visual theme with light and dark modes. Import its stylesheet if your app uses it; see the guide below for single-theme and all-three setups.

v0.17.0 moves application layout into native HTML and CSS, with reusable navigation, panel toggles, and resize handles. This is a breaking change: read the [v0.17.0 migration guide](layout-migration) and the seven [Page Layout examples](page-layout) before upgrading.

## Theming

- [Visual themes, color modes, and brand colors](theme)

Icon inputs accept Lucide names, asset URLs, or a shared light/dark foreground configuration with color-preservation flags. See [Icons](icon) for HTML, JavaScript, and option-array examples; [Brand](brand) uses the same icon object for full and compact artwork.

Upgrading from v0.14.6? Read the [v0.15.0 migration guide](migration-0.15.0 for renamed attributes and the new child regions.

## Actions & controls

- [Button](button)
- [Split Button](split-button)
- [Segmented Control](segmented-control)
- [Theme Switch](theme-switch)

## Navigation

- [Breadcrumbs](breadcrumbs)
- [Nav Item](nav-item)
- [Nav Tab](nav-tab)
- [Nav Section](nav-section)
- [Nav Group](nav-group)
- [Pagination](pagination)

## Identity

- [Avatar](avatar)
- [Profile](profile)
- [Brand](brand)

## Inputs & editors

- [Input](input)
- [Checkbox](checkbox)
- [Radio](radio)
- [Select](select)
- [Range](range)
- [Phone Input](phone-input)
- [Color Picker](color-picker)
- [Date Picker](date-picker)
- [Time Picker](time-picker)
- [Datetime Picker](datetime-picker)
- [File Upload](file-upload)
- [Code Editor](code-editor)
- [WYSIWYG](wysiwyg)

## Content & typography

- [Title](title)
- [Text](text)
- [Icon](icon)
- [Markdown](markdown)
- [Blockquote](blockquote)
- [Code](code)
- [Diff](diff)
- [Diff Value](diff-value)

## Containers & collections

- [Card](card)
- [Collapsible](collapsible)
- [Collection](collection)
- [List Header](list-header)
- [List Row](list-row)
- [Tree Item](tree-item)
- [File Card](file-card)
- [Folder Card](folder-card)
- [Project Card](project-card)
- [Workspace Card](workspace-card)

## Panels & overlays

- [Panel Toggle](panel-toggle)
- [Resize Handle](resize-handle)
- [Drawer](drawer)
- [Modal](modal)
- [Popover](popover)
- [Menu](menu)
- [Tooltip](tooltip)

## Status & feedback

- [Badge](badge)
- [Spinner](spinner)
- [Progress Ring](progress-ring)
- [Toast](toast)
- [Empty State](empty-state)
- [Empty Illustration](empty-illustration)

## Conversation

- [Comment](comment)
- [Reactions](reactions)
- [Chat Message](chat-message)
- [Chat Context](chat-context)
- [Thought Train](thought-train)

## Patterns

- [Complex input and completions](complex-input)
- [Page layout](page-layout)
- [v0.17.0 layout migration](layout-migration)
- [Comments](comments)
- [Chats](chats)
- [File system](file-system)
- [Forms](forms)
- [Diff designs](diffs)

Browse the page-like component sections in [`examples/index.html`](https://dirkdoes.github.io/simple-elements/examples/).

The showcase’s **Patterns → Icon gallery** lists the 147 default icon names with tooltips and click-to-copy. The [icon guide](icon#default-and-full-lucide-sets) explains optional full-pack loading and individual registration. [Avatars](avatar) provide shared identity pictures for profiles, comments, and messages.

## Media

- [Media Player](media-player)

- [Playing Card](playing-card)

- [Timeline](timeline)
- [Timeline Range](timeline-range)
- [Timeline Marker](timeline-marker)
- [Timeline examples](timelines)
