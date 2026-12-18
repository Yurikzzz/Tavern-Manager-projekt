# Tavern Manager

A 2D pixel-art tavern management game built in **Unity 6**, where you restore a struggling medieval tavern under a strict deadline from City Hall. Clean guest rooms, prepare and serve dishes before customers lose patience, rent rooms to travelers, and reinvest your earnings into tavern upgrades.

> **School Project** — Created by **Jakub Hess (3ITA)**

![Unity](https://img.shields.io/badge/Unity-6000.0.57f1-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/Language-C%23-239120?logo=csharp&logoColor=white)
![URP 2D](https://img.shields.io/badge/Render%20Pipeline-URP%202D-blueviolet)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)

---

<!-- Optional: Add gameplay screenshots or a short GIF here
## Screenshots
![Tavern Main Hall](docs/screenshot-tavern.png)
-->

## Premise & Objective

Your establishment has failed to meet city standards. On Day 1, you receive an official notice from **City Hall** placing your tavern on a **14-day probation period**:

- **Goal:** Reach **2,000 Popularity** within **14 days** to have your license reinstated and continue running your tavern.
- **Failure:** Falling short at the end of the probation period results in forfeiting ownership of the tavern.

---

## Key Features

### Three-Phase Day Cycle
Each day is split into three distinct phases with dynamic background transitions and 2D lighting:
1. **Morning** — Prepare for the day by cleaning guest rooms (making beds and clearing trash/dust) and purchasing upgrades from the shop. Interact with the tavern door when ready to open.
2. **Afternoon** — The tavern opens for a timed service shift (or until you close early). Take orders, cook and serve dishes at the bar, and check in overnight guests. Higher Popularity brings customers in faster.
3. **Night** — Dining guests depart and lighting shifts to night. Sleep in your bed to collect nightly room rent, view your **Day Summary** (customers served/lost, coins, and popularity earned), and automatically save progress.

### Food Service & Customer Patience
- **8 Dishes:** *Apple Pie*, *Bread & Jam*, *Egg Salad*, *Omelette*, *Pancakes*, *Roasted Chicken*, *Sandwich*, and *Steak*.
- **Bar Order Workflow:** Select an active customer order in the Bar UI, prepare the matching dish, and deliver it to the highlighted table.
- **Patience System:** Seated customers have a draining patience bar. Serving the right dish rewards Coins and Popularity (boosted by upgrades); serving the wrong dish halves rewards; letting patience run out costs Popularity.
- **Randomized Guests:** Customers and overnight travelers spawn with 6 animated character variants.

### Room Maintenance & Rentals
- Manage **3 rentable guest rooms** connected via fade-transition doors and room-aware pixel-perfect camera framing (`640×360` wide rooms / `480×270` small rooms).
- Rooms accumulate messes overnight; fully cleaned rooms display a checkmark indicator on the door and grant bonus Popularity when rented (`+25` Coins and `+10` Popularity if clean, vs. `+5` if messy).

### Upgrades & Visual Progression
Spend Coins in the in-game **Upgrade Shop** to visually transform the tavern while permanently boosting your stats:

| Upgrade | Cost | Coin Bonus / Dish | Popularity Bonus / Dish | Patience Drain Reduction |
| :--- | :---: | :---: | :---: | :---: |
| **Sword** | 150 | +3 | +1 | — |
| **Mission Board** | 300 | +6 | +3 | — |
| **Better Tables** | 300 | — | +3 | +0.1 |
| **Chair Cushions** | 350 | +3 | +1 | +0.2 |
| **Chandelier** | 400 | +7 | +4 | — |
| **Better Bar** | 550 | +5 | +2 | +0.3 |

### Onboarding, Audio & Persistence
- **Interactive Day 1 Tutorial** guiding you through cleaning rooms, opening the tavern, preparing an order, and serving your first customer.
- **In-Game Guide (`U`)** covering controls, orders, rooms, upgrades, popularity, day cycle, and customer patience.
- **JSON Save System** storing Coins, Popularity, Day number, purchased upgrades, and tutorial state in `Application.persistentDataPath/savefile.json`.
- **Atmosphere & Audio:** 2D URP lighting with flickering, desynchronized torches, shuffled background music playlist, interactive SFX, and volume sliders.

---

## Controls

| Key | Action |
| :--- | :--- |
| `A` / `D` or `←` / `→` | Move left / right |
| `Left Shift` / `Right Shift` | Run |
| `E` | Interact (doors, bar, customers, rental guests, cleaning tasks, bed) |
| `Q` | Drop carried dish |
| `B` | Toggle Upgrade Shop |
| `U` | Toggle In-Game Guide |
| `Esc` | Pause Menu |

---

## Tech Stack

- **Engine:** Unity 6 (`6000.0.57f1`)
- **Language:** C#
- **Rendering:** Universal Render Pipeline (URP 2D `17.0.4`), `Light2D`, `PixelPerfectCamera`
- **UI:** Unity UI (`uGUI`) & TextMesh Pro
- **Data & Architecture:** ScriptableObjects for dishes (`Dish`) and upgrades (`UpgradeData`), event-driven managers, JSON save persistence

---

## Project Structure

```text
Tavern-Manager-projekt/
├── Assets/
│   ├── Fonts/                  # Custom pixel/fantasy TMP font assets
│   ├── Prefabs/                # NPCs, tables, torches, UI buttons & panels
│   ├── Scenes/
│   │   ├── MainMenu.unity      # Title screen, Continue / New Game / Quit
│   │   └── SampleScene.unity   # Main tavern gameplay scene
│   ├── Scripts/
│   │   ├── CameraControls/     # Pixel-perfect room camera switching & bounds
│   │   ├── InteractionSystem/  # Proximity interaction, bar, bed, doors
│   │   ├── LightStuff/         # Day/night 2D lighting & torch flicker
│   │   ├── LoseWin/            # 14-day City Hall evaluation & stamp sequence
│   │   ├── Menu/               # Main menu confirmation & pause/time stack
│   │   ├── Misc/               # Story intro letter controller
│   │   ├── NPCs/               # Customer AI, spawners, patience, rental guests
│   │   ├── OrderSystem/        # Dish ScriptableObjects, orders, player carrying
│   │   ├── ProgressSystem/     # Coins, Popularity & daily summary tracking
│   │   ├── Rooms/              # Room state, cleaning tasks & nightly rentals
│   │   ├── SavingSystem/       # JSON save/load persistence
│   │   ├── TableManagement/    # Table & seat occupancy
│   │   ├── Tutorial/           # Guided Day 1 tutorial state machine
│   │   ├── UIStuff/            # HUD, Bar UI, Guide, Day summary & time bar
│   │   └── Upgrades/           # Shop UI, UpgradeData assets & visual swaps
│   ├── Settings/               # URP 2D renderer, lighting & Windows build profile
│   ├── SoundStuff/             # Shuffled music player, SFX manager & audio clips
│   └── Sprites/                # Dishes, player, 6 NPC skins & tavern art
├── Packages/                   # Unity package manifest & lockfile
└── ProjectSettings/            # Unity project & build settings
```

---

## Getting Started

### Prerequisites
- [Unity Hub](https://unity.com/download)
- **Unity `6000.0.57f1`** (Unity 6) with the **Windows Build Support** module (optional, for building executables)

### Running the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/Yurikzzz/Tavern-Manager-projekt.git
   ```
2. Open **Unity Hub**, click **Add → Add project from disk**, and select the cloned `Tavern-Manager-projekt` folder.
3. Open the project using Unity **`6000.0.57f1`**.
4. In the Project window, open `Assets/Scenes/MainMenu.unity` (or `Assets/Scenes/SampleScene.unity` to jump directly into gameplay).
5. Press **Play** in the Unity Editor.

### Building for Windows
1. Go to **File → Build Profiles** (or **Build Settings**).
2. Ensure `Assets/Scenes/MainMenu.unity` (index `0`) and `Assets/Scenes/SampleScene.unity` (index `1`) are included.
3. Select the Windows build profile and click **Build**.

---

## Credits

- **Development & Design:** Jakub Hess (3ITA)
- **Audio & SFX:** Background music and sound effects sourced from [Epidemic Sound](https://www.epidemicsound.com/)
