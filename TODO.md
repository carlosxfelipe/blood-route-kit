# Review of blood-native main · 2027-01-01

Initial review checked the local [blood-native snapshot](https://github.com/erkamyaman/blood-native/commit/d54761e) against blood-route-kit `322555c`. PRs #320 and #322 merged upstream after that review.

| Item | Status | Next step |
| --- | --- | --- |
| iOS tab appearance | [#128](https://github.com/erkamyaman/blood-native/pull/128) merged | Pass `Tabs.scheme` and test theme changes. |
| iOS navigation headers | [#243](https://github.com/erkamyaman/blood-native/pull/243) merged | Configure Explore and Detail and test on both sides of iOS 26. |
| Web autofill | Only the HTML autocomplete hint is present | Request autofill styling and value synchronization upstream. |
| Web formSheet | Partial support | Keep the custom overlay and request missing visuals and dismissal gestures. |
| Web alert lifetime | [#305](https://github.com/erkamyaman/blood-native/pull/305) merged | Verify the packaged fix in the app after updating. |
| Web alert appearance | [#320](https://github.com/erkamyaman/blood-native/pull/320) merged | Integrate after a release includes `cmds.ask_with_scheme`. |
| Web preview background | [#322](https://github.com/erkamyaman/blood-native/pull/322) merged | Integrate after a release includes `v.preview_scheme`. |
| Web autofill | [#329](https://github.com/erkamyaman/blood-native/pull/329) approved | Track the merge and integrate after a published release includes the change. |
| iOS tab icons | Template images supported | Use PNG assets now or request inline SVG support. |

**Dependency check.** Keep `main` on the npm release pinned by `package-lock.json` (currently `0.2.2`). Use local tarballs only on branches for testing upstream changes before opening a PR. After switching back to `main`, run `npm install` to restore the locked version before testing.

**Toolchain.** The clone targets Blood `0.0.30` in `packages/blood-native/tools/toolchain.mjs`. The app defaults to `0.0.23` in `scripts/verify.sh`. Check the chosen release's `TESTED_BLOOD` before updating the script.

---

# TODO: Sync In-App Theme with Native iOS Tab Bar (Liquid Glass) on `main`

## Context

When the user changes **Appearance** (`Light` / `Dark` / `System`) in the app on iOS, the native tab bar (`v.tabs` / iOS 26 Liquid Glass) still follows only the OS appearance until `Tabs.scheme` is passed.

Support for `native.ColorScheme` and `Tabs.scheme` is already merged on `main` in [`erkamyaman/blood-native`](https://github.com/erkamyaman/blood-native) (PR `#128`), but the `0.2.2` npm release was cut as a hotfix directly from `0.2.1` and does not include this change yet.

## Checklist (apply directly on `main`, without pulling from `fix/tabs-color-scheme`)

1. **Wait for a new npm release built from `main` (`> 0.2.2`):**
   - Run `npm view blood-native version` and confirm a version published from `main` (e.g., `0.2.3+`) is available.
2. **Update the dependency in `blood-route-kit`:**
   - On `main`, run:
     ```sh
     npm install blood-native@latest
     ```
   - Verify `node_modules/blood-native/blood/native/tabs.blood` includes `pub enum ColorScheme` and `pub scheme: ColorScheme`.
3. **Update `src/main.blood`:**
   - Inside `if v.env.platform is .Ios` in `draw(s, mut v)`, map `s.theme` to `native.ColorScheme` and pass `scheme` to `native.Tabs`:
     ```blood
     let scheme: native.ColorScheme = match s.theme {
         .System => .Auto
         .Light => .Light
         .Dark => .Dark
     }
     v.tabs("tabs", native.Tabs { tint: theme.primary, scheme }) { v =>
     ```
4. **Add a test in `src/main_tests.blood`:**
   - Verify `app/tabs` starts with `colorScheme == "inherit"` and updates to `"dark"`, `"light"`, and back to `"inherit"` when tapping `app/tabs/profile/profile/preferences/appearance/options/{dark,light,system}`.
5. **Verify and clean up:**
   - Run `npm test` and `npm run build:web`.
   - Verify on a physical iPhone by toggling `Light`, `Dark`, and `System` in Profile.
   - Delete this `TODO.md` once all TODO items are applied on `main`.

---

# TODO: Improve Native iOS Navigation Header Blur / Scroll-Edge Effect

## Context

Explore and Detail both use `bar: native.CLEAR` on iOS. Only Explore enables large titles. Scrolling can expose a harsh rectangular blur edge over content such as the crimson `blood_animation` chamber. Both headers still follow the OS appearance.

Support for `native.ScrollEdge`, `native.BlurEffect`, and `Screen.{blur, scroll_edge, scheme}` is already merged on `main` in [`erkamyaman/blood-native`](https://github.com/erkamyaman/blood-native) (PR `#243`), and validated via local tarball on branch `fix/ios-header-blur`, but `0.2.2` on npm does not include this change yet.

Reference behavior from `expo-pulse-kit/src/layouts/native-stack-options.ts`:
- On iOS 26+ (Liquid Glass): `headerTransparent: true`, `headerBlurEffect: undefined`, `scrollEdgeEffects: { top: "soft" }`.
- On older iOS: `headerTransparent: true`, `headerBlurEffect: isDark ? "systemUltraThinMaterialDark" : "systemUltraThinMaterialLight"`.

## Checklist (apply directly on `main`, once a new npm release `> 0.2.2` is published)

1. **Wait for a new npm release built from `main` (`> 0.2.2`):**
   - Run `npm view blood-native version` and confirm a version published from `main` (e.g., `0.2.3+`) is available.
2. **Update the dependency in `blood-route-kit`:**
   - On `main`, run `npm install blood-native@latest`.
   - Verify `node_modules/blood-native/blood/native/nav.blood` includes `pub enum ScrollEdge`, `pub enum BlurEffect`, and `Screen.{blur, scroll_edge, scheme}`.
3. **Update `src/main.blood`, `src/screens/explore.blood`, and `src/screens/detail.blood`:**
   - Configure `scroll_edge: .Soft` on iOS 26+ (`v.env.os >= 26`), `blur: .UltraThinDark` / `.UltraThinLight` on older iOS (synced with `dark_of(s, v)`), and `scheme` mapped from `s.theme`.
   - Align `scripts/verify.sh` with the Blood version tested by the selected release.
4. **Add tests in `src/screens/explore_tests.blood` and verify:**
   - Verify `topScrollEdgeEffect`, `blurEffect`, `userInterfaceStyle`, and `backgroundColor` across iOS 26+, iOS `< 26`, and `Light` / `Dark` / `System` theme modes.
   - Run `./scripts/verify.sh`.
   - Confirm smooth top blur transition on a physical iPhone in both Light and Dark mode while scrolling `Explore` and `Detail`.

---

# TODO: Support Browser Autofill Styling & Floating-Label Detection on Web

**Approved upstream** in [PR #329](https://github.com/erkamyaman/blood-native/pull/329). The change is not yet confirmed in a published npm package; integrate it after a release includes it.

## Context

On Web, browsers (Chrome/Safari) force an opaque yellow/blue `:-webkit-autofill` background and dark text color on saved login/password `<input>` elements, and may populate values without firing an immediate input event — causing `text_field` (`src/components/controls/text_field.blood`) floating labels to sit over autofilled text.

In `blood-native` `0.2.2`, the Web shell (`node_modules/blood-native/web/page.html` and `runtime.js`) already resets `.bn-input` (`outline: 0; background: none`), but does not handle `:-webkit-autofill` styling or expose DOM `<style>` / `data-*` hooks from `.blood` code.

On upstream main, `packages/blood-native/web/dom.ts` sets `autocomplete` and forwards normal input events. The host has no autofill-specific event handling or CSS in `web/page.html`. The app floats labels on focus or a nonempty value, so silent autofill can still leave a label over the text.

Reference implementation in `expo-pulse-kit/src/components/core/web-autofill.ts`:
- Inject `:-webkit-box-shadow: 0 0 0 1000px var(--app-autofill-bg) inset !important` and `-webkit-text-fill-color` to preserve light/dark surface and ink colors.
- Detect autofill activation via `@keyframes` + `animationstart` (or `:-webkit-autofill` state) so floating labels elevate automatically.

## Checklist (once `blood-native` Web supports autofill styling/events)

1. **Check upstream `blood-native` Web support:**
   - Verify whether `web/page.html` / `web/runtime.js` handles `.bn-input:-webkit-autofill` colors and notifies `TextInput` (or exposes autofill state/events to Blood).
2. **Integrate with `src/components/controls/text_field.blood`:**
   - Ensure `text_field` and `text_field_password` pass surface/ink colors and float their labels automatically when browser autofill populates a field.
3. **Verify:**
   - Run `./scripts/verify.sh`.
   - Test saved credential autofill in Chrome and Safari on `npm run web` in both Light and Dark mode.

---

# TODO: Upstream `blood-native` Web `formSheet` Visuals

- Upstream `packages/blood-native/web/dom.ts` handles half height, rounded top corners, slide transitions and nonmodal interaction. The Web sheet still lacks a dimmed backdrop, border or shadow, grabber and drag-to-dismiss.
- Keep `src/components/layout/bottom_sheet.blood` for the Web scrim, borders and grabber. In `src/main.blood`, Web mounts the overlay after the shell and Android mounts it inside the shell. Both cover the tab bar.
- Check Rubro's `src/ui/sheet.blood` separately when the upstream fallback improves.

---

# TODO: Verify the merged Web `alert.ask` fix in a published package

**Merged** in [PR #305](https://github.com/erkamyaman/blood-native/pull/305) at `5f13e20`. Version `0.2.2` placed the dialog inside `#app`, where the next render could remove it. The Web host now mounts it on `document.body` and removes it and its listeners when the host stops.

Both tests in `packages/blood-native/tests/dialog.test.mts` passed on `d54761e` using a simulated DOM.

## Checklist

1. Verify the installed npm package includes the fix in `web/runtime.js` and record the version in the app lockfile.
2. **Test `Native Alert` on `npm run web`:**
   - Open **Explore -> Dialog -> Native Alert** in Chrome/Safari while `BloodAnimation` is running, verify `<dialog class="bn-ask">` stays visible, and confirm both **Cancel** and **Confirm** resolve `Msg.CancelNativeAlert` / `Msg.ConfirmNativeAlert`.
   - Trigger a hot reload with the alert open. Verify it closes without sending an answer and a new alert works afterward.

---

# TODO: Adopt Web Native Alert appearance on `main`

**Merged upstream** in [PR #320](https://github.com/erkamyaman/blood-native/pull/320) on 2027-01-01. This follows [PR #305](https://github.com/erkamyaman/blood-native/pull/305), which fixed the alert lifetime. The per-alert scheme applies only to the Web dialog. iOS and Android keep their native appearance.

The [Route Kit integration](https://github.com/carlosxfelipe/blood-route-kit/commit/d640259) passed 95 app tests and the Web build with a local tarball. Route Kit `main` still uses npm `0.2.2`.

1. Once a published release includes `cmds.ask_with_scheme`, update the npm dependency and lockfile on `main`. Leave the test tarball on the feature branch.
2. Port the `.OpenNativeAlert` handler and regression test. Map System to `.Auto`, Light to `.Light` and Dark to `.Dark`. With `.Auto`, the dialog inherits the document scheme.
3. In Chrome and Safari, check **Explore → Dialog → Native Alert** with Light on a dark system, Dark on a light system, and System with both OS themes. Verify the background, text, buttons, Cancel and Confirm.

---

# TODO: Sync the Web preview background with app appearance

**Merged upstream** in [PR #322](https://github.com/erkamyaman/blood-native/pull/322) at `7486de8`. `v.preview_scheme` controls the background around the phone without changing `v.env.dark` or the per-alert settings from PR #320.

1. Once a published release includes `v.preview_scheme`, update the npm dependency and lockfile on `main`. In `src/main.blood`, map System to `.Auto`, Light to `.Light` and Dark to `.Dark` in `draw`.
2. Test Light on a dark OS and Dark on a light OS in Chrome and Safari. The area outside the phone should switch immediately without reloading.
3. Switch back to System and change the OS appearance in both directions. Verify that the app and surrounding background follow it and that per-alert overrides remain independent.

---

# TODO: Custom Vector Icons (`IconName` / SVG) on Native iOS Tabs

## Context

In `src/main.blood`, iOS native tabs (`v.tabs` / `native.Tab` in `.blood-native/native/tabs.blood`) currently use Apple SF Symbols (`symbol: "house.fill"`, `"safari"`, `"person.fill"`), while Android and Web use the custom Lucide SVG icons from `src/components/display/icon.blood` via `src/components/layout/tab_bar.blood`.

Using `symbol` ties the iOS tab bar to SF Symbols; `native.Tab.icon` already supports static template image assets (`.png` files via `iconImageSource` + `iconImageRenderingMode: "template"`), whereas passing inline vector SVG paths (`IconName.path_data()`) directly to `native.Tab` requires upstream `blood-native` support (rasterizing/converting SVG paths into template images for `RNSTabsScreenIOS`).

## Checklist

1. **Decide approach:**
   - Either export monochrome template `.png` assets (e.g. `assets/tabs/{home,explore,profile}.png`) from Lucide SVGs and pass `Tab.icon`, **or** add inline SVG/path icon support to `blood-native` (`native.Tab`).
2. **Update `src/main.blood` & `src/main_tests.blood`:**
   - Replace `symbol` on `v.tab` (`Home`, `Explore`, `Profile`) with custom icons matching `src/components/display/icon.blood`.
   - Update `iconType` / `iconImageSource` assertions in `src/main_tests.blood`.
3. **Verify:**
   - Run `./scripts/verify.sh` and check selected/unselected template tinting (`theme.primary`) on a physical iPhone (iOS Liquid Glass).
