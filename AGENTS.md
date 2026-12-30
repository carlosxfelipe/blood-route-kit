# AGENTS.md

This app is written in [Blood](https://blood-lang.org), a young compiled language, and drawn as real iOS and Android views by [Blood Native](https://github.com/erkamyaman/blood-native). It runs inside an Expo app. It is not React: there are no components, no hooks, no JSX and no DOM. All app code lives under `src/`.

Read before a bigger change: the [guide](https://github.com/erkamyaman/blood-native/blob/main/docs/GUIDE.md) for views, screens, requests and tests, and `blood guide` for the language. The library's source is in `.blood-native/native/`, and `blood show native.Style` prints one definition from it.

## Commands

```sh
npm test           # the tests in src/**/*_tests.blood, takes a second or two
blood check        # types and ownership only, even faster
npm start          # Metro, for Expo Go or your own build
npm run web        # the app in a browser on port 4800
```

Run `npm test` after a change. Files in `.blood-native/` and `workspace.blood` are written by the tools, so change `src/` instead.

<!-- blood
@derive(Eq, std.Json)
pub struct Note { id: u64, text: str }

@derive(std.Json)
pub struct State {
    name: str = ""
    adding: bool = false
    notes: Vec<Note> = []
}

@derive(Eq)
pub enum Msg {
    Name(str)
    Save
    Open(u64)
    Loaded(bool, str)
}

const INK: native.Color = native.rgb(0x16090C)

pub fn draw(s: State, mut v: native.View<Msg>) {}
-->

## The four parts

`State` is everything the app remembers, `Msg` everything that can happen, `on` changes the state, and `draw` describes the screen. `draw` runs after every message, and also to find out which message a typed text or an answer makes. So it only reads: no counting, no saving, no work that must happen once.

```blood
pub fn on(mut s: State, move msg: Msg, mut cmds: native.Cmds<Msg>) {
    match move msg {
        .Name(text) => { s.name = move text }
        .Save => {
            s.notes.push(Note { id: cmds.time().to_u64(), text: s.name.trim().clone() })
            s.name = ""
            cmds.save("notes", std.json.encode(s.notes))
            cmds.haptic(.Success)
        }
        .Open(id) => cmds.open_url("https://example.com/$id")
        .Loaded(ok, body) => {
            if !ok { return }
            s.notes = std.json.decode<Vec<Note>>(body) catch { _ => return }
        }
    }
}
```

- **Views have keys.** The first argument is a key, different from its neighbours' keys. In a loop, make it from an id: `"${note.id}"`. A changed key makes a new native view and loses focus and scroll position.
- **Text needs a text view.** `v.text`, `v.lines`, `v.rich` with `v.raw` and `v.span`, and `v.button` draw text. There is nothing like a string child.
- **Requests and timers are declared in `draw`** with `v.fetch`, `v.call`, `v.after` and `v.every`. They stop when they are no longer drawn. Guard them with state, such as `if s.loading { v.fetch(..) }`.
- **A screen is open because it is drawn.** Give every pushed screen `v.on_back(..)`, and let `on` change the state that draws it.
- **Safe edges are yours on a page without a bar:** add `v.env.top` and `v.env.bottom` to the padding.

## Blood, where it surprises

- Names from the library always carry the package name: `native.Style`, `native.View<Msg>`, `native.rgb(..)`. There are no imports. Files in `src/` share the namespace `app` and see each other.
- Floats need a point: `font_size: 17.0`. Convert with `.to_f32()`, `.to_u64()`, `.to_i64()`.
- Struct updates put the base last: `native.Style { color: INK, ..TITLE }`.
- Text goes into text with `"$name"` and `"${s.notes.len()}"`. A slice is `text[0..5]`, and `.clone()` makes it yours.
- A closure is `{ v => .. }`. One that is given an owned value says so: `{ move text => .Name(move text) }`.
- `move` hands a value over, `mut` lets a function change it, and both are written at the parameter and at `match move msg`.
- `let` values can change. There is no `let mut`.
- A function that draws takes `mut v: native.View<Msg>` and is called with `mut v`.
- Helpers for one file are `priv fn`. A method is `priv fn State.total(s: State) -> u64`.

```blood
const TITLE: native.Style = native.Style { font_size: 28.0, line_height: 34.0, weight: .Bold }

priv fn State.total(s: State) -> u64 { s.notes.len() }

priv fn list(s: State, mut v: native.View<Msg>) {
    let ink = if v.env.dark { native.WHITE } else { INK }
    v.text("total", "${s.total()} notes", native.Style { color: ink, ..TITLE })
    for note in s.notes {
        v.row("${note.id}", native.Style { padding_y: 12.0, press_opacity: 0.5 }) { v =>
            v.on_press(.Open(note.id))
            v.text("text", note.text, native.Style { font_size: 17.0, color: ink })
        }
    }
}

priv fn page(s: State, mut v: native.View<Msg>) {
    v.col("page", native.Style { flex: 1.0, padding: 20.0 }) { v => list(s, mut v) }
}
```

## Style

Flexbox as in React Native: numbers are points, and a view is a column unless it is a `v.row`. Style is a value, so share it as a `const`. `v.env.dark` is dark mode, and `v.ink()` and `v.paper()` are the text and page colors you get when you set none. `press_opacity`, `press_scale` and `press_background` show a press (`blood-native` Web does not expose `:hover` hooks). Long lists are `v.list`, whose rows share one height.

## Tests

A test opens the app, uses it by path, and looks at it. Write one with each change.

```blood
test "the total counts notes" {
    let s = State { notes: [Note { id: 1, text: "milk" }] }
    assert s.total() == 1
}
```

`native.Test.open<State, Msg>(State {}, draw, on)` gives a phone you can `tap("page/save")`, `type_text(path, "milk")`, `wait(300.0)` and `reply("http", 200, body)`. Then read `t.text(path)`, `t.has(path)` and `t.app.state`. `t.sketch()` is the whole view tree as text: `assert t.sketch() == ""` fails and prints it.

## Rubro UI

- **Keep `src/ui/` 1:1 with the Rubro CLI:** The 25 files in `src/ui/` (`namespace app.rubro`) are copied and compared by `npx rubro add` / `npx rubro diff`, which expect `src/ui/`. Do not move them out of `src/ui/` or edit them casually; keep app components in `src/components/` instead, and verify parity with `npx rubro diff`.
- **Dark/light theme sync:** Rubro components read `rubro.theme(v.env.dark)` directly, and `draw` in `src/main.blood` sets `v.env.dark = dark` (from `dark_of(s, v)`) so the Profile **Appearance** selector (`Light`, `Dark`, `System`) overrides `v.env.dark`. Because `.Sheet` / `.Modal` screens restore `v.env = v.phone` on iOS/Web, overlays such as `bottom_sheet`, `select_sheet`, and `dialog` also re-apply `v.env.dark = dark` inside their body.
- **Overlay placement (`rubro.toast` and `rubro.sheet`):** Draw `rubro.toast` last inside `v.screen`, outside any `v.scroll` / `v.scroll_with`. Draw `rubro.sheet` inside `v.stack`, after the `v.screen` it covers, and clear open overlay state when closing the parent screen.
- **Skeletons in tests (`rubro.skeleton`):** `rubro.skeleton` uses an undamped pulsing spring (`damping: 0.0`). Never call `t.settle()` while skeletons are mounted; use `t.wait(...)`, `t.frame()`, or toggle skeletons off before settling.
- **Generic `<Msg>` helpers with `rubro.card_header` and `rubro.theme`:** Compute `let t = rubro.theme(v.env.dark)` inside the scope/closure that uses it instead of capturing `t` across nested closures, and wrap `rubro.card_header` in a child container (`v.col("header_wrap", native.Style {}) { h => ... }`) if followed by another `mut v` call in a generic helper.

## App Architecture

- **Source layout (`src/`):** App state/loop in `src/main.blood`, theme and semantic tone tokens in `src/theme.blood` and `src/tone.blood`, screens in `src/screens/`, app components in `src/components/`, and co-located tests in `*_tests.blood`.
- **Navigation & controls:** Native `v.tabs` (`UITabBarController` + SF Symbols) on iOS and custom `tab_bar` fallback on Android/Web; **Explore** pushes `detail_screen` (`src/screens/detail.blood`) inside `v.stack` as a minimal route template. `ThemeMode` drives app colors and `v.status_bar`; `switch` uses native `v.switch` on iOS/Web and an animated fallback on Android.
- **Inputs vs. containers (borders & surfaces):** Interactive input/picker fields (`text_field`, `search`, `select`) always use a `1.0` border (`ink.fade(0.18)`, `1.5` in `BLOOD`/`BLOOD_BRIGHT` on focus or `error_for` on error) to mark editable/tappable targets. Layout containers (`card`) stay borderless by default (`bordered: false`), separating from `paper_for(dark)` via `surface_low_for(dark)` to avoid visual clutter on card-heavy screens (`bordered: true` uses `ink.fade(0.10)` when explicitly needed).
- **Icons & feedback:** Vector 24×24 SVG icons via `src/components/display/icon.blood` (`react-native-svg` / `<svg>`); tactile feedback via `cmds.haptic(...)` (`expo-haptics`).
