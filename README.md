<p align="center">
  <img src="assets/splash-icon.png" alt="Blood Route Kit" width="120" />
</p>

# Blood Route Kit

Mobile starter kit built with [Blood](https://blood-lang.org) and [Blood Native](https://github.com/erkamyaman/blood-native) (real native iOS and Android views inside Expo).

Repository: [https://github.com/carlosxfelipe/blood-route-kit](https://github.com/carlosxfelipe/blood-route-kit)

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

Run the headless native test suite (`src/*_tests.blood`, no phone or simulator needed):

```sh
npm test
```

Run Blood type and ownership checks:

```sh
blood check
```

## Build Release (iOS & Android)

Expo Go is enough while developing. To compile a standalone release build for device or store distribution:

```sh
npx expo run:ios --configuration Release
npx expo run:android --variant release
```

Update the app name, icons (`assets/`), and `com.example.bloodroutekit` identifiers in `app.json` before publishing.

## Notes

- **Architecture (`src/`):** State, messages, update logic (`on`), and view rendering (`draw`) live in `src/main.blood`, with screens in `src/home.blood` and `src/screens.blood`, bottom navigation in `src/tab_bar.blood`, and reusable UI pieces in `src/components.blood`.
- **Button component (`src/components.blood`):** `button` supports `Filled`, `Tonal`, `Outlined`, and `Text` variants (`ButtonVariant`), `left_icon` / `right_icon`, `disabled`, `loading` (with native `v.spinner`), `full_width`, `height`, and `radius` via `ButtonOptions`, with light/dark mode palettes and press feedback. A live showcase of all variants and states is available on the **Explore** tab (`src/screens.blood`).
- **Agent guide:** See `AGENTS.md` for Blood and Blood Native conventions used in this project.
