# How To Make Counter Crown

HarmonyOS smart watch codelab for the digital crown. A single page shows an ArkUI `Counter` whose value changes with its own +/- buttons or with the crown: the page's root `Column` is focusable with `defaultFocus(true)` and handles `onDigitalCrown`, sums `event.degree`, and every 10 degrees steps the counter (positive degrees decrement, negative increment), then resets the sum. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Compatible HarmonyOS 5.1.0(18) (`build-profile.json5`; no `targetSdkVersion` set) |
| Kits | ArkUI (`Counter`, `onDigitalCrown`, `CrownEvent`) |
| Permissions | None |
| Dependencies | None (no OHPM packages) |
| Bundle name | `com.hmosdemos.wearable.how_to_make_counter_crown` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Counter, crown handler, `threshold` (10 degrees) and `cumulativeDegree` |

## How the crown input works

- `onDigitalCrown` only reaches a component that has focus; keep `focusable(true)` and `defaultFocus(true)` on the handler's component.
- `event.stopPropagation()` keeps the crown from also scrolling a parent.
- Change the step size with `threshold`; flip the direction by swapping the two branches.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
