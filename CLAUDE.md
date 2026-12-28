# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

汉语拼音 (Hanyu Pinyin): an app for learning pinyin (initials, finals, tones) and practising pinyin typing through 10 drills, with tap-to-hear Mandarin pronunciation. Native Android, Kotlin, Jetpack Compose with Material 3, single `:app` module, Gradle Kotlin DSL with a version catalog. No backend, no network, no permissions: all content is compiled into the app and speech uses the on-device `TextToSpeech` engine. The interface is in Simplified Chinese with a light theme only. The iOS twin is at `/Users/alfredang/projects/tertiary/mobile/iOS/hanyupinyinapp`; data and features mirror it.

## Identity (do not change)

- `applicationId`: `com.tertiaryinfotech.hanyupinyinapp`
- `namespace` (and Kotlin package, `R`, `BuildConfig`): `com.tertiaryinfotech.hanyupinyin`. These differ on purpose: commit `aaa3fec` switched only the `applicationId` to the corporate Play package. Do not "fix" one to match the other.
- Published on the corporate Google Play account only.
- Current version: `versionName` 1.0, `versionCode` 1. minSdk 26, target and compile SDK 36.

## Commands

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
export ANDROID_HOME="$HOME/Library/Android/sdk"

./gradlew :app:assembleDebug     # app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:lintDebug
./gradlew :app:bundleRelease     # signed AAB, needs keystore.properties
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

There are no tests: no `app/src/test` or `app/src/androidTest`, and no test dependencies in `gradle/libs.versions.toml`. There is no `scripts/` folder and no release script; Play uploads are done by hand or with the `android-app-submission` skill in `.claude/skills/`.

## Architecture

Package root `app/src/main/java/com/tertiaryinfotech/hanyupinyin/`:

- `MainActivity` creates one `Speaker`, passes it to `RootScreen`, and shuts it down in `onDestroy`.
- `ui/RootScreen.kt` is the whole navigation layer (no Navigation library). A tab index selects 学习, 练习, 设置, 反馈, 关于. The Learn and Practice tabs each hold a sealed-interface destination (`LearnDestination` in `ui/LearnScreen.kt`, `PracticeDestination` in `RootScreen.kt`); `BackHandler` pops to the tab home.
- `data/PinyinData.kt` is the content source: `initials`, `finals`, `tones`, `characters`, `words`, `sentences`, `paragraphs`, `vWords`. A `PinyinPrompt` carries the text shown, the toned pinyin, the expected `answer` (lowercase, no tone marks, no spaces) and an optional `abbr` (简拼 first-letter shortcut) that is also accepted.
- `data/PracticeCatalog.kt` defines the 10 `PracticeSession`s by combining those lists. Two flags change behaviour: `timed` (seconds, makes it a speed challenge) and `shortcutOnly` (only the `abbr` is accepted). `round(count)` builds a shuffled prompt list.
- `ui/PracticeSessionScreen.kt` runs a session: typing, checking, the countdown for timed sessions, scoring (accuracy and characters per minute) and results.
- `speech/Speaker.kt` wraps `TextToSpeech` and owns the only persisted setting: `voiceGender` in the SharedPreferences file `settings`. It splits the installed offline `zh` voices into a female and a male voice by name, and when only one voice exists it shifts pitch so the two options still sound different.
- `ui/AboutScreen.kt` reads `BuildConfig.VERSION_NAME` and `VERSION_CODE` (`buildConfig = true`; no custom BuildConfig fields). `ui/FeedbackScreen.kt` opens a `wa.me` link. `ui/Theme.kt` holds the `Brand` colour tokens; `ui/Components.kt` holds shared cards.

Config and secrets:

- `keystore.properties` at the repo root (gitignored) with keys `storeFile`, `storePassword`, `keyAlias`, `keyPassword`. `storeFile` is resolved relative to the repo root and points into `keystore/` (gitignored). Release is only signed when `storeFile` is set.
- `local.properties` holds only `sdk.dir`. No flavours. Release has `isMinifyEnabled = false`.
- Versions come from `gradle/libs.versions.toml` (AGP 8.13.0, Kotlin 2.0.21, Compose BOM 2024.10.01). Gradle wrapper 8.14.3.

## Shared template

This repo, `phonicsapp`, `daodejingapp` and `jingangjinapp` (sibling folders) come from the same template: identical `gradle/libs.versions.toml`, the same `app/build.gradle.kts` shape, the `TTS_SERVICE` `<queries>` block, the icon as `@drawable/app_icon`, a tab-index `RootScreen`, and the house Feedback (WhatsApp) and About tabs. `phonicsapp` is the closest relative: same lowercase keystore key names, same `Speaker` and `settings` preferences pattern, same `Components.kt` idea. The two reader apps use `RELEASE_*` keystore key names and a `SpeechManager` instead.

## Gotchas

- Typed input is folded by `String.pinyinPlain()` in `PinyinData.kt` (strips tone marks and any other combining mark, lowercases, removes spaces) and compared with `answer`. That folding turns ü into `u`, not `v`: for ü words the `answer` is written by hand with `v` (see `vWords`, for example 绿 is `lv`). When adding prompts, write `answer` in the typed form and keep `toned` for display.
- `PracticeCatalog.speedChallenge` and `shortcutDrill` look sessions up by their Chinese title. Renaming those two titles breaks the lookups.
- Tab and in-tab state in `RootScreen` use `remember`, not `rememberSaveable`, so they reset on activity recreation.
- Speech is offline only once a Chinese voice is installed on the device. `Speaker.isAvailable(gender)` reports whether a distinct voice exists for that gender; the Settings screen relies on it.
- The manifest `<queries>` entry for `android.intent.action.TTS_SERVICE` is required for the app to see the TTS engine on Android 11 and later.
- Store listing copy is in `play-assets/store-listing.md`; update it and `CHANGELOG.md` with each release.
- `.claude/skills/` is tracked in git. `.claude/skills/mobile-android-design/SKILL.md` may show as modified by another session; leave it unless asked.
