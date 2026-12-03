# Changelog

## 1.0.1 (December 2026)

**Fixed: share links could overwrite your saved work** (reported in issue #1, thank you).

- Opening a share link (`#c=…`) no longer replaces your autosaved circuit without asking. If you already have different work saved in the browser, the app now asks whether to open the shared circuit or keep your own work.
- If you open the shared circuit, your previous work is kept as a backup. Bring it back any time with **Open → Restore my previous work**, or with Undo (Ctrl+Z).
- The `#c=…` part is removed from the address bar as soon as the shared circuit is read, so refreshing the page or reopening the tab keeps your edits instead of reloading the original shared circuit.
- Pasting a share link into a tab that is already open now works too.
- A damaged or incomplete share link shows a message and leaves your work untouched.

## 1.0.0 (November 2026)

First public release.
