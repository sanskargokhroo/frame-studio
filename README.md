<div align="center">

<img src="images/frame-studio.png" width="96" alt="Frame Studio app icon">

# Frame Studio
### Your screen, your voice, your face — in one recording.

Record tutorials, explain your work and demonstrate ideas with screen capture,
facecam, audio and drawing tools.

**Windows desktop · Android mobile · By Sanskar Gokhroo**

[Download Windows](https://github.com/sanskargokhroo/frame-studio/releases/tag/windows-preview-2026-11-15) · [Download Android APK](https://github.com/sanskargokhroo/frame-studio/releases/tag/android-1.1.1)

</div>

## What is this repository?

This is the official Frame Studio download and product guide.
Find app builds, screenshots, features, setup steps and release notes here.

## Windows app

![Frame Studio Windows webcam settings](images/windows-preview.png)

A desktop recording workspace for lessons, walkthroughs, presentations and product demos.

| Feature | What you can do |
| --- | --- |
| MP4 recording | Capture your desktop in landscape or portrait with 720p and 1080p output options. |
| Facecam overlay | Add a round or square camera, drag it into place, resize it and lock its position. Double-click to switch to fullscreen. |
| Face controls | Adjust brightness, softness and face glow. Add a colored border glow. |
| Background effects | Use the original background, blur it, remove it or choose a solid color. |
| Microphone + computer sound | Record your explanation alongside audio playing on your PC. |
| Microphone noise reduction | Reduce steady hiss and fan noise in the saved video. |
| Drawing toolbox | Highlight details with a marker, arrows, boxes, squares and circles. Choose a custom color. |
| Editable shortcuts | Assign start, pause/resume, stop, webcam and toolbox keys, including numpad keys. |
| Remembered setup | Keep your selected recording sources, save folder and webcam preferences between launches. |
| Background saving | Finish the MP4 while the interface continues responding. |

### Install and record on Windows

1. Download the Windows ZIP from Releases.
2. Extract the complete ZIP into a folder.
3. Open **FrameStudio.exe**. Keep the **_internal** folder beside it.
4. In **Settings → General**, choose your recording folder.
5. Select Webcam, Microphone and Computer sound as needed.
6. Press **Record**, use **Pause / Resume**, then **Stop & save**.
7. Wait for the saved-file message before closing or opening the finished MP4.

**Settings** groups General, Webcam, Microphone, Shortcuts and Tools.
**About** contains Privacy Policy and Terms & Conditions.
Press **Esc** to leave drawing mode and clear your marks.

## Android app

![Android phone frame preview](images/android-preview.png)

Record your phone screen and use floating controls while demonstrating another app.

| Feature | What you can do |
| --- | --- |
| Screen capture | Record portrait or landscape with selectable output quality. |
| Floating controls | Access recording and drawing controls over the screen. |
| Facecam | Add your camera to screen recordings and adjust its appearance. |
| Audio sources | Enable your microphone and supported device audio. |
| Phone frame | Place your recording inside an optional Android-style phone frame. |
| Gallery saving | Save finished recordings to Movies / Frame Studio. |
| Volume controls | With the required accessibility setting, Volume Down toggles pause/resume and Volume Up starts/stops. |

### Install and record on Android

1. Download **Frame-Studio-1.1.1-preview.apk**.
2. Allow installation from your download app when Android requests it, then install.
3. Open Frame Studio and choose recording and audio options.
4. Grant the permissions needed by the features you select.
5. Enable display-over-other-apps permission for floating controls.
6. Accept Android's screen-capture prompt to begin recording.

The Android target is **Android 8 and later**. Device audio requires Android 10+
and support from the app playing the sound. Protected floating controls may produce
a black rectangle on some devices.

## Preview build status

These downloads are preview builds. Windows dashboard launch and its compiled
microphone helper were tested. The Windows build is unsigned.

Android APK **1.1.1** is the current downloadable test build. A newer splash-credit
position adjustment is pending a new APK. Emulator tests covered launch, permissions
and recording startup. A dashboard recording-status refresh issue was observed.
Full pause/resume, playback, audio and Android 8 validation remain pending.

Face enhancement and upscaling depend on camera quality, focus and lighting.
Background removal may leave imperfect edges. Noise reduction works best with
steady background noise. MP4 saving time depends on recording length and your PC.

## Support

**Developer — Sanskar Gokhroo**  
**Email — sanskargokhroo1@gmail.com**

For a bug report, include your platform, app version, steps to reproduce and an
error message or screenshot with private details removed.

## License

Frame Studio is distributed under the [MIT License](LICENSE).
Third-party libraries and models retain their respective licenses.
