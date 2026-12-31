# Plan: Rules File, Release and Homebrew — 2026-12-31

Goal: set up BrowserHop on a new Mac from a dotfiles repo, with no manual steps except choosing it as the default browser.

Nothing here is implemented yet. Each step is a separate commit or PR, in this order.

---

## 1. Rules file

Rules live in SwiftData and browser order lives in UserDefaults, so neither can be tracked in dotfiles. Move both to one JSON file:

`~/Library/Application Support/BrowserHop/config.json`

This is the standard place for Mac app data. It is the only location BrowserHop reads, so there are never two files that disagree. Dotfiles can link the file there. Settings should have a "Show in Finder" button for it.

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
- **Never widen a rule.** Today an invalid regex or empty condition is dropped on save, which can leave a rule that matches everything (#8). Reject both in the editor, and skip such a rule when loading.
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

## 2. Visibility

Show what BrowserHop did and why. Release this with the rules file or right after it.

- **Status lines in the menu.** Disabled items at the top of the menu bar menu:
  - `Last link: github.com → Edge (Work apps)`: host, target and matching rule. Say `picker` or `no rule` when that applies.
  - `Not your default browser`, only when another app is the default.
  - Keep the last link in memory only, and show the host, never the full URL.
- **Notifications for failures.** Notify when the rules file can't be read, a rule is skipped, or a target app is missing and a fallback was used.
  - Ask for permission on the first failure, not at launch.
  - Implement `userNotificationCenter(_:willPresent:)`, because macOS hides notifications from the active app by default.
  - Notify once per problem, not once per link.
  - Also log failures with `os.Logger` (#8).
- **Commit in About.** Show the short git hash next to the version, with `-dirty` for uncommitted changes and nothing when git is unavailable. Set it at build time through a build setting and an Info.plist key.

### Steps

1. `feat`: return the matching rule from `RuleEngine` and show the last link in the menu.
2. `feat`: show when BrowserHop isn't the default browser.
3. `feat`: log failures and show notifications.
4. `feat`: show the git commit in About.

---

## 3. Easier start, faster picker

Release as 1.2.0. This is not a redesign: the goal is that new users get going without the README, and links take fewer clicks.

- **First-run setup.** A "Set as default browser" button and a suggested first rule. After setup, don't open Settings on every launch.
- **"Always open here" in the picker.** Choosing a browser with this on creates a rule for the link's domain. Offer the source app as an alternative.
- **Visible picker keys.** Show the 1-9 numbers, and support arrow keys and Return.
- **Rule tester.** Paste a link, choose a source app, and see which rule matches and where the link opens. Reuse `RuleEngine`, so the result is always the real one.

Not included: themes, new layouts and extra animations.

### Steps

1. `feat`: first-run setup.
2. `feat`: show picker shortcuts and support arrow keys and Return.
3. `feat`: create a rule from the picker.
4. `feat`: add the rule tester.
5. `docs`: update the README with new screenshots.

---

## 4. iCloud sync

Optional, off by default, and released as 1.3.0, once the rules format has settled. It lets people share rules between Macs without managing files.

- **Service:** `NSUbiquitousKeyValueStore`. Its 1 MB limit is plenty for rules, and it needs no server or account beyond iCloud.
- **The file stays the store.** Sync copies changes between the file and iCloud. BrowserHop works the same with sync off or iCloud unavailable.
- **Rules can be limited to one Mac.** Add an optional `machines` list to rules, so work rules don't run on a personal Mac. Limited rules still sync, and Settings says so.
- **Conflicts:** give each rule a stable `id` and a modified time, and let the newest edit win per rule. Record deletions, so an older Mac can't bring a rule back.
- **First sync:** if both sides have rules, ask whether to merge, keep this Mac's or use iCloud's. Never overwrite silently.
- **Linked files:** if the config file is a symlink, warn before turning sync on, because dotfiles and iCloud would both change it.
- **Too large or failed:** show the error in Settings and keep the local file.

### Signing

- Add the `com.apple.developer.ubiquity-kvstore-identifier` entitlement and a Developer ID provisioning profile with iCloud enabled.
- Fix `release.sh` first. It re-signs with `codesign --force --deep` and no `--entitlements`, which drops the app's entitlements. Check the signed app with `codesign -d --entitlements -` before notarizing.

### Steps

1. `fix`: keep entitlements when signing in `release.sh`.
2. `feat`: add `id`, modified time and `machines` to rules.
3. `feat`: sync with iCloud, with tests for merging, deletions and first sync using a fake store.
4. `docs`: update `README.md`, which says "no network calls", to explain the optional sync.

---

## 5. Release

- The latest release is 1.0.5. The loop fix and working picker shortcuts were merged later and are unreleased, so **release 1.0.6 from `main` first**, before starting on the rules file.
- Release the rules file as 1.1.0, the picker and setup work as 1.2.0, and iCloud sync as 1.3.0.
- Have `release.sh` check the built app with `lipo -archs` and stop unless it contains both `arm64` and `x86_64`.
- `scripts/release.sh` needs Xcode, the Developer ID certificate and the notary profile. Run it on the Mac that has them.

---

## 6. Homebrew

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

## 7. Dotfiles

Once 1.1.0 is on Homebrew:

1. Replace `yojam` with `sanyer/tap/browserhop` in the `Brewfile`.
2. Link the config file to `~/Library/Application Support/BrowserHop/config.json` in `install.sh`.
3. Remove the Yojam lines from `apps.sh`.

## Out of scope

- Converting web links to app-specific ones, such as `https://` to `slack://`.
- Rewriting URLs, such as Reddit to Old Reddit.
