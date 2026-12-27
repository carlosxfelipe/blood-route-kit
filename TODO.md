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
     v.tabs("tabs", native.Tabs { tint: BLOOD, scheme }) { v =>
     ```
4. **Add a test in `src/main_tests.blood`:**
   - Verify `app/tabs` starts with `colorScheme == "inherit"` and updates to `"dark"`, `"light"`, and back to `"inherit"` when tapping `app/tabs/profile/profile/preferences/appearance/options/{dark,light,system}`.
5. **Verify and clean up:**
   - Run `npm test` and `npm run build:web`.
   - Verify on a physical iPhone by toggling `Light`, `Dark`, and `System` in Profile.
   - Delete this `TODO.md` once applied on `main`.
