# Thor: The Dark World – Revived

[![Thor raising Mjölnir on the game’s loading screen](screenshots/loading-screen.jpg)](screenshots/loading-screen.jpg)

[Download the latest release](https://github.com/mustaqeemtariq/thor-tdw-revived/releases/latest) · [Installation guide](#install) · [Report a problem](#reporting-a-problem)

> Gameloft developed the original game. Thor and related characters belong to Marvel. This unofficial fan project is independent of Gameloft and Marvel.

## What I did

I brought Gameloft’s original Android game back to modern 64-bit phones. You can play the campaign offline, unlock Arenas as you go and fight waves of enemies for a high score in each world. Your progress, best scores and control settings stay on your phone.

[![The world selection screen with Vanaheim, Asgard, Jotunheim, Svartalfheim and Nidavellir](screenshots/worlds.jpg)](screenshots/worlds.jpg)

### Combat and graphics

In [v0.1.30](https://github.com/mustaqeemtariq/thor-tdw-revived/releases/tag/v0.1.30), the game releases a stuck touch when Android reports that a finger is gone or reuses its ID for a new press.

I recompiled parts of the original 32-bit engine ahead of time for ARM64. Dynarmic translates the remaining code as you play. The game runs in landscape at up to 60 FPS, depending on your phone and the action on screen.

I replayed the enemy waves in Vanaheim mission 48 to find out why combat slowed down. I used ARM NEON to speed up character animation, reduced how often Dynarmic stops to handle thread and graphics calls, and compiled a frequently used loop that prepares vertex data. Graphics settings are unchanged. Crowded fights can still drop frames.

|  |  |
|:---:|:---:|
| [![Thor swings his hammer into a group of enemies during a six-hit combo](screenshots/hammer-swing.jpg)](screenshots/hammer-swing.jpg) | [![Lightning strikes the bridge around Thor as he raises Mjölnir](screenshots/lightning-strike.jpg)](screenshots/lightning-strike.jpg) |

Combat and cutscenes use the original map lighting. Full scenery, models and particle effects are enabled by default, including the gate and mist in Vanaheim mission 47. On selected Adreno, Mali and PowerVR phones, the game reduces enemy shadows and the resolution of some effects to help performance.

Long-press the game icon and choose **High graphics** for smoother edges and sharper textures at an angle. This mode requests 4× anti-aliasing and up to 8× anisotropic filtering where supported. Anti-aliasing stays off on detected MediaTek Dimensity and Google Tensor phones for compatibility. Launch the game normally to return to the automatic settings.

I also restored the red brushstroke behind the hit counter on lower graphics settings.

### Frame rate

Open **Settings** and choose **Auto**, **30**, **40** or **60** in the FPS row at the bottom. **Auto** keeps the original behavior of up to 60 FPS. The other modes aim to show frames at evenly spaced intervals at the selected rate. The change takes effect without a restart, and the game remembers your choice.

On a 60 Hz screen, try **30 FPS** if the game struggles to hold 60. On a 120 Hz screen, **40 FPS** also gives evenly spaced frames. Power saving can limit a 120 Hz screen to 60 Hz. Heat and crowded fights can lower the actual frame rate.

![In-game Settings with 40 FPS selected](screenshots/frame-rate.png)

### Arena

Once you’ve unlocked the Arena, tap the red Arena icon on the map. Summon your Einherjar and try to survive at least five waves. You can play offline and beat your own best score.

| Wave 1 | Wave 2 |
|:---:|:---:|
| [![Thor and a shield bearer surrounded by wolves beside a wall of ice](screenshots/jotunheim-wave-1.jpg)](screenshots/jotunheim-wave-1.jpg) | [![Thor and his allies regroup on the ice as the second wave begins](screenshots/jotunheim-wave-2.jpg)](screenshots/jotunheim-wave-2.jpg) |

### Free Uru and Arena gear

Tap the **+** next to your blue Uru balance and choose any **Free** bundle. You can also earn Uru by playing. Arena armor and weapons are available at their original in-game prices without waiting for a season.

| Free Uru bundles | Arena armor for Uru |
|:---:|:---:|
| [![The Uru shop with every visible bundle marked Free](screenshots/uru-shop.jpg)](screenshots/uru-shop.jpg) | [![Beta Ray Bill, Dark World Casual and Old Thor armor priced at 2,200, 2,400 and 2,600 Uru](screenshots/arena-armor.jpg)](screenshots/arena-armor.jpg) |

## Install

1. Download **Thor-TDW-Revived.apk** from the [latest release](https://github.com/mustaqeemtariq/thor-tdw-revived/releases/latest).
2. Open the APK on your phone and follow Android’s installation prompts. The APK includes the OBB, so there’s no separate download or folder to manage.
3. Open **Thor The Dark World**. Choose **One-Finger** to tap and move or **Virtual Gamepad** for a joystick. You can switch later in **Options**.

**Updating?** If you’ve already launched the full game (v0.1.2 or newer) and still have its data, install **Thor-TDW-Revived-update.apk** over it. If you’re unsure, install the full APK over your existing copy. Uninstalling the app or clearing its data deletes your progress.

## Requirements

- A 64-bit Android phone with ARM64 (`arm64-v8a`) support
- Android 8.0 or newer
- About 3 GB of free space recommended for the download and installation

You can play offline without a PC or a game account.

Tested on Samsung Galaxy S26.

## Update notifications

**Notifications are optional.** On Android 13 or later, you can tap **Don’t allow** and keep playing offline. Thor skips update checks while notifications are off and won’t ask again. To enable them later, long-press the game icon, open **App info → Notifications**, turn notifications on, then reopen the game.

With notifications enabled, Thor checks GitHub when you launch the game or reopen it from the background. It also checks about once a day when you’re online. Android may delay background checks.

Look in your notification shade for **Game updates**. Alerts are silent by default and appear once per new stable version. Tap **Download** to open the [latest release](https://github.com/mustaqeemtariq/thor-tdw-revived/releases/latest) and choose an APK. Thor never downloads or installs updates automatically.

## Reporting a problem

If the game stops, choose **Export report** or **Copy report** in the error dialog. For issues like missing sound or a frozen screen, long-press the game icon and select **Bug report** on launchers that support shortcuts. Do this soon after the problem occurs.

Reports stay on your phone until you share them. They can include device and graphics details, recent in-game touches, game events and error information. Review the report, then [open an issue](https://github.com/mustaqeemtariq/thor-tdw-revived/issues) with the report, your phone model, what you did and what happened. Include the mission or Arena world if relevant.

If combat stutters, mention whether you used **High graphics** and how many enemies were on screen.

## Credits

- [RedMemories](https://github.com/RedMemories/IronMan3Revived) inspired this revival.
- [Dynarmic](https://github.com/azahar-emu/dynarmic) runs the parts of the original engine that haven’t been recompiled ahead of time.
- Original game by Gameloft.
