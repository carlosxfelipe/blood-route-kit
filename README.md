<h1 align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/logo-drip-dark.svg#still">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/logo-drip.svg#still">
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-drip-dark.svg">
    <img src="assets/logo-drip.svg" width="550" alt="Blood Route Kit">
  </picture>
</h1>

<p align="center"><b>Mobile starter kit built with <a href="https://blood-lang.org">Blood</a> and <a href="https://github.com/erkamyaman/blood-native">Blood Native</a> (real native iOS and Android views inside Expo).</b></p>

<div align="center">

[![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-C4122F?style=flat&labelColor=16090C)](https://blood-lang.org)
[![blood-native 0.2.2](https://img.shields.io/badge/blood--native-0.2.2-C4122F?style=flat&labelColor=16090C)](https://github.com/erkamyaman/blood-native)
[![Expo SDK 58](https://img.shields.io/badge/Expo_SDK-58-C4122F?style=flat&labelColor=16090C)](https://docs.expo.dev)
[![Platforms](https://img.shields.io/badge/platforms-iOS%2C%20Android%20%26%20Web-C4122F?style=flat&labelColor=16090C)](#run-ios-android--web)
[![Live Preview](https://img.shields.io/badge/preview-live-C4122F?style=flat&labelColor=16090C)](https://blood-route-kit.netlify.app/)
[![License](https://img.shields.io/badge/license-MIT-C4122F?style=flat&labelColor=16090C)](LICENSE)

</div>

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

All app components are organized by category under `src/components/`, styled with `src/theme.blood` and `src/tone.blood`, and tested in co-located `*_tests.blood` suites. The Profile screen lets you choose **Blood**, **Blue**, or **Purple**, independently from **Light**, **Dark**, or **System** appearance. All three palettes resolve through the shared `Theme` in `src/theme.blood`; the blue source tokens in `src/theme_blue.blood` match `expo-pulse-kit/src/theme/blue-theme.ts`. You can try the components interactively on the **Explore** tab (`src/screens/explore.blood`):

- **Controls (`controls/`):** `button` (`Filled`, `Tonal`, `Outlined`, `Text`, loading & disabled states), `icon_button`, `checkbox`, `chip` / `chips`, `radio`, `search`, `select` / `select_sheet`, `stepper`, `switch` (native on iOS/Web, animated fallback on Android), and `text_field` / `text_field_password` (floating label, hint, error state, password toggle).
- **Feedback (`feedback/`):** `banner`, `empty_state`, `progress_bar` (borderless capsule bar), `skeleton` (`skeletons`, `skeleton_text`), and `toast` (floating contrast overlay).
- **Layout (`layout/`):** `accordion`, `bottom_sheet` (native iOS/Android sheet and web overlay with scrim, border, grabber, and close icon), `card` (`card_button`, `card_header`, `card_footer`), `dialog`, `divider`, `item` / `item_switch` / `item_value` / `item_text`, `tab_bar` (Android/Web fallback alongside native iOS `v.tabs`), and `tabs`.
- **Display (`display/`):** `avatar` (initials, icon, or image), `badge` / `badge_count`, and `icon` (45 typed 24×24 Lucide vector SVG icons with zero extra dependencies).
- **Features (`features/`):** `blood_animation` (interactive simulation on **Explore**) and `counter`.

## Rubro UI

For reference and comparison, `src/ui/` (`app.rubro`) also keeps an untouched 1:1 copy of components and `theme` from **[Rubro](https://github.com/caionunespn/rubro)**.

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

## License

This project is licensed under the [MIT License](LICENSE).
