<p align="center">
  <img src="assets/splash-icon.png" alt="Blood Route Kit" width="120" />
</p>

# Blood Route Kit

Mobile starter kit built with [Blood](https://blood-lang.org) and [Blood Native](https://github.com/erkamyaman/blood-native) (real native iOS and Android views inside Expo).

## Preview

Live web preview: **[blood-route-kit.netlify.app](https://blood-route-kit.netlify.app/)**

### Light Mode

![Blood Route Kit — Light Mode (Home, Explore, Profile)](preview/screens-light.png)

### Dark Mode

![Blood Route Kit — Dark Mode (Home, Explore, Profile)](preview/screens-dark.png)

## Prerequisites

This project uses **Blood `v0.0.22`** and **`blood-native ^0.1.0`**. To run, test, or build locally, you need **Node.js**, the **Blood** compiler, and **Clang 16+ / `lld`** with WebAssembly support.

- **Install Blood (macOS, Linux & Windows):** follow the official instructions at [blood-lang.org](https://blood-lang.org) or download a release from [GitHub Releases](https://github.com/anomalyco/blood/releases).
- **Blood Native setup:** see the [Blood Native repository](https://github.com/erkamyaman/blood-native) for platform requirements, or run `npm run doctor` after installing dependencies.

## Clone

```sh
git clone https://github.com/carlosxfelipe/blood-route-kit.git
cd blood-route-kit
```

## Install `node_modules`

```sh
npm install
```

Make sure the Blood toolchain and native dependencies are ready:

```sh
npm run doctor
```

## Run (iOS, Android & Web)

```sh
npm start
```

- Scan the QR code with **Expo Go**, or press `i` (iOS) / `a` (Android) to open the app.
- Edit `src/main.blood` (or any file under `src/`) and save — the screen updates while keeping app state.
- You can also launch a target directly:

```sh
npm run ios
npm run android
npm run web
```

## Test & Check

Run the headless native test suite (`src/**/*_tests.blood`, no phone or simulator needed):

```sh
npm test
```

Run Blood type and ownership checks:

```sh
blood check
```

## Build Android APK

Using the `package.json` script (prebuilds `android/`, builds the release APK, and copies it to `apk/blood-route-kit-v1.0.0.apk`):

```sh
npm run build:android
```

Or directly via Expo (also supports iOS):

```sh
npx expo run:ios --configuration Release
npx expo run:android --variant release
```

Update the app name, icons (`assets/`), and `com.example.bloodroutekit` identifiers in `app.json` before publishing.

## Build Web (Static Export)

Export a standalone static WebAssembly bundle (`index.html`, `runtime.js`, `app.wasm`, and supported `assets/`) into `dist/`:

```sh
npm run build:web
```

Or directly via Blood Native:

```sh
npx blood-native export dist
```

You can deploy the generated `dist/` folder directly to any static host (such as Netlify via drag-and-drop or `netlify deploy --prod --dir=dist`). Note that `npm run build:web` requires the Blood compiler and WebAssembly `clang`/`lld` toolchain on the machine running the build, so default CI containers like Netlify's cannot build it without installing them first.

## Editor Support (VS Code / Antigravity IDE)

For `.blood` syntax highlighting, language server support, and file icons, install the **[Blood](https://github.com/LegacyCodeHQ/vscode-blood)** extension (`legacycodehq.blood`) in VS Code or Antigravity IDE.

## Notes

- **Architecture (`src/`):** State, messages, update logic (`on`), and view rendering (`draw`) live in `src/main.blood`, centralized colors and light/dark helpers in `src/theme.blood`, screens in `src/screens/` (`home.blood`, `explore.blood`, `profile.blood`), reusable UI pieces in `src/components/` (`icon.blood`, `switch.blood`, `button.blood`, `counter.blood`, `tab_bar.blood`, `blood_animation.blood`), and co-located tests in matching `*_tests.blood` files across `src/`.
- **Navigation tabs (`src/main.blood`, `src/components/tab_bar.blood`):** On iOS, the app uses `blood-native`'s native `v.tabs` / `v.tab` (`UITabBarController` with SF Symbols and automatic Liquid Glass on iOS 26+). On Android and Web, it falls back to the custom `tab_bar` component with vector SVG icons.
- **Explore & Button component (`src/components/button.blood`, `src/components/icon.blood`, `src/components/blood_animation.blood`, `src/screens/explore.blood`):** `button` supports `Filled`, `Tonal`, `Outlined`, and `Text` variants (`ButtonVariant`), typed `left_icon` / `right_icon` (`Option<IconName>` via `icon`), `disabled`, `loading` (with native `v.spinner`), `full_width`, `height`, and `radius` via `ButtonOptions`. The **Explore** tab wraps this showcase inside a native navigation stack (`v.stack` + `v.screen`) with an `"Explore"` header themed to the active light/dark palette.
- **Profile & Theme switching (`src/screens/profile.blood`, `src/components/switch.blood`, `src/theme.blood`, `src/main.blood`):** The **Profile** tab displays user stats, a `switch` notifications toggle (native `v.switch` on iOS/Web, animated NitroUI-style switch fallback on Android), and an **Appearance** selector (`Light`, `Dark`, `System`) backed by `ThemeMode` in `State` (updating surfaces, text, buttons, tab bar, and `v.status_bar`).
- **Haptic feedback (`src/main.blood`, `expo-haptics`):** Interactive actions (`Tap`, tab switches, Explore buttons, Blood simulation pulse/pause, notifications toggle, and theme changes) trigger tactile device feedback via `cmds.haptic(...)` (`.Light`, `.Select`, `.Medium`). To disable it, remove the `cmds.haptic(...)` calls from `on` in `src/main.blood` (and update the corresponding `t.called("haptics", "play")` assertions in `src/main_tests.blood` and `src/screens/explore_tests.blood`).
- **Web hover limitation (`blood-native`):** The `blood-native` Web runtime only binds pointer press/drag/release events (`pointerdown`, `pointermove` while pressed, `pointerup`, `pointercancel`) and `native.Style` only exposes press states (`press_opacity`, `press_scale`, `press_background`), with no `pointerenter`/`pointerleave` events or `:hover` styling hooks. As a result, buttons show click/press feedback on Web but cannot render hover states from app code without upstream support in `blood-native`.
- **Icons (`src/components/icon.blood`, `react-native-svg`):** `icon` (`IconName` + `IconOptions`) renders crisp 24×24 vector SVG icons via `v.svg` and `v.path` (backed by `react-native-svg` on iOS/Android and native `<svg>` on Web), tinting dynamically across light and dark themes via `currentColor`.
- **Agent guide:** See `AGENTS.md` for Blood and Blood Native conventions used in this project.

## License

This project is licensed under the [MIT License](LICENSE).
