# Plan: Rules File, Release and Homebrew — 2026-12-31

Goal: set up BrowserHop on a new Mac from a dotfiles repo, with no manual steps except choosing it as the default browser.

Nothing here is implemented yet. Each step is a separate commit or PR, in this order.

---

## 1. Rules file

Rules live in SwiftData and browser order lives in UserDefaults, so neither can be tracked in dotfiles. Move both to one JSON file:

`~/.config/browserhop/config.json`

```json
{
  "version": 1,
  "browsers": {
    "order": ["com.brave.Browser", "com.microsoft.edgemac"],
    "hidden": ["ZhuzhaTech.BrowserHop"]
  },
  "rules": [
    {
      "name": "Work apps",
      "enabled": true,
      "match": "any",
      "conditions": [
        { "field": "sourceApp", "op": "equals", "value": "com.tinyspeck.slackmacgap" },
        { "field": "sourceApp", "op": "equals", "value": "com.microsoft.Outlook" }
      ],
      "action": { "open": "com.microsoft.edgemac" }
    }
  ]
}
```

- The other actions are `"picker"` and `"primary"`.
- Rules run in array order, so the file also sets priority.

### Decisions

- **The file is the only store.** Syncing a file with SwiftData would mean two sources of truth. Removing SwiftData also fixes two problems from the July analysis: live models crossing an actor boundary (#4) and orphaned condition rows (#5).
- **Rules become `Sendable` structs.** `RuleEngine` can then be tested without a database.
- **Flat conditions only.** The editor can't create subgroups, so the file won't support them (#7).

### Desktop apps as targets

`openInApp` accepts any bundle ID and `openURL` can find apps that aren't browsers, but the rule editor lists only browsers. The file will allow any app.

- Let the editor pick from `installedApps` too, as it already does for source apps.
- Check that Zoom, Teams, Slack, Figma and Notion open the right page when handed an `https://` link. Apps that don't would need a converted link, which is out of scope here.

### Behavior to get right

- **Keep symlinks.** Dotfiles will link this file. An atomic save replaces a link with a regular file, so resolve the link first and write to its target.
- **Pick up outside edits.** Before handling a link, reload if the file changed. Do the same when Settings opens.
- **Never destroy a broken file.** If it doesn't parse, keep the last good rules, show the error in Settings and block saving until it is fixed.
- **Never widen a rule.** Today an invalid regex is dropped on save, which can leave a rule that matches everything (#8). Reject it in the editor, and skip such a rule when loading.
- **Refuse newer versions.** If `version` is higher than supported, treat the file as read-only.

### Migration

On first launch without a file, read the SwiftData rules and UserDefaults values and write the file. Leave the old store untouched. Remove the migration code and the SwiftData models in a later release.

### Steps

1. `refactor`: add value types for rules and make `RuleEngine` use them, with tests.
2. `feat`: add `ConfigStore` to load, save and reload the file, with tests.
3. `feat`: switch Settings, the rule editor and `BrowserManager` to `ConfigStore`, and migrate existing data.
4. `feat`: reorder rules by dragging (#6).
5. `feat`: allow desktop apps as rule targets in the editor.
6. `docs`: describe the file in `README.md` and update the architecture table in `AGENTS.md`.

### Tests

- Engine: `all`, `any`, `none`, no conditions, missing host, missing source app, bad regex.
- Store: round trip, saving through a symlink, broken JSON, newer version, outside edit.
- Migration: existing rules and order are preserved, and it runs once.

---

## 2. Release

- The latest release is 1.0.5. The loop fix and working picker shortcuts were merged later and are unreleased, so **release 1.0.6 from `main` first**, before starting on the rules file.
- Release the rules file as 1.1.0.
- `scripts/release.sh` needs Xcode, the Developer ID certificate and the notary profile. Run it on the Mac that has them.

---

## 3. Homebrew

Create a tap, `sanyer/homebrew-tap`, with one cask:

```ruby
cask "browserhop" do
  version "1.1.0"
  sha256 "<sha256 of the DMG>"

  url "https://github.com/sanyer/BrowserHop/releases/download/v#{version}/BrowserHop-#{version}.dmg"
  name "BrowserHop"
  desc "Default browser that routes links to other browsers by rule"
  homepage "https://github.com/sanyer/BrowserHop"

  app "BrowserHop.app"
end
```

- Add the minimum macOS version. The deployment target is 26.3, so consider lowering it if older Macs should work.
- Have `release.sh --publish` update the version and checksum in the tap.
- Check it with `brew audit --cask` and a clean install.

---

## 4. Dotfiles

Once 1.1.0 is on Homebrew:

1. Replace `yojam` with `sanyer/tap/browserhop` in the `Brewfile`.
2. Link `.config/browserhop/config.json` in `install.sh`.
3. Remove the Yojam lines from `apps.sh`.

## Out of scope

- Converting web links to app-specific ones, such as `https://` to `slack://`.
- Rewriting URLs, such as Reddit to Old Reddit.
