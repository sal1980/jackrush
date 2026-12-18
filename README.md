# Jack Rush

A 2D side-scrolling runner for iPhone, written in **Swift** with **SpriteKit** and **Metal**.
Jack runs through five historical worlds, jumps over enemies, collects coins and unlocks new heroes.
The project is a complete, shipped-style game: 120 levels, a coin economy with in-app purchases,
ads, local notifications and a set of Python/Swift tools that generate levels, art and music.

<p align="center">
  <img src="docs/screenshots/menu.png" width="200" alt="Main menu">
  <img src="docs/screenshots/levels.png" width="200" alt="Level selection">
  <img src="docs/screenshots/gameplay.png" width="200" alt="Gameplay">
  <img src="docs/screenshots/shop.png" width="200" alt="Shop">
</p>

## Screenshots

| Screen | Image |
|---|---|
| Main menu | ![Main menu](docs/screenshots/menu.png) |
| Level selection (stars, super coins, world swipe) | ![Levels](docs/screenshots/levels.png) |
| Dino Valley gameplay | ![Dino Valley](docs/screenshots/world1-dino.png) |
| Pharaoh Sands gameplay | ![Pharaoh Sands](docs/screenshots/world2-egypt.png) |
| Olympus Isles gameplay | ![Olympus Isles](docs/screenshots/world3-greece.png) |
| Imperial Rome gameplay | ![Imperial Rome](docs/screenshots/world4-rome.png) |
| Babylon Gardens gameplay | ![Babylon Gardens](docs/screenshots/world5-babylon.png) |
| Shop (boosts and coin packs) | ![Shop](docs/screenshots/shop.png) |
| Hero selection | ![Heroes](docs/screenshots/characters.png) |

## Gameplay

- **One-tap controls**: tap to jump, tap again in the air for a second, lower jump. Tapping near the ground triggers a small dust puff and a haptic tick.
- **Walls** stop the world: Jack keeps running in place until he jumps over them.
- **Coins**: every level has 100 coins and 3 *super coins*. Stars are awarded by coins collected (1 star at 30, 2 at 60, 3 at 100).
- **Super coins** are saved only when the level is completed; collecting them again pays a smaller reward. Per-world milestones pay bonuses.
- **Worlds unlock with stars** (0 / 54 / 108 / 162 / 216).
- **Boosts** bought with coins and switched on before a level: invincibility, shield, coin magnet, double coins.
- **Seven heroes**, two free and five unlockable with coins.

### Worlds

| # | World | Theme | Entry/exit style |
|---|---|---|---|
| 1 | Dino Valley | Prehistoric | Light beam and swirling portal |
| 2 | Pharaoh Sands | Ancient Egypt | Temple gates and doors |
| 3 | Olympus Isles | Ancient Greece | Columns Jack materialises through |
| 4 | Imperial Rome | Roman Empire | Temples as gates |
| 5 | Babylon Gardens | Mesopotamia | Ziggurat and gardens |

Each world has 24 levels, its own tile set, enemies, props, parallax backdrop and its own music.

## Architecture

```
Jack Rush
├── Template/           App entry: AppDelegate, SceneDelegate, GameConstants (WorldConfig, physics categories, z-positions)
├── Controller/         GameViewController: hosts the SKView and implements SceneManagerDelegate
├── Scenes/             SplashScene, MenuScene, LevelScene, GameScene, ShopScene, CharacterScene
├── Custom Classes/     Player, HUD, popups, buttons, wall/ground nodes, SoundPlayer/MusicPlayer, InfoView
├── Layers/             Layer, RepeatingLayer (parallax)
├── Protocols/          SceneManagerDelegate, HUDDelegate, PopupButtonHandlerDelegate
├── Helper Files/       ScoreManager, WalletManager, StoreManager, CharacterStore, AdManager,
│                       NotificationManager, PhysicsHelper, ParticleHelper, EgyptLevelGenerator
├── Metal/              MetalEffectView + Shaders.metal (procedural backdrops and overlays)
├── Scene Editor Files/ Levels/World_1…World_5 (.sks), TileSet.sks
├── Particle Emitters/  Enemy and effect animations (.sks)
├── Products.storekit   StoreKit configuration for local testing
└── Tools/              Python and Swift generators (levels, art, music)
```

### Layers

```
┌────────────────────────────── UI / Scenes ──────────────────────────────┐
│ Splash → Menu → LevelScene → GameScene        ShopScene   CharacterScene │
└───────────────▲───────────────────────────────────────────────▲──────────┘
                │ SceneManagerDelegate (navigation, ads, info)  │
        GameViewController ─────────────────────────────────────┘
                │
┌───────────────┴────────────────── Domain ───────────────────────────────┐
│ WorldConfig (data-driven worlds)   ScoreManager   WalletManager          │
│ CharacterStore                     PowerupKind                           │
└───────────────┬──────────────────────────────────────────────────────────┘
                │
┌───────────────┴──────────────── Services ───────────────────────────────┐
│ StoreManager (StoreKit 2)  AdManager (AdMob + UMP + ATT)                 │
│ NotificationManager        SoundPlayer / MusicPlayer                     │
└──────────────────────────────────────────────────────────────────────────┘
```

