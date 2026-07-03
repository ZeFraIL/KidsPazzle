# 📱 Android App Documentation — KidsPazzle

---

## 🧾 General Information

**Project name:** KidsPazzle
**Author(s):** Zeev Fraiman
**Language:** Java
**IDE:** Android Studio
**Android version (minSdk / targetSdk / compileSdk):** minSdk 26 / targetSdk 33 / compileSdk 33
**Package (namespace):** `zeev.fraiman.kidspazzle`

---

## 🎯 Project Goal

- **Problem solved:** the app is a simple children's puzzle game — an image of a cat is split into 9 pieces, which the player must reassemble in the correct order by matching shuffled tiles to answer cells.
- **Why it matters:** this type of game develops attention, memory, and logical thinking in young children through play.
- **Target audience:** preschool and early elementary school children, as well as developers learning the basics of Android UI and event handling.

---

## 📌 Application Requirements

### Functional requirements
- On launch, the app shuffles 9 image fragments and displays them in the top 3×3 grid.
- The user taps an empty answer cell (bottom grid), then taps a fragment from the top grid; if the fragment matches the selected cell, it is displayed there.
- The game logic is based on directly matching array indices to the original image order.

### Non-functional requirements
- **Performance:** the app works with a small, fixed set of images (9 items), so the load is minimal.
- **Usability:** the interface consists of two `GridLayout` grids, intuitive even for small children.
- **Reliability:** there is no state persistence between app launches (progress is not saved).

---

## 🧠 Overall Architecture

**Chosen approach:** no explicit architectural pattern is used — all logic resides in a single `MainActivity` class implementing `View.OnClickListener`.

**Why this approach:** the project is a minimal educational prototype focused on demonstrating basic work with `View`, `GridLayout`, `ImageButton`, and click handlers, rather than building a scalable architecture.

**Main system components:**
- `MainActivity` — the app's only component; responsible for building the UI, shuffling images, and handling clicks.
- `activity_main.xml` — layout containing two `GridLayout`s (question grid and answer grid).
- `drawable` resources — 9 image fragments (`image_part_001`…`image_part_009`) plus helper images (`little_cat`, `catty`).

---

## 🧩 UML Diagram (required)

```
[MainActivity] --implements--> [View.OnClickListener]
[MainActivity] --creates--> [ImageButton] (GL_1: shuffled fragments)
[MainActivity] --creates--> [ImageButton] (GL_2: answer cells)
[MainActivity] --uses--> [ArrayList<Integer> alPics]  (shuffled order)
[MainActivity] --uses--> [ArrayList<Integer> alHelp]  (reverse mapping)
```

**Explanation:** the project has no layer separation (Presentation / Domain / Data) — all logic is concentrated in `MainActivity`. This makes the code easy to follow for a beginner, but it does not scale well if new levels or progress-saving are added.

---

## 🧩 Detailed Class Description

### 📌 Class: MainActivity

**Role:** the app's single entry point and single screen.

**Responsibility:**
- Initializing the array of image references (`pics`).
- Shuffling the index order via `Collections.shuffle(alPics)`.
- Dynamically creating `ImageButton` views for both grids (`GL_1`, `GL_2`) in code rather than in XML.
- Handling user clicks and matching the selected fragment to an answer cell.

**Main methods:**
- `onCreate()` — initializes data, shuffles images, dynamically creates buttons, and adds them to the `GridLayout`s.
- `onClick(View v)` — determines whether the click was on an answer cell (`id < 9`) or a fragment from the top grid (`id ≥ 100`); when the indices match, fills the answer cell with the correct image.

**Interaction with other classes:** the class works directly with Android system components (`GridLayout`, `ImageButton`, `ImageView`) without a Repository, ViewModel, or separate data layer.

---

## 🔄 Application Flow (Scenario)

1. The app launches → `onCreate()` shuffles the array of image indices.
2. The top grid (`GL_1`) is filled with 9 fragments in random order.
3. The bottom grid (`GL_2`) is filled with 9 identical placeholder images (`little_cat`).
4. The user taps an answer cell → its id is stored in `id2`.
5. The user taps a fragment from the top grid → if the fragment's index matches the previously selected cell, that cell is updated with the correct image.

