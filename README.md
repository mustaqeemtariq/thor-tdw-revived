<p align="center">
  <img src="screenshots/mjolnir.png" width="128" alt="Mjölnir surrounded by lightning">
</p>

<h1 align="center">Thor: The Dark World – Revived</h1>

<p align="center">
  Play Gameloft’s original Android campaign offline on modern ARM64 phones.
</p>

<p align="center">
  <a href="https://github.com/mustaqeemtariq/thor-tdw-revived/releases">Release notes</a>
  · <a href="https://github.com/mustaqeemtariq/thor-tdw-revived/issues">Report a problem</a>
</p>

<p align="center">
  <img src="screenshots/lightning.png" width="49%" alt="Thor calls down lightning on the bridge">
  <img src="screenshots/frost-giants.png" width="49%" alt="Thor and his allies face Frost Giants on the ice">
  <img src="screenshots/nine-realms.png" width="49%" alt="Thor battles an armored giant in a golden hall">
  <img src="screenshots/allies.png" width="49%" alt="Thor leads his allies through forest ruins">
</p>

## What’s included

- Play in landscape at up to 60 FPS.
- Unlock Arenas through the campaign, fight waves offline and track your best score in each world.
- Keep your progress and preferred controls on your phone between sessions.
- Claim free Uru packs in the original shop whenever you need them.
- Buy Arena armor and weapons at their original in-game prices without waiting for a season.

<p align="center">
  <img src="screenshots/armor.png" width="461" alt="A selection of Thor’s armor sets">
</p>

## Install

1. Download **Thor-TDW-Revived.apk** from the [latest release](https://github.com/mustaqeemtariq/thor-tdw-revived/releases/latest).
2. Open the APK on your phone and follow Android’s installation prompts. The APK includes the OBB, so there’s no separate download or folder to manage.
3. Open **Thor The Dark World**. Choose **One-Finger** to tap and move or **Virtual Gamepad** for a joystick. You can switch later in **Options**.

**Updating?** If you’ve already launched the full game (v0.1.2 or newer) and still have its data, install **Thor-TDW-Revived-update.apk** over it. If you’re unsure, install the full APK over your existing copy. Uninstalling the app or clearing its data deletes your progress.

## Graphics and performance

For smoother edges and sharper textures at an angle, long-press the game icon and choose **High graphics**. This requests 4× anti-aliasing and up to 8× anisotropic filtering where supported. Anti-aliasing stays off on detected MediaTek Dimensity and Google Tensor phones for compatibility. Launch the game normally for the default settings.

Version 0.1.23 fixes dark ground tiles in Vanaheim mission 45 and adjusts lighting in the opening Nidavellir mission. It also restores the red brushstroke behind the hit counter on phones that use the lowest graphics profile.

The game targets up to 60 FPS. If combat stutters, try the default settings and [send a report](#reporting-a-problem) right after it happens. Include the graphics setting and whether the slowdown started when more enemies appeared.

## Update notifications

**Notifications are optional.** On Android 13 or later, you can tap **Don’t allow** and keep playing offline. Thor skips update checks while notifications are off and won’t ask again. To enable them later, long-press the game icon, open **App info → Notifications**, turn notifications on, then reopen the game.

With notifications enabled, Thor checks GitHub on first launch and about once a day when you’re online. Android may delay background checks. You’ll get one notification per new stable version. Tap **Download** to open the [latest release](https://github.com/mustaqeemtariq/thor-tdw-revived/releases/latest) and choose an APK. Thor never downloads or installs updates automatically.

## Requirements

- A 64-bit Android phone with ARM64 (`arm64-v8a`) support
- Android 8.0 or newer
- About 3 GB of free space recommended for the download and installation

You can play offline without a PC or a game account.

Tested on Samsung Galaxy S26.

## Reporting a problem

If the game stops, choose **Export report** or **Copy report** in the error dialog. For issues like missing sound or a frozen screen, long-press the game icon and select **Bug report** on launchers that support shortcuts. Do this soon after the problem occurs.

Reports stay on your phone until you share them. They can include device and graphics details, recent in-game touches, game events and error information. Review the report, then [open an issue](https://github.com/mustaqeemtariq/thor-tdw-revived/issues) with the report, your phone model, what you did and what happened. Include the mission or Arena world if relevant.

## Credits

- Thanks to [RedMemories](https://github.com/RedMemories) for the inspiration.
- [Dynarmic](https://github.com/azahar-emu/dynarmic) runs the original 32-bit ARM game code on ARM64 phones.
- Gameloft developed the original game. Thor and related characters belong to Marvel.

This unofficial fan project is independent of Gameloft and Marvel.
