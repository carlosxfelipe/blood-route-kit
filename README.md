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

This project uses **Blood `0.0.23`** and **`blood-native ^0.2.2`**. To run, test, or build locally, you need **Node.js**, the **Blood** compiler, and **Clang 16+ / `lld`** with WebAssembly support.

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

Run the full verification script (checks, lint, tests, and web export):

```sh
./scripts/verify.sh
```

## Components

All app components are organized by category under `src/components/`, styled with `src/theme.blood` (`Light`, `Dark`, `System`) and tested in co-located `*_tests.blood` suites. You can try them interactively on the **Explore** tab (`src/screens/explore.blood`):

- **Controls (`controls/`):** `button` (`Filled`, `Tonal`, `Outlined`, `Text`, loading & disabled states), `chip` / `chips`, `switch` (native on iOS/Web, animated fallback on Android), and `text_field` / `text_field_password` (floating label, hint, error state, password toggle).
- **Feedback (`feedback/`):** `progress_bar` (borderless capsule bar), `skeleton` (`skeletons`, `skeleton_text`), and `toast` (floating contrast overlay).
- **Layout (`layout/`):** `card` (`card_button`, `card_header`, `card_footer`), `item` / `item_switch`, `bottom_sheet` (native iOS/Android sheet and web overlay with scrim, border, grabber, and close icon), and `tab_bar` (Android/Web fallback alongside native iOS `v.tabs`).
- **Display (`display/`):** `avatar` (initials, icon, or image) and `icon` (40 typed 24×24 Lucide vector SVG icons with zero extra dependencies).
- **Features (`features/`):** `blood_animation` (interactive simulation on **Explore**), `counter`, and `rubro_showcase`.

## Rubro UI

For reference and comparison, `src/ui/` (`app.rubro`) also keeps an untouched 1:1 copy of the 10 components and `theme` from **[Rubro](https://github.com/caionunespn/rubro)** (`avatar`, `button`, `card`, `chip`, `field`, `item`, `progress`, `sheet`, `skeleton`, `toast`), browsable from **Explore -> Items -> Rubro UI** (`src/screens/rubro.blood`).

```sh
# List all available Rubro components
npx rubro list

# Compare src/ui/ against Rubro (pass a name to filter)
npx rubro diff

# Copy components (and dependencies such as theme) into src/ui/
npx rubro add card chip

# Update existing components in src/ui/ (overwriting local changes)
npx rubro add avatar button card chip field item progress sheet skeleton toast --force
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

- **Architecture (`src/`):** App state/loop in `src/main.blood`, theme tokens in `src/theme.blood`, screens in `src/screens/`, app-themed and custom components in `src/components/`, untouched [Rubro](https://github.com/caionunespn/rubro) components in `src/ui/`, and co-located tests in `*_tests.blood`.
- **Navigation:** Native `v.tabs` (`UITabBarController` + SF Symbols) on iOS and custom `tab_bar` fallback on Android/Web; **Explore** pushes the dedicated **Rubro UI** screen (`src/screens/rubro.blood`) inside `v.stack`.
- **Theme & Controls:** `ThemeMode` (`Light`, `Dark`, `System`) drives app colors, `v.status_bar`, and `v.env.dark` for Rubro; `switch` uses native `v.switch` on iOS/Web and an animated fallback on Android.
- **Icons & Feedback:** Vector 24×24 SVG icons via `src/components/display/icon.blood` (`react-native-svg` / `<svg>`); tactile feedback via `cmds.haptic(...)` (`expo-haptics`).
- **Web hover:** `blood-native` Web only exposes press states (`press_opacity`, `press_scale`, `press_background`), without `:hover` hooks.
- **Conventions:** See `AGENTS.md` for Blood, Blood Native, and Rubro UI guidelines.

## License

This project is licensed under the [MIT License](LICENSE).
