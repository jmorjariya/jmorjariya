<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jmorjariya/jmorjariya/main/assets/header-dark.svg">
  <img width="100%" alt="Jay Morjariya, signed by a heart-rate trace" src="https://raw.githubusercontent.com/jmorjariya/jmorjariya/main/assets/header-light.svg">
</picture>

# Hi, I'm Jay 👋

I build Android apps in Kotlin. Right now that means a **FitTech / IoT app that runs on Bluetooth Low Energy (BLE)**, and I'm learning Kotlin Multiplatform along the way.

[![Email me](https://img.shields.io/badge/Email_me-2B44B8?style=flat-square&logo=gmail&logoColor=white)](mailto:jaymorjariya2000@gmail.com)
[![My repositories](https://img.shields.io/badge/My_repositories-2B44B8?style=flat-square&logo=github&logoColor=white)](https://github.com/jmorjariya?tab=repositories)
![Profile views](https://komarev.com/ghpvc/?username=jmorjariya&label=Profile+views&color=2B44B8&style=flat-square)

## If this profile were a BLE device

Connect, discover services, and this is what you'd find:

| Service | Value | Access |
|:--|:--|:--|
| 🔭 **Building** | A FitTech / IoT Android app using BLE | `NOTIFY` |
| 🌱 **Learning** | Kotlin Multiplatform (KMP), and exploring iOS development | `READ` |
| 💬 **Ask me** | Kotlin, MVVM, Firebase, REST APIs, debugging and Android in general | [`WRITE`](mailto:jaymorjariya2000@gmail.com?subject=A%20question%20about%20Android) |
| 🤝 **Teach me** | Jetpack Compose, coding standards and better MVVM architecture | [`WRITE`](mailto:jaymorjariya2000@gmail.com?subject=A%20tip%20on%20Compose%20or%20MVVM) |
| 👯 **Open to** | Android apps, open source, startup ideas, FinTech apps and BLE projects | [`WRITE`](mailto:jaymorjariya2000@gmail.com?subject=Let%27s%20build%20something) |
| ⚡ **Fun fact** | I'm big on productivity and love using AI tools to code smarter and faster | `READ` |

`READ` means look around, `WRITE` opens an email to me, and `NOTIFY` is GitHub's Follow button.

## Latest projects

<!-- PROJECTS:START -->

| Project | What it is | Language | Updated |
|:--|:--|:--|:--|
| [BleExplorer](https://github.com/jmorjariya/BleExplorer) ⭐ 4 |  | Kotlin | Dec 2026 |
| [FoldableUi](https://github.com/jmorjariya/FoldableUi) ⭐ 2 |  | Kotlin | Dec 2026 |
| [QRCode](https://github.com/jmorjariya/QRCode) |  | Kotlin | Jul 2026 |

<!-- PROJECTS:END -->

Everything I've made public is in my [repositories](https://github.com/jmorjariya?tab=repositories).

## BLE on Android, the short version

This is how one heartbeat travels from a sensor to the screen in an MVVM app:

```mermaid
flowchart LR
    A(["Heart-rate<br>strap"]) --> B["GATT client<br>receives bytes"]
    B --> C["Repository<br>decodes them"]
    C --> D["ViewModel<br>holds UI state"]
    D --> E(["Compose<br>screen"])
```

And these are the parts that can eat a whole afternoon. Open the one you need.

<details open>
<summary><b>The connection fails, or no data arrives</b></summary>
<br>

| What you see | Usual cause | What to do |
|:--|:--|:--|
| Connecting fails with status `133` | Android's catch-all error: out of range, a lost packet, or a timeout after about 30 seconds | Call `gatt.close()`, wait a moment, then retry, waiting longer each time |
| You subscribed, but `onCharacteristicChanged` never fires | `setCharacteristicNotification()` only tells the phone, not the sensor | Also write `ENABLE_NOTIFICATION_VALUE` to the `0x2902` descriptor |
| The second read or write returns `false` or "busy" | Android runs one GATT operation at a time | Queue them, and start the next one in the callback of the last |
| Data is cut off at 20 bytes | The default MTU is 23, and 3 of those bytes are overhead | Call `requestMtu(517)` once, then send up to `mtu - 3` bytes, 512 at most |
| Scans suddenly find nothing, with no error | An app gets 5 scan starts per 30 seconds, and Android doesn't tell you when you hit the limit | Keep one scan running instead of restarting it |
| The connection drops in the background | Android froze or stopped your process | Use a foreground service of type `connectedDevice` |

</details>

<details>
<summary><b>Which permissions each Android version needs</b></summary>
<br>

| Android | To scan | To connect |
|:--|:--|:--|
| 12+ (API 31+) | `BLUETOOTH_SCAN`, asked at runtime | `BLUETOOTH_CONNECT`, asked at runtime |
| 10–11 (API 29–30) | `BLUETOOTH_ADMIN`, plus `ACCESS_FINE_LOCATION` asked at runtime | `BLUETOOTH` |
| 6–9 (API 23–28) | `BLUETOOTH_ADMIN`, plus `ACCESS_COARSE_LOCATION` asked at runtime | `BLUETOOTH` |

- **Android 12 and newer:** add `android:usesPermissionFlags="neverForLocation"` to `BLUETOOTH_SCAN` if you don't work out location from scans. Without it, you still need `ACCESS_FINE_LOCATION`.
- **Android 11 and older:** the phone's Location switch must be on too, or scans come back empty.

</details>

<details>
<summary><b>Standard fitness services and their UUIDs</b></summary>
<br>

| Service | UUID | Characteristics to look for |
|:--|:--|:--|
| Heart Rate | `0x180D` | Heart Rate Measurement `0x2A37` |
| Fitness Machine | `0x1826` | Treadmill Data `0x2ACD`, Indoor Bike Data `0x2AD2`, Rower Data `0x2AD1` |
| Running Speed and Cadence | `0x1814` | RSC Measurement `0x2A53` |
| Cycling Speed and Cadence | `0x1816` | CSC Measurement `0x2A5B` |
| Cycling Power | `0x1818` | Cycling Power Measurement `0x2A63` |
| Weight Scale | `0x181D` | Weight Measurement `0x2A9D` |
| Body Composition | `0x181B` | Body Composition Measurement `0x2A9C` |
| Battery | `0x180F` | Battery Level `0x2A19` |
| Device Information | `0x180A` | Model Number `0x2A24`, Firmware Revision `0x2A26` |

In code, put the four digits into the Bluetooth base UUID. Heart Rate becomes `0000180d-0000-1000-8000-00805f9b34fb`.

</details>

<details>
<summary><b>Decode a heart-rate packet in Kotlin</b></summary>
<br>

```kotlin
data class HeartRate(val bpm: Int, val rrMillis: List<Int>)

/** Reads a Heart Rate Measurement packet (0x2A37). Numbers are little-endian. */
fun ByteArray.toHeartRate(): HeartRate {
    fun u8(i: Int) = this[i].toInt() and 0xFF
    fun u16(i: Int) = u8(i) or (u8(i + 1) shl 8)

    val flags = u8(0)
    var i = 1
    val bpm = if (flags and 0x01 == 0) u8(i++) else u16(i).also { i += 2 }
    if (flags and 0x08 != 0) i += 2                  // skip "energy expended"
    val rr = if (flags and 0x10 == 0) emptyList()
             else (i until size - 1 step 2).map { u16(it) * 1000 / 1024 }
    return HeartRate(bpm, rr)
}
```

`rrMillis` is the time between beats, which is what you need for heart-rate variability.

</details>

Going deeper? Start with the [Android BLE guide](https://developer.android.com/guide/topics/connectivity/bluetooth/ble-overview) and the official list of [Bluetooth assigned numbers](https://www.bluetooth.com/specifications/assigned-numbers/).

## Toolbox

| For | I use |
|:--|:--|
| **Languages** | ![Kotlin](https://img.shields.io/badge/Kotlin-2B44B8?style=flat-square&logo=kotlin&logoColor=white) ![Java](https://img.shields.io/badge/Java-2B44B8?style=flat-square&logo=openjdk&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-2B44B8?style=flat-square&logo=dart&logoColor=white) ![Swift](https://img.shields.io/badge/Swift-2B44B8?style=flat-square&logo=swift&logoColor=white) ![C](https://img.shields.io/badge/C-2B44B8?style=flat-square&logo=c&logoColor=white) |
| **Mobile** | ![Android](https://img.shields.io/badge/Android-2B44B8?style=flat-square&logo=android&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-2B44B8?style=flat-square&logo=flutter&logoColor=white) ![Bluetooth LE](https://img.shields.io/badge/Bluetooth_LE-2B44B8?style=flat-square&logo=bluetooth&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-2B44B8?style=flat-square&logo=gradle&logoColor=white) |
| **Cloud and APIs** | ![Firebase](https://img.shields.io/badge/Firebase-2B44B8?style=flat-square&logo=firebase&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-2B44B8?style=flat-square&logo=googlecloud&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-2B44B8?style=flat-square) ![Postman](https://img.shields.io/badge/Postman-2B44B8?style=flat-square&logo=postman&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-2B44B8?style=flat-square&logo=swagger&logoColor=white) |
| **ML and media** | ![TensorFlow](https://img.shields.io/badge/TensorFlow-2B44B8?style=flat-square&logo=tensorflow&logoColor=white) ![FFmpeg](https://img.shields.io/badge/FFmpeg-2B44B8?style=flat-square&logo=ffmpeg&logoColor=white) |
| **Design** | ![Figma](https://img.shields.io/badge/Figma-2B44B8?style=flat-square&logo=figma&logoColor=white) ![Photoshop](https://img.shields.io/badge/Photoshop-2B44B8?style=flat-square) ![Canva](https://img.shields.io/badge/Canva-2B44B8?style=flat-square) |
| **Code and planning** | ![GitHub](https://img.shields.io/badge/GitHub-2B44B8?style=flat-square&logo=github&logoColor=white) ![Bitbucket](https://img.shields.io/badge/Bitbucket-2B44B8?style=flat-square&logo=bitbucket&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-2B44B8?style=flat-square&logo=jira&logoColor=white) ![Trello](https://img.shields.io/badge/Trello-2B44B8?style=flat-square&logo=trello&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-2B44B8?style=flat-square&logo=notion&logoColor=white) |

## On GitHub

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jmorjariya/jmorjariya/main/assets/stats-dark.svg"><img height="165" alt="GitHub stats" src="https://raw.githubusercontent.com/jmorjariya/jmorjariya/main/assets/stats-light.svg"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jmorjariya/jmorjariya/main/assets/languages-dark.svg"><img height="165" alt="Most used languages" src="https://raw.githubusercontent.com/jmorjariya/jmorjariya/main/assets/languages-light.svg"></picture>
  <img height="165" alt="Contribution streak" src="https://streak-stats.demolab.com/?user=jmorjariya&theme=transparent&hide_border=true">
  <img height="165" alt="Repositories I contribute to most" src="https://github-contributor-stats.vercel.app/api?username=jmorjariya&limit=5&theme=transparent&hide_border=true&combine_all_yearly_contributions=true">
</p>

## Let's talk

Working on an Android app, a connected device or an open-source project that needs a hand? [Email me](mailto:jaymorjariya2000@gmail.com?subject=Let%27s%20build%20something) with three things: what you're building, how far along it is, and where I'd fit in.

And if you spot something in my code that could be done better, tell me. That's how I learn.

<!-- Donations are switched off for now. To bring them back, move this line out of the comment:
[![Buy me a coffee](https://img.shields.io/badge/Buy_me_a_coffee-ffdd00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/@jmorjariya)
-->