### Key design decisions

- **Scene navigation through a delegate.** Scenes never create other scenes. They call `SceneManagerDelegate` (`presentLevelScene`, `presentGameScene`, `presentShopScene`…), implemented by `GameViewController`. Scenes stay decoupled and easy to reason about.
- **Data-driven worlds.** `WorldConfig` (in `GameConstants.swift`) holds everything that varies per world: name, level count, background, music, entry/exit style, unlock threshold. Adding a world is mostly adding data and assets, not new code paths.
- **Levels as `.sks` scene files.** Terrain, coins, enemies and props are authored in the SpriteKit scene editor. `GameScene` loads the tile map, then applies behaviour at load time (enemy walk actions, coins, physics bodies).
- **Bitmask physics.** `PhysicsCategories` (player, ground, finish, collectible, enemy, frame, ceiling, wall) drives collisions and contact callbacks, wrapped by `PhysicsHelper`.
- **Metal backdrops.** `MetalEffectView` and `Shaders.metal` render procedural parallax backdrops and screen overlays per world, instead of shipping large pre-rendered images.
- **Small persistent stores.** `WalletManager`, `ScoreManager` and `CharacterStore` wrap `UserDefaults`. `CharacterStore` posts a notification when the chosen hero changes, so UI updates without tight coupling.
- **StoreKit 2.** `StoreManager` loads consumable coin packs, verifies transactions and credits the wallet. `Products.storekit` allows local testing without App Store Connect.
- **Monetisation with consent.** `AdManager` shows an AdMob interstitial after a level, handles consent (UMP) and tracking authorization (ATT), always uses Google's test unit in `DEBUG`, and supports a "remove ads" offer.
- **Re-engagement.** `NotificationManager` schedules a series of local "come back" notifications with rotating messages.
- **Debug conveniences behind `#if DEBUG`.** For example, the wallet is topped up on every debug launch.

## What this project demonstrates

- **Game architecture with SpriteKit**: scene flow, a state machine for the player (`PlayerState`), HUD and popups as reusable nodes, parallax layers, particle effects and texture atlas animations.
- **Custom physics and game feel**: variable jump heights, double jump, wall blocking, haptics, particle feedback.
- **Metal integration**: custom vertex/fragment shaders drawn in an `MTKView` alongside SpriteKit.
- **Production concerns**: StoreKit 2 in-app purchases, AdMob with consent and tracking prompts, local notifications, app icon and launch screen.
- **Persistence and game economy design**: wallet, stars, super-coin milestones, boosts, unlockable heroes, with each reward paid only once.
- **Procedural content pipeline**: 120 levels produced by generators and checked by a jump-simulation validator, so every level is guaranteed to be completable.
- **Tooling mindset**: art, UI buttons, backdrops and synthesised music are produced by scripts that live in the repo.
- **Rendering pitfalls solved the hard way**: undrawn textures showing as white squares, `SKSpriteNode.size` including node scale, and invalid keyed archives in `.sks` files.
- **Hands-on testing on a real device**: all five worlds were played through on an iPhone.

## Tooling

Everything under `Tools/` is outside the app target.

| Folder | Purpose |
|---|---|
| `LevelGenerators` | Level builders for the worlds, a jump-simulation `playable` checker and `audit.py`, which verifies every level has 100 coins, 3 super coins and 1 power-up and can be completed. See its own README. |
| `BackgroundGenerator` | World backdrops |
| `ButtonGenerator` | Buttons, coin and popup art |
| `Characters` | Hero sprite sheets |
| `SpriteSwap` | Re-skinning enemy sprites per world |
| `MusicGenerator` | `make_music.py`: pure-Python synthesised tracks, converted to `.m4a` with `afconvert` and loudness-matched |

## Requirements

- Xcode 16 or later
- iOS 16.0+ (iPhone)
- Swift Package Manager dependencies, resolved automatically:
  - `GoogleMobileAds`
  - `GoogleUserMessagingPlatform`

## Build and run

1. Open `JackRush.xcodeproj` in Xcode.
2. Select the `JackRush` scheme and an iPhone simulator or device.
3. To see store prices locally, choose `Products.storekit` under *Scheme → Run → Options → StoreKit Configuration*.
4. Press **Run**.

Debug builds use Google's test ad unit and start with a full wallet, so you can try the shop and heroes straight away.

## Tests

`JackRushTests` and `JackRushUITests` contain the Xcode test targets (Swift Testing and XCUIAutomation). Level correctness is covered by `Tools/LevelGenerators/audit.py`.

## Credits

Game design, code and tooling by Salvatore Tumminia. Third-party art packs are used for some enemies and props; check their individual licences before redistributing the assets.