---

## 🎨 UI/UX Analysis

- **Why the interface is designed this way:** a vertical `LinearLayout` with two 3×3 `GridLayout`s creates a clear "question — answer" separation that a child can understand without explanation.
- **Principles applied:**
  - *Simplicity* — minimal screen elements, no menus or settings.
  - *Logical structure* — a visual divider (red bar) between the grids.
  - *Accessibility* — large image buttons that are easy for children to tap.
- **What could be improved:**
  - Add visual feedback for incorrect matches (e.g., vibration or animation).
  - Highlight the currently selected answer cell.
  - Add a "win" screen when the puzzle is completed.

---

## ⚙️ Threading

- The app **does not use** `Thread`, `Handler`, `Executor`, or Coroutines — all logic runs synchronously on the main thread.
- **Why this approach:** the operations (shuffling a 9-element array, setting image resources) take milliseconds and don't require background execution.
- **ANR/memory leak risk:** minimal at the current data scale; however, loading images from the network or a database in the future would require moving that work off the main thread (e.g., via `Executor` or Coroutines).

---

## 💾 Data Handling

- **Where data is stored:** no data is persisted — all images are bundled as `drawable` resources (`R.drawable.image_part_00X`); state exists only in memory (`ArrayList`) for the session's duration.
- **Why this approach:** for an educational prototype with one fixed puzzle, a database or file storage would be overkill.
- **Correctness:** the mapping between the shuffled index (`alPics`) and the answer-grid position (`alHelp`) is computed once at launch and does not change during the session.

---

## 🌐 Networking

The app makes no network requests — all resources are local; network error handling and offline mode are not applicable.

---

## 🔐 Security (basic level)

The app does not handle sensitive user data (no login, no personal data, no network access), so no additional security measures are required.

---

## 🧪 Testing

- **Unit tests:** only the boilerplate `ExampleUnitTest` (checking `2 + 2 = 4`) is present, unrelated to the app's actual logic.
- **UI tests:** only the boilerplate `ExampleInstrumentedTest`, which checks the package name.
- **Conclusion:** there is no real test coverage for the game logic (shuffling, fragment matching) — this is an area for future improvement.

---

## 🐞 Error Handling

No explicit error handling is implemented (debug `Toast` messages are commented out in the code). The app relies on the correctness of its internal array-index logic.

---

## ⚡ Performance

- No specific optimizations are applied, and none are needed at this data scale (9 images).
- **Potential bottleneck:** images are stored as plain `.jpg` files in `drawable` without density-specific variants (`mdpi`/`hdpi`/etc.), which could affect memory usage if higher-resolution images were used.

---

## 🚀 Extension Possibilities

- Add multiple difficulty levels (different images, different fragment counts — 4, 9, 16).
- Save progress and high scores (e.g., via `SharedPreferences` or Room).
- Migrate to an MVVM architecture with a dedicated `GameViewModel` and `GameRepository` for managing game state.
- Add sound effects and animations for correct/incorrect matches.
- Localize the interface (currently `strings.xml` only contains the app name).

---

## 📊 Project Self-Assessment

| Criterion       | Score (1–10) |
|------------------|:------------:|
| Architecture     | 3/10 — all logic in one class, no layer separation |
| Code quality     | 5/10 — functional, but with "magic numbers" and no comments |
| UI/UX            | 6/10 — simple and clear for the target audience (children) |
| Reliability      | 4/10 — no error handling or state persistence |
| **Overall level**| **4.5/10** — a working, basic-level educational prototype |

---

## 🏁 Conclusion

- **What worked out best:** the core puzzle mechanic — dynamic button creation, shuffling, and image matching by index — was implemented successfully.
- **What was challenging:** synchronizing indices between the shuffled fragment order and the answer-cell positions (the `alPics`/`alHelp` arrays).
- **Skills developed:** working with `GridLayout`, dynamically creating Views in code, handling click events, and using `ArrayList` with `Collections.shuffle`.

---

## 📎 Appendices

- **Repository:** [github.com/ZeFraIL/KidsPazzle](https://github.com/ZeFraIL/KidsPazzle)
- Screenshots and diagrams — recommended to be added to a `/docs/images` folder in the repository.
