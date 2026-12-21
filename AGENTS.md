# Snake

HarmonyOS smart watch snake game drawn with the ArkUI `Canvas` component. An 11 x 11 grid sits in the square inscribed in the round screen; the player steers with a swipe on the board or by tapping the four arrow areas around it, and a tap on the game-over overlay restarts the game. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`display`, `window`), Ability Kit, Performance Analysis Kit |
| Permissions | None |
| Supported devices | Huawei Watch 5 (README) |
| Tests | `entry/src/test` and `entry/src/ohosTest` hold only the DevEco template case |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Single page: game state, `setTimeout` loop, canvas, swipe gesture, overlay |
| `entry/src/main/ets/lib/Game.ets` | Pure game rules: `createGame`, `moveSnake`, `changeDirection`, food placement, collisions |
| `entry/src/main/ets/lib/SnakeRenderer.ets` | Draws grid, food and snake on the canvas context |
| `entry/src/main/ets/lib/Constants.ets` | `GAME_CONFIG`: grid and cell size computed from the primary display width |
| `entry/src/main/ets/lib/Types.ets` | `Direction`, `Coordinate`, `Corners` |
| `entry/src/main/ets/components/` | `GameControls` (arrow areas), `DirectionButton`, `GameOver` overlay |
| `entry/src/main/ets/assets/apricot.svg` | Food image, loaded by `ImageBitmap('/assets/apricot.svg')` |

## How the game loop works

- `Index.gameLoop()` draws the state, then schedules one `moveSnake` after `gameSpeed` (300 ms). The timer id is in `gameTimer`; clear it before starting a new loop.
- `GameState` is replaced, never mutated: every function in `Game.ets` returns a new object. Keep it free of UI code.
- The head is the last element of `snake`, the tail is the first. Score is `snake.length - 1`.
- `changeDirection` rejects the direct opposite of the current direction only; it does not queue turns within one tick.
- `dateRnd()` is a time-based stand-in for a random number: two calls in the same millisecond return the same value.
- `SnakeRenderer` works in canvas coordinates from 0 to `SQUARE_SIZE`; `CANVAS_OFFSET` only positions the canvas on the page.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync (`ohpm install`).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Put rules in `lib/Game.ets`, drawing in `lib/SnakeRenderer.ets`; the page only wires them.
- Derive sizes from `GAME_CONFIG`, do not hard-code pixels.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
