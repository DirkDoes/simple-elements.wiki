# Simple Elements

Install directly from GitHub:

```sh
npm install github:DirkDoes/simple-elements
```

Then import `simple-elements` and its precompiled `simple-elements/styles.css`, and use the elements in ordinary HTML. The CSS is built with Tailwind, but consuming applications need no Tailwind configuration. Set `data-theme="light"` or `data-theme="dark"` on `<html>`.

Flat is the default visual theme. Use `data-se-theme="clean"` for Clean, or follow the theme guide for a Clean-only stylesheet and user preferences.

Studio and Edge are optional visual themes, each with light and dark modes. Import only the optional theme stylesheets your app uses; see the guide below for single-theme and all-four setups.

v0.16.0 adds code and value comparisons, optional diff-value actions, and patch highlighting in the existing code components. See [Diff](diff), [Diff value](diff-value), and the [Diffs pattern](diffs). Existing component markup remains valid.

v0.16.1 lets trailing navigation controls open menus and popovers without tab-row scrollbars. Split-button menus close on outside click or Escape. See [Navigation tabs](nav-tabs) and [Split button](split-button).

v0.16.2 adds completion suggestions to text fields and editors. See [Complex input](complex-input) for keyboard controls, filtered examples, and asynchronous loading.

v0.16.3 restores completion menus when an initialized input or editor is moved in the DOM. The [Complex input](complex-input) API is unchanged.

## Theming

- [Visual themes, color modes, and brand colors](theme)

Icon inputs accept Lucide names, asset URLs, or a shared light/dark foreground configuration with color-preservation flags. See [Icons](icon) for HTML, JavaScript, and option-array examples; [Layout brand](layout-brand) uses the same icon object for full and compact artwork.

Upgrading from v0.14.6? Read the [v0.15.0 migration guide](migration-0.15.0) for renamed attributes and the new child regions.

## Foundations

- [Icon](icon)
- [Text](text)
- [Theme switch](theme-switch)
- [Title](title)
- [Card](card)
- [Project card](project-card)
- [Workspace card](workspace-card)
- [Folder card](folder-card)
- [Code](code)
- [Diff](diff)
- [Diff value](diff-value)
- [Blockquote](blockquote)
- [Markdown](markdown)

## Forms

- [Input](input)
- [Checkbox](checkbox)
- [Radio](radio)
- [Range](range)
- [Segmented control](segmented-control)
- [Select](select)
- [Phone input](phone-input)
- [File upload](file-upload)
- [Code editor](code-editor)
- [WYSIWYG](wysiwyg)
- [Color picker](color-picker)
- [Date picker](date-picker)
- [Date and time picker](datetime-picker)
- [Time picker](time-picker)

## Actions and feedback

- [Spinner](spinner)
- [Progress ring](progress-ring)

- [Button](button)
- [Split button](split-button)
- [File card](file-card)
- [Tooltip](tooltip)
- [Menu](menu)
- [Popover](popover)
- [Profile](profile)
- [Modal](modal)
- [Drawer](drawer)
- [Toast](toast)
- [Chat message](chat-message)
- [Chat context](chat-context)
- [Thought train](thought-train)
- [Badge](badge)
- [Empty state](empty-state)
- [Empty illustration](empty-illustration)

## Navigation

- [Pagination](pagination)

- [Sidebar](sidebar)
- [Sidebar toggle](sidebar-toggle)
- [Layout brand](layout-brand)
- [Sidebar chapter](sidebar-chapter)
- [Sidebar button](sidebar-button)
- [Sidebar group](sidebar-group)
- [Top bar](topbar)

## Patterns

- [Complex input and completions](complex-input)
- [Page layout](page-layout)
- [Workspaces](workspaces)
- [Chats](chats)
- [File system](file-system)
- [Forms](forms)
- [Diff designs](diffs)

## Data display

- [Collection](collection)
- [Collapsible](collapsible)
- [List header](list-header)
- [List row](list-row)
- [Tree item](tree-item)

Browse the page-like component sections in [`examples/index.html`](https://dirkdoes.github.io/simple-elements/examples/).

The showcase’s **Patterns → Icon gallery** lists the 147 default icon names with tooltips and click-to-copy. The [icon guide](icon#default-and-full-lucide-sets) explains optional full-pack loading and individual registration. [Profiles](profile) support circular image avatars as well as initials.

- [Breadcrumbs](breadcrumbs)
- [Navigation tabs](nav-tabs)
- [Multi-scope navigation pattern](multi-scope-navigation)

- [Comment](comment)
- [Reactions](reactions)
- [Comments pattern](comments)
