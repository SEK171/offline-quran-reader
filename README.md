# The Holy Quran - Offline Reader & Player

A completely offline, ad-free, and privacy-focused Quran reading and audio player built with **Flutter**.

This application was originally built as a personal project for my father and is shared publicly for anyone who wants a calm, distraction-free environment to read and listen to the Quran without internet access or tracking.

## Features

- **100% Offline & Private:** Requires zero internet permissions. No ads, no analytics, and no data collection.
- **Hand-Calibrated Audio Sync:** Verse-by-verse text highlighting synchronized with audio playback using manually calibrated timestamps (`assets/json/quran.json`).
- **Multiple Navigation Modes:** Browse by Surah, Juz' (Parts), or Hizb (Groups).
- **Smart Resume:** Automatically remembers your last position both globally and per Surah *(long-press a Surah to restart it from the beginning)*.
- **Customizable Reading Interface:** Adjustable font size, text color, and active-verse highlighter.

## Getting the App (Android APK)

If you want to use the app without building from source:

1. **Download the APK:** Visit the [Releases](https://github.com/SEK171/offline-quran-reader/releases/latest) page and download the latest APK asset.
2. **Install:** Open the APK on your Android device (enable "Install from Unknown Sources" if prompted).
3. **Set Up Audio:** Follow the offline audio setup steps below.

## Offline Audio Setup

To keep the APK lightweight and 100% offline, the recitation audio files are stored separately on your device and downloaded once.

> [!IMPORTANT]
> The verse-by-verse highlighting timings in `assets/json/quran.json` were calibrated by hand specifically for the recitation of **Sheikh Mishary Rashid Alafasy**. You must use his recitation files for the highlighting to stay in sync.

1. **Download the Audio Pack:** Download the recitation `.zip` archive from [Archive.org](https://archive.org/details/2_20260413_20260413_1010).
2. **Extract the Archive:** Unzip the file on your device so you have a folder containing all 114 `.mp3` files (`1.mp3` through `114.mp3`).
3. **Link the Folder in the App:** Open the app, tap **Select Folder** when prompted for the audio directory, grant storage permission, and choose the extracted folder. *(You can change this folder later by long-pressing the title bar inside the app.)*

## Building from Source

### Tech Stack

- **Framework:** Flutter / Dart (`sdk: ^3.10.4`)
- **Packages:** `audioplayers`, `scrollable_positioned_list`, `shared_preferences`, `file_picker`, `permission_handler`

### Build Steps

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone the repository and fetch dependencies:
   ```bash
   git clone https://github.com/SEK171/offline-quran-reader.git
   cd offline-quran-reader
   flutter pub get
   ```
3. Build the Android APK in profile mode:
   ```bash
   flutter build apk --profile
   ```

> [!WARNING]
> Do not build with default Release mode (`flutter build apk`) unless custom ProGuard/R8 keep rules are configured. Aggressive Android code shrinking strips native audio plugin classes and can cause a launch crash; `--profile` avoids this issue.

## Developer Notes & Audio Data Sources

- **Base Quran Text:** Sourced from [quran-json by risan](https://github.com/risan/quran-json).
- **Calibrated Timing Data:** Included directly in `assets/json/quran.json`.

If you prefer fetching the 114 Mishary Rashid Alafasy audio files directly from `mp3quran.net` instead of Archive.org, use the helper script below:

<details>
<summary>Python Audio Downloader Script</summary>

```python
import os
import requests

save_path = "quran_data/audio"
os.makedirs(save_path, exist_ok=True)

print("Starting download of 114 Surahs...")

for i in range(1, 115):
    surah_id_url = f"{i:03}"
    filename = f"{save_path}/{i}.mp3"
    url = f"https://server8.mp3quran.net/afs/{surah_id_url}.mp3"

    print(f"Downloading Surah {i} from {url}...")

    try:
        r = requests.get(url, stream=True)
        if r.status_code == 200:
            with open(filename, "wb") as f:
                for chunk in r.iter_content(chunk_size=1024):
                    if chunk:
                        f.write(chunk)
        else:
            print(f"Failed to download Surah {i}: Status {r.status_code}")
    except Exception as e:
        print(f"Error on Surah {i}: {e}")

print("Download Complete!")
```

</details>
