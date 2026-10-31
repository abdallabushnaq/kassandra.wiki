# Help System Design

## Purpose and scope

The help system provides contextual, task-oriented guidance inside the page or
dialog where it is needed. It is composed of reviewed Markdown resources,
locally captured screenshots, and a view-owned drawer. The resources are
packaged with the application; the component is not a general-purpose viewer
for user-provided Markdown.

The implementation is split across the following pieces:

| Component | Responsibility |
|---|---|
| A Vaadin view or dialog | Owns its `HelpDrawer`, chooses the matching help resource, and places the toggle in its header. |
| `HelpDrawer` | Presents a non-modal, right-side drawer with an accessible toggle and lazy first-open loading. |
| `HelpMarkdown` | Loads and validates classpath Markdown, expands shared chapters, and hands content to Vaadin Markdown. |
| `help-markdown.ts` | Switches theme-specific images and renders Mermaid blocks as themed SVG. |
| `help.css` | Styles the drawer and Markdown content using Lumo theme variables. |
| `GenerateScreenshotsIT` | Builds the browser fixture and captures the application screenshots used by help and other documentation. |

```mermaid
flowchart LR
    accTitle: Help system components
    accDescr: A view owns a help drawer. The drawer loads Markdown and shared chapters; the Markdown component resolves screenshots and renders Mermaid diagrams.
    V["View or dialog"] -->|owns| D["HelpDrawer"]
    D -->|opens and loads| M["HelpMarkdown"]
    M -->|loads| R["Bundled help Markdown"]
    M -->|expands| S["Shared chapters"]
    M -->|renders| I["Theme-specific screenshots"]
    M -->|renders locally| G["Mermaid SVG"]
```

The diagram shows the runtime relationships. Shared chapters are expanded into
the owning help page before rendering; screenshots and diagrams are rendered
inside that page.

## Runtime flow

Each view or dialog creates a drawer using a page-specific title and a resource
such as `help/product-list.md`. It adds the button returned by
`createToggleButton` to the view's Help header slot and attaches the drawer to
the view. Dialogs similarly attach their drawer to the dialog and close help
when the owning dialog closes. This ownership means navigation or closing the
owner also removes the help UI.

The drawer is a modeless Vaadin `Dialog` styled as a full-height panel on the
right. The underlying page remains interactive. The drawer is closed initially
and loads its Markdown on first opening only. Its button exposes an accessible
label, `aria-controls`, and synchronized `aria-expanded` state; the drawer also
supports Escape and a dedicated close button. Resource loading failures are
reported to the user rather than displaying an empty help page.

`HelpMarkdown` accepts only validated resource paths under `help/` and reads
UTF-8 classpath resources. It expands shared chapter directives, including
administrator-only variants based on the current user's role. Pages can opt
into collapsible level-two chapters, with expand-all and collapse-all controls.
Vaadin's native Markdown renderer handles ordinary Markdown. Mermaid code
fences are detected by the frontend component and rendered by the locally
bundled Mermaid package; other code fences remain code.

## Light and dark themes

Help follows the application's active Vaadin/Lumo theme rather than imposing a
separate theme:

* Drawer surfaces, text, borders, and other component styling use Lumo CSS
  custom properties, so the drawer follows the active palette.
* Screenshots are captured separately for light and dark mode. Their assets are
  stored under
  `src/main/resources/META-INF/resources/ui/images/help/light/` and
  `.../help/dark/`, with page-class and optional variant subdirectories.
* A help page refers to the light asset path, for example
  `images/help/light/ProductListView/product-global-filter.png`. The frontend
  observes the `theme` attribute on the document and rewrites matching help
  image paths to the active theme's directory. It does this when the help
  component connects and whenever the document theme changes.
* Mermaid source is retained separately from its rendered SVG. On a theme
  change, diagrams are rendered again with Mermaid's `default` or `dark` theme.
  Rendering is serialized because Mermaid configuration is global, and
  disconnected or outdated asynchronous renders are discarded.

As a result, a theme change while a help drawer is open updates both its
screenshots and diagrams without requiring navigation or a reload. Screenshot
pairs are not CSS-filtered versions of one image: the test captures the actual
application controls in each theme.

## Screenshot generation

`GenerateScreenshotsIT` is the browser-driven source for help screenshots. It
is an integration UI test, not a fast unit test: it runs the application with
Selenium and a Keycloak test container, restores or generates a deterministic
showcase fixture, and navigates through the relevant views and dialogs.

The capture sequence is:

```mermaid
flowchart TD
    accTitle: Help screenshot capture sequence
    accDescr: GenerateScreenshotsIT prepares a fixture, captures the browser in both themes, and writes help assets into the application resources for Markdown to use.
    A["Prepare deterministic screenshot fixture"] --> B["Capture application in light theme"]
    B --> C["Capture application in dark theme"]
    C --> D["Visit views and dialogs; capture help controls"]
    D --> E["Write themed PNG assets to application resources"]
    E --> F["Reference image paths from help Markdown"]
```

`takeScreenshots` prepares the fixture, records the browser session, and calls
the capture routines for both `ETheme.light` and `ETheme.dark`. It then logs in
as a regular user and captures responsive help layouts as well. The
page-specific methods select controls by their stable DOM IDs and capture
headers, filters, tables, dialogs, and other relevant UI elements. They also
open each page's help button and capture the resulting help page where
applicable.

The test uses `SeleniumHandler` helpers to prepare the page and write the
assets. Individual control images are viewport crops; elements must be visible
to capture. If a deliberately oversized panel cannot fit, the visible-panel
helper captures its top-left visible portion. The capture code scrolls elements
into view and handles clipping before taking a crop. It temporarily suppresses
the browser caret so a focused text field does not cause noisy image changes.
The output path is derived from the active document theme, view class, DOM ID,
and optional variant. Typical assets are written to:

```text
src/main/resources/META-INF/resources/ui/images/help/
  light/<ViewClass>/<dom-id>.png
  dark/<ViewClass>/<dom-id>.png
```

The same flow can create named variants, such as a `narrow` viewport capture.
Help screenshot comparisons use the configured channel tolerance and optional
force-refresh setting; the test also exports a discrepancy report to
`target/screenshot-discrepancies.csv`. The test's fixture and comparison
mechanisms make generated documentation assets reviewable rather than
silently replacing every baseline for minor rendering noise.

## Maintaining help content

Keep user-facing content task-oriented and use screenshots to identify controls,
not as a replacement for explaining the task. Reuse shared chapters for
consistent guidance, and use Mermaid for relationships or flows that are easier
to understand visually. Every Mermaid diagram needs an accessible title,
description, and equivalent prose explanation.

When a UI control changes, update the relevant help Markdown and regenerate its
light and dark screenshots with `GenerateScreenshotsIT`. Review both theme
assets and any responsive variants alongside the Markdown changes. For
page-specific authoring, image conventions, and the detailed review checklist,
see [UI help-page design and standards](../help-page-standards.md).
