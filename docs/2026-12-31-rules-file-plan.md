# Plan: BrowserHop 1.0.6 to 1.8.0 — 2026-12-31

Goals:

- Make BrowserHop ready for more users.
- Set it up on a new Mac from a dotfiles repo, with no manual steps except choosing it as the default browser.

Nothing here is implemented yet. Numbers like #4 refer to `2026-07-20-fable-analysis.md`.

## Releases

| Version | Theme | Main risk |
|---|---|---|
| no release | Tests in CI, security policy | none |
| 1.0.6 | Links and picker keys work | none, already on `main` |
| 1.0.7 | Safer rules, more Macs | signing change |
| **1.1.0** | **Automatic updates** | the updater itself |
| 1.1.1 | First real update, accessibility | updating in public |
| **1.2.0** | **Rules in a file** | data migration |
| **1.3.0** | **Better rules** | low |
| **1.4.0** | **See what happened** | low |
| **1.5.0** | **Easier start, faster picker** | low |
| **1.6.0** | **Browser profiles** | differs per browser, file format change |
| **1.7.0** | **Rules per Mac** | file format change |
| **1.8.0** | **iCloud sync** | conflicts |

### What matters most

- **Must have:** no lost links, safe rules, automatic updates, the rules file, Slack and Discord links, and sign-in windows.
- **Should have:** the domain and subdomains condition, first-run setup, accessibility and browser profiles.
- **Minor, move or cut first:** opening `.html` files, Shift to choose, and the commit in About.

### Pacing rules

- One risky change per release. Signing, the updater, migration and sync never ship together.
- Patch releases fix or polish. Minor releases add something users notice.
- Fixes don't wait for the next minor version.
- Move an unfinished item to the next release instead of delaying this one.

### Every release

- CI is green, and updating from the previous version works.
- The app is signed and notarized. `lipo -archs` shows both `arm64` and `x86_64`.
- Release notes say what changed for users.

---

## Before 1.0.6: repo work

- Add a workflow that runs the unit tests on every push and pull request: `macos-26` runner, `-only-testing:BrowserHopTests`, signing off. Don't give it a schedule, because GitHub disables scheduled workflows in inactive repos. That has already happened to `codeql.yml`.
- Keep one CodeQL setup. GitHub's built-in one is active, so the disabled `codeql.yml` can go.
- Remove the template UI tests from the scheme. They only launch the app and measure launch time.
- Add `SECURITY.md` and turn on private vulnerability reporting.
- Check `make install`: it copies from `.build/DerivedData`, but `make build` doesn't build there.

## 1.0.6: links and picker keys work

- Release what is on `main`: no more loop when BrowserHop is the default browser, and working 1-9 keys in the picker.

**Done when:** both fixes work in the notarized build.

## 1.0.7: safer rules, more Macs

