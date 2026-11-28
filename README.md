<div align="center">

<img src="images/frame-studio.png" width="96" alt="Frame Studio app icon">

# Frame Studio
### Your screen, your voice, your face — in one recording.

Record tutorials, explain your work and demonstrate ideas with screen capture,
facecam, audio and drawing tools.

**Windows desktop · Android mobile · By Sanskar Gokhroo**

[Download Windows 1.2.1 (ZIP)](https://github.com/sanskargokhroo/frame-studio/releases/download/preview-2026-11-28/Frame-Studio-Windows-1.2.1.zip) · [Download Android 1.2.0 (APK)](https://github.com/sanskargokhroo/frame-studio/releases/download/preview-2026-11-28/Frame-Studio-1.2.0-preview.apk)

</div>

## What's new

- **Windows 1.2.1** improves microphone timing and voice clarity in recordings. The app uses raw microphone input on supported drivers, keeps microphone volume steady when mixing computer sound, and applies lighter noise reduction. The navy and teal interface and faster webcam processing from 1.2.0 are included.
- **Android 1.2.0** puts recording controls at the top of the redesigned dashboard. Recording, pause and saving status update automatically. Facecam uses higher camera resolutions where available, and background effects run separately from camera frame processing.

[View release notes](https://github.com/sanskargokhroo/frame-studio/releases/tag/preview-2026-11-28)

## Windows app

![Frame Studio 1.2.1 Windows webcam settings](images/windows-1.2.1.jpg)

A desktop recording workspace for lessons, walkthroughs, presentations and product demos.

| Feature | What you can do |
| --- | --- |
| MP4 recording | Capture your desktop in landscape or portrait with 720p and 1080p output options. |
| Facecam overlay | Add a round or square camera, drag it into place, resize it and lock its position. Double-click to switch to fullscreen. |
| Face controls | Turn on auto-enhance for face detail. Adjust brightness, softness, face glow and border glow. |
| Background effects | Use the original background, blur it, remove it or choose a solid color. |
| Microphone + computer sound | Record your microphone and computer sound together, with raw microphone capture on supported devices. |
| Microphone noise reduction | Apply light noise reduction to lower steady fan noise and hiss while preserving quieter speech. |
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

![Example recording inside an Android phone frame](images/android-preview.png)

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

1. Download **Frame-Studio-1.2.0-preview.apk**.
2. Allow installation from your download app when Android requests it, then install.
3. Open Frame Studio and choose recording and audio options.
4. Grant the permissions needed by the features you select.
5. Enable display-over-other-apps permission for floating controls.
6. Accept Android's screen-capture prompt to begin recording.

The Android target is **Android 8 and later**. Device audio requires Android 10+
and support from the app playing the sound. Protected floating controls may produce
a black rectangle on some devices.

## Preview build status

These are preview builds. Windows 1.2.1 is unsigned. On the test PC, a 50-second
1080p recording with two segments decoded successfully. No gaps of 40 ms or longer
were detected in the middle of either raw microphone track. The portable EXE's
microphone helper was also tested.

The signed Android 1.2.0 APK installed on an Android 14 emulator. The emulator
system froze during testing, so saved facecam playback and pause/resume still
need validation on a physical device.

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
