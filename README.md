# Samsung Gear S3 Frontier on Android 17

I paired my **Gear S3 Frontier (SM-R760)** with a **OnePlus 15R** on 27 December 2026. Google Play blocked the Gear S Plugin, but Galaxy Wearable completed setup with **`2.2.03.23121551`** installed manually. The watch was already running in standalone mode.

**If you’re stuck on “Finishing pairing…”**, give it a few minutes before starting over. I saw the Samsung account screen about three minutes after the first screenshot below. I changed the restricted setting later, during notification setup.

| Pairing in progress | Setup complete | Bluetooth connected |
|:---:|:---:|:---:|
| <img src="screenshots/finishing-pairing.webp" width="210" alt="Galaxy Wearable at Finishing pairing at 5:39"> | <img src="screenshots/setup-complete.webp" width="210" alt="You're all set at 5:47"> | <img src="screenshots/connected.webp" width="210" alt="Gear S3 connected via Bluetooth with watch battery visible"> |

[Setup](#pair-the-watch) · [Permissions](#notification-access) · [Troubleshooting](#troubleshooting) · [Health sync](#check-samsung-health)

## Tested setup

| Component | Version |
|---|---|
| Phone | OnePlus 15R (CPH2767), Android 17, OxygenOS 17.0.2.300 |
| Watch | Gear S3 Frontier (SM-R760), Tizen 4.0.0.7, One UI Watch 1.5 |
| Watch firmware | `R760XXU2FVG1` |
| Gear S Plugin | `com.samsung.android.gearoplugin` · `2.2.03.23121551` |
| Galaxy Wearable and Samsung Accessory Service | Exact versions unrecorded |

This is one owner's result. [Samsung’s compatibility table](https://www.samsung.com/ca/support/mobile-devices/what-phones-are-compatible-with-your-samsung-smartwatch/) lists support for this watch through Android 13. Future updates could change the outcome.

> [!WARNING]
> Standalone workouts may exist only on the watch. If you see an option to erase data or reset, stop and read the prompt. I haven’t verified recovery of older workouts. A factory reset can erase the only copy.

## Pair the watch

1. **Start in [Galaxy Wearable](https://play.google.com/store/apps/details?id=com.samsung.android.app.watchmanager).** Turn on Bluetooth and keep the devices close. Make sure your watch and the phone are connected to the same Wi-Fi, scanning for accessories inside Samsung Health alone didn’t find the watch. If Wearable asks for [Samsung Accessory Service](https://play.google.com/store/apps/details?id=com.samsung.accessory), use its Play Store listing.
2. **Check the plugin.** Wearable asked for [Gear S Plugin](https://play.google.com/store/apps/details?id=com.samsung.android.gearoplugin). Google Play said it was built for an older Android version. If Play offers the plugin on your phone, try that first.
3. **If Play blocks it**, the build I used is listed on [APKMirror as 2.2.03.23121551](https://www.apkmirror.com/apk/samsung-electronics-co-ltd/gear-s-plugin/gear-s-plugin-2-2-03-23121551-release/gear-s-plugin-2-2-03-23121551-android-apk-download/). Look for **Gear S Plugin**, package `com.samsung.android.gearoplugin`, 74.14 MB. This is a third-party archive of a 2023 app. I haven’t independently audited the APK. Only install it if you trust the source. Keep [Play Protect](https://support.google.com/android/answer/2812853) on and revoke **Allow from this source** for your browser or file manager afterwards. No APK is hosted here.
4. **Continue in Galaxy Wearable.** On a standalone Gear S3, look under **Settings → Connect to phone**. If offered a choice, select the option that keeps your data. Select the Gear S3 in Wearable, check that any codes match and confirm the pairing prompts on both devices.
5. **Watch for the next prompt.** My screenshots show “Finishing pairing…” at 5:39, the Samsung account screen at 5:42 and “You’re all set” at 5:47. Timing may vary. The final check was **Connected via Bluetooth** with the watch battery shown in Wearable.

## Notification access

Android initially denied a restricted permission. Here’s what I did when setting up phone notifications on the watch.

1. On the OnePlus, open **Settings → Apps → App management → Gear S Plugin**.
2. In **App info**, I tapped **⋮ → Allow restricted settings**. The three-dot menu disappeared on my phone afterwards.
3. I searched Settings for **Device & app notifications**, selected **Gear S Plugin** and turned on **Allow notification access**.

| App info after the change | Notification controls |
|:---:|:---:|
| <img src="screenshots/restricted-settings.webp" width="210" alt="App info confirming restricted settings were allowed for Gear S Plugin"> | <img src="screenshots/notification-access.webp" width="210" alt="Notification access and the option to customise which apps are included"> |

> [!IMPORTANT]
> Notification access can expose private messages and allow an app to act on notifications. If you only want fitness data, try skipping this permission. If you want alerts, use **Customise scope of notification access** to limit which apps are shared. The screenshots show what I enabled. Your settings can be more limited. See [Google’s restricted settings guidance](https://support.google.com/android/answer/12623953).

## Troubleshooting

| What you see | What to check |
|---|---|
| Wearable keeps asking for the plugin | In **App info**, check the plugin name and version against the table. The Galaxy Watch Plugin is a different package. |
| “Finishing pairing…” stays on screen | Check both devices for pending prompts. Check **Nearby devices** for Wearable and the plugin where available. If setup fails, restart both devices and reopen Wearable before considering a reset. I didn’t isolate a single fix for this delay. |
| No three-dot menu in App info | Check **Device & app notifications → Gear S Plugin** first. If access is already enabled, there’s no need to repeat the restricted settings step. |
| Bluetooth is connected but activity is missing | Run the check below. The phone can record steps too, so a step count alone doesn’t prove the watch supplied it. |

## Check Samsung Health

I verified pairing and saw activity in Samsung Health. The activity screen alone didn’t identify its source. **Transfer of earlier standalone data and ongoing watch-to-phone health sync remain unverified.**

To test your own setup, record a fresh heart-rate reading on the watch and note its time. With Bluetooth connected, open Samsung Health on the phone and look for the matching value and time under **Heart rate**. Check the source device if shown. For missing data, see [Samsung’s sync troubleshooting](https://www.samsung.com/us/support/troubleshoot/TSG10004735/).

## Community notes

Thanks to the [r/GearS3 guide](https://www.reddit.com/r/GearS3/comments/1rxmk31/methods_how_to_get_the_gear_s3_working_on_a_newer/) for identifying this plugin build. [Another OnePlus 15R owner](https://www.reddit.com/r/GearS3/comments/1y5841q/need_help_connecting/) reported the same delay. For a different setup, [modi-nimo’s OnePlus 10 Pro notes](https://github.com/modi-nimo/gear-s3-notes) cover Android 16 and plugin `2.2.03.23121541N`.

[Share a result](https://github.com/Saieiei/samsung-gear-s3-android-17/issues/new) with your phone model, Android version, watch model, app versions, last screen and what worked. Please leave out serial numbers, account details, Bluetooth addresses and health readings.