- **Stop rules from widening (#8).** An invalid regex or empty value is dropped on save today, so a rule can end up matching every link. Block saving and mark the field. A rule with no conditions at all stays valid as a catch-all.
- **Don't lose links (must have).** A second link replaces the picker for the first, and closing the old picker may close the new one too. Queue links instead, show how many are waiting, and remove the old picker's observers. Reproduce it first with `open https://example.com https://example.org` and no matching rules. Also check that the picker stays open when the source app quits.
- **Open `.html` files (minor).** The app declares these types, but no code handles them. Open them in the primary browser, or stop declaring them.
- **Hold Shift to choose (minor).** Skip the rules for one link and show the picker.
- **Support macOS 15.** Change `project.yml` and `AGENTS.md`. The only call found that needs 15 is `.defaultLaunchBehavior`. Going to 14 would need another way to open Settings, so stop at 15.
- **Sign without `--deep`.** Sign the app with its entitlements file. Don't use `--preserve-metadata=entitlements`, because Xcode may add a debug entitlement that fails notarization.
- **Fix the order in `release.sh`.** Run the checks and tests before committing the version bump, and use `date -u` for the build number so it never goes backwards.
- **Privacy statement** in the README: what BrowserHop sees, and that it stores and sends none of it.

**Done when:** two links opened at once both reach a browser, it runs on a real macOS 15 system, and `codesign -d --entitlements -` shows only what is expected.

---

## 1.1.0: automatic updates

Ships alone. If the updater is broken it can't repair itself, and users would have to reinstall by hand.

- **Use Sparkle 2.** Verifying and replacing an app safely is security-critical, so don't write our own. It is the first third-party dependency: name it as the exception in `AGENTS.md`.
- **Setup:** add it as a Swift package in `project.yml`. Put `SUFeedURL` and `SUPublicEDKey` in the Info.plist properties. Leave `SUEnableAutomaticChecks` unset, so Sparkle asks the user. Send no system profile.
- **Menu bar behavior:** update windows from a menu bar app can open behind other windows. Use Sparkle's gentle reminders, show a menu item when an update is waiting, and activate the app on a manual check.
- **Feed:** choose the URL carefully, because installed copies keep it. Use GitHub Pages, so the feed can change without a release.
- **Publishing:** run `generate_appcast` in a clean folder holding only the new DMG, with `--download-url-prefix` and `--maximum-deltas 0`.
- **Signing order:** Installer.xpc, Downloader.xpc with its own entitlements, Autoupdate, Updater.app, the framework, then the app.
- **Key:** create it once and never commit it. Back it up outside the Keychain, because it doesn't sync to other Macs through iCloud. Yojam lost its key when moving to a new Mac, and [users had to update by hand](https://github.com/fluffypony/yojam/issues/13).
- **Key check:** `release.sh` must stop if the key in the Keychain doesn't match `SUPublicEDKey` in the built app.
- **Debug builds:** turn the updater off, because their build number is `1`.
- **README:** correct the two "no network" claims.

**Done when:** one signed test build updates to another through a test feed, the key is backed up, and a bad release has been rehearsed.

### If a release is bad

Sparkle doesn't downgrade. Remove the release from the feed, then ship the last good code with a higher version and build number. Point the Homebrew cask at it too.

## 1.1.1: first real update

Small on purpose: it proves that updates work for real users.

- **VoiceOver:** name every icon-only button, such as show/hide browser, the rule menu and delete condition. Name the picker's browsers.
- **Reduce Motion:** turn off the picker's scaling and animation when it is set.
- **Report a Problem:** a menu item that opens a GitHub issue with the app and macOS versions filled in. Never include links or rules.
- **Internal:** make rules `Sendable` value types in `RuleEngine` (#4) with real tests (#3), and add `os.Logger` (#8). Never log full URLs.

**Done when:** 1.1.0 updates itself to 1.1.1, and every control works with VoiceOver.

### Then: Homebrew

Create `sanyer/homebrew-tap` with one cask:

```ruby
cask "browserhop" do
  version "1.1.1"
  sha256 "<sha256 of the DMG>"

  url "https://github.com/sanyer/BrowserHop/releases/download/v#{version}/BrowserHop-#{version}.dmg"
  name "BrowserHop"
  desc "Default browser that routes links to other browsers by rule"
  homepage "https://github.com/sanyer/BrowserHop"

  auto_updates true
  depends_on macos: ">= :sequoia"

  app "BrowserHop.app"

  zap trash: [
    "~/Library/Application Support/BrowserHop",
    "~/Library/Caches/ZhuzhaTech.BrowserHop",
    "~/Library/HTTPStorages/ZhuzhaTech.BrowserHop",
    "~/Library/Preferences/ZhuzhaTech.BrowserHop.plist",
  ]
end
```

- Never add `default.store` to `zap`: other apps may use it.
- Have `release.sh --publish` update the version and checksum. Check the cask with `brew audit --cask` and a clean install.

---

## 1.2.0: rules in a file

Rules live in SwiftData and browser order in UserDefaults, so neither can be tracked in dotfiles. Move both to:

`~/Library/Application Support/BrowserHop/config.json`

This is the standard place for Mac app data, and the only location BrowserHop reads.

```json
{
  "version": 1,
  "browsers": {
    "order": ["com.brave.Browser", "com.microsoft.edgemac"],
    "hidden": ["ZhuzhaTech.BrowserHop"]
  },
  "rules": [
    {
      "id": "work-apps",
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

- Rules run in array order. The other actions are `"picker"` and `"primary"`.
- `id` is optional in hand-written files. BrowserHop adds one when it saves. iCloud sync needs it later, or the first merge would duplicate rules.
- `"primary"` means the first visible browser. Today's code uses the system default when that isn't BrowserHop, so make both agree.

### Decisions

- **The file is the only store.** Two stores would mean two sources of truth. This also ends orphaned rows (#5).
- **Flat conditions only.** The editor can't create groups, so the file won't support them (#7).

### Domain and subdomains

Add an `inDomain` operator, shown as "is or is under". `github.com` then matches `gist.github.com` but not `notgithub.com`. Today "is" misses the first and "contains" matches both. Add it here so it is part of file version 1.

### Behavior to get right

- **Keep symlinks.** Dotfiles will link this file, and an atomic save would replace the link with a regular file. Resolve the link first and write to its target.
- **Pick up outside edits** before handling a link and when Settings opens.
- **Never destroy a broken file.** Keep the last good rules, show the error in Settings and block saving until it is fixed.
- **Skip a bad rule**, never widen it.
- **Refuse newer versions.** If `version` is higher than supported, treat the file as read-only.
- Add a "Show in Finder" button.

### Migration

- Run it once, and record that in UserDefaults. A missing file isn't enough: deleting it later would bring old rules back.
- The old store has no explicit path, so it is probably `~/Library/Application Support/default.store`, which other apps can share. Confirm this on a Mac with rules. Check that it exists before opening it, and never delete it.
- If it can't be read, say so and don't write an empty file. Today that error crashes the app.
- Keep today's meaning: an empty "any" rule never matches, so don't turn it into a catch-all.
- **Keep the migration code for good.** People can jump from 1.0.5 to any later version.
- Skip migration in tests, because unit tests launch the real app.
- Note in the release that going back to an older version brings back the old rules.

**Done when:** migration works on a copy of real data, and tests cover round trips, symlinks, broken JSON, newer versions and outside edits.

### Then: dotfiles

1. Replace `yojam` with `sanyer/tap/browserhop` in the `Brewfile`.
2. Link the config file in `install.sh`.
3. Remove the Yojam lines from `apps.sh`.

## 1.3.0: better rules

- **Reorder rules by dragging (#6).** The first match wins, so order matters.
- **Desktop apps as targets.** The engine already accepts any app, but the editor lists only browsers. Check that Zoom, Teams, Slack, Figma and Notion open the right page from an `https://` link.
- **Slack and Discord links (must have).** Yojam found that both apps come to the front but [ignore the web link](https://github.com/fluffypony/yojam/issues/41). Convert links to `slack://` or `discord://` only when the rule opens that app. Test while signed in, because Yojam couldn't.
- **No bouncing.** Slack hands links it can't open back to the default browser. Skip a rule if its target is the app the link came from.
- **Rule tester.** Paste a link, choose a source app, and see which rule matches and where it opens. Use the real `RuleEngine`.

**Done when:** the order survives a restart, and each listed app is marked as working or not in the README.

## 1.4.0: see what happened

- **Menu status:** `Last link: github.com → Edge (Work apps)`. Keep it in memory only, and show the host, never the full URL.
- **Default browser status:** `Not your default browser`, when that is the case.
- **Failure notifications:** for a broken file, a skipped rule or a missing target app.
  - Handle errors from `NSWorkspace.open`, which are ignored today.
  - Ask for permission on the first failure, not at launch.
  - Implement `willPresent`, because macOS hides notifications from the active app by default.
  - Notify once per problem, not once per link.
- **Commit in About**, with `-dirty` for uncommitted changes. Cut this first if time is short.

**Done when:** no full URL is shown, stored or logged.

## 1.5.0: easier start, faster picker

Not a redesign: no themes, new layouts or extra animations.

- **First-run setup:** a "Set as default browser" button and a suggested first rule. After that, don't open Settings on every launch.
- **Visible picker keys:** show the numbers, and support arrow keys and Return.
- **Sign-in windows (must have).** Apps like Slack and Claude sign in through `ASWebAuthenticationSession`, which [falls back to Safari](https://github.com/fluffypony/yojam/issues/35) if the default browser doesn't support it. Handle these requests and send them through the rules. BrowserHop can't return the result to the app, so test which sign-ins finish.
- **"Always open here":** create a rule for the link's domain or source app from the picker.

**Done when:** a new user finishes setup without the README, and signing in to Slack opens the browser chosen by the rules.

---

## 1.6.0: browser profiles

Let a rule open a specific profile, such as work or personal in the same browser. This is the largest feature here, so it ships alone.

- Start with Chromium browsers: Chrome, Edge and Brave. Add Firefox only if people ask. Safari has no known way to do this.
- Read profile names from the browser's own files, and let people choose them in the editor and picker.
- Save an optional `profile` next to `open`. Raise the file's `version` to 2, because an older app would ignore it and use the wrong profile.
- If the profile is missing, show the picker instead of guessing.

**Done when:** links open in the right profile whether the browser is running or closed, and 1.5.0 treats a version 2 file as read-only.

## 1.7.0: rules per Mac

- Add an optional `machines` list to rules, so work rules don't run on a personal Mac.
- Raise the file's `version` to 3. An older app would ignore `machines` and run the rule everywhere.
- Useful on its own with dotfiles, before iCloud sync exists.

**Done when:** 1.6.0 treats a version 3 file as read-only.

## 1.8.0: iCloud sync

Optional and off by default.

- **It works outside the App Store.** Apple's docs disagree on this, but Yojam 1.4.0 is signed with Developer ID, notarized and has the key-value entitlement in its Apple-issued profile. Still try a signed build on two Macs first.
- **One key per rule**, plus one for order and one for deletions. A single value would overwrite whole rule sets. Limits: 1 MB in total and 1,024 keys.
- **Hand edits count.** Compare the file with the last synced copy, because someone editing JSON won't update a modified time. Keep sync data outside `config.json`.
- **Conflicts:** the newest edit wins per rule. Record deletions, or another Mac that still has the rule will bring it back.
- **Merge before the first send,** so a new Mac can't overwrite the others. If iCloud has no data yet, wait a few seconds before sending.
- **Avoid echoes:** don't send back a change that just came from iCloud, and skip sending when nothing changed.
- **First sync:** if both sides have rules, ask whether to merge, keep this Mac's or use iCloud's.
- **Linked files:** warn before turning sync on if the config file is a symlink, because dotfiles and iCloud would both change it.
- **Signing:** needs the key-value entitlement and an embedded Developer ID profile. Switch `release.sh` to `xcodebuild archive` and `-exportArchive`, so Xcode handles both. Check that the profile allows the signed entitlement before notarizing.
- **CI:** unsigned builds can't use this entitlement, so remove it there and test with a fake store.
- **Reference:** Yojam's [`SettingsSyncTests.swift`](https://github.com/fluffypony/yojam/blob/main/Tests/YojamTests/SettingsSyncTests.swift) is a good list of cases to cover.

**Done when:** conflicts, deletions and first sync pass on two Macs, and BrowserHop works the same with sync off.

---

## Decide after 1.5.0: App Store

Keep BrowserHop free on GitHub and Homebrew for now. Revisit this if people use it.

- It requires the App Sandbox, which is off today. Test source app detection and opening links in chosen apps with it on.
- A sandboxed app keeps its config in its own container, so linking the file from dotfiles will probably not work.
- Sparkle isn't allowed there, so it needs a separate build.
- Selling in the EU can mean publishing a trader's contact details.

## Out of scope

- Converting web links to app-specific ones, except for Slack and Discord.
- Rewriting URLs, such as Reddit to Old Reddit.
- Clipboard monitoring, tracker removal, browser extensions and learning from choices.
- Analytics and crash-reporting services.
