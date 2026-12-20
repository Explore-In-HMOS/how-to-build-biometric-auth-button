# BiometricAuthButton (how-to-build-biometric-auth-button)

HarmonyOS smart watch codelab: a reusable biometric "auth button" guarding a health data viewer. The `UserAuthIcon` component in this repo (a custom ArkUI component, not the system `UserAuthIcon`) probes face, then fingerprint availability with `userAuth.getAvailableStatus`, draws a matching face, fingerprint or PIN glyph, and on tap starts the system authentication widget with `userAuth.getUserAuthInstance` (chosen type plus PIN). Success reveals mock blood pressure, medication and emergency contact panels; failure shows a retry hint; the view re-locks after 15 s without touch or when the page is hidden. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | User Authentication (`@ohos.userIAM.userAuth`: `getAvailableStatus`, `getUserAuthInstance`, `WidgetParam`), Ability Kit, Performance Analysis Kit (`hilog`) |
| Permissions | `ohos.permission.ACCESS_BIOMETRIC` (`inuse`, reason `permission_access_biometric_reason`) |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Hosts `AuthGateView`; `onPageHide` calls `sessionGuard.forceLock()`, `onPageShow` clears the timer |
| `entry/src/main/ets/components/AuthGateView.ets` | `AuthState` machine: locked/failed shows the icon and hint, unlocked shows `HealthDataView`; icon config (size 48, preference `FACE`, callbacks) |
| `entry/src/main/ets/components/UserAuthIcon.ets` | `AuthIconType`, `UserAuthIconConfig`, availability probe, auth widget start and result mapping (SUCCESS, CANCELED, other = fail), glyph builders |
| `entry/src/main/ets/components/HealthDataView.ets` | Scrollable container of the three panels; every touch resets the inactivity timer |
| `entry/src/main/ets/components/panels/*.ets` | Blood pressure history, medication schedule, emergency contacts panels |
| `entry/src/main/ets/common/SessionGuard.ets` | Singleton `sessionGuard`: 15,000 ms inactivity timer and lock listeners |
| `entry/src/main/ets/common/AuthState.ets` | `LOCKED`, `AUTHENTICATING`, `UNLOCKED`, `FAILED` |
| `entry/src/main/ets/model/HealthData.ets` | Data interfaces and mock data (no backend) |

## Before it runs

- The device or emulator needs a lock screen PIN, and face or fingerprint enrolled to see those glyphs; otherwise the icon falls back to PIN.
- `AUTH_CHALLENGE` in `UserAuthIcon.ets` is a fixed byte array. It is fine for a demo; a real app should use a random challenge per request and verify the returned token.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles of how-to repos use "How To ..." with every word capitalized.
- Never show health data before `onSuccess`; re-lock paths go through `sessionGuard`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
