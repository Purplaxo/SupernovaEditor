⚠️ **SEGA has banned the usage of unofficial apps in favor of the in-game Editor. Posting any content on the internet is taken at your own risk.** (I am not affiliated with SEGA, Colorful Palette or Crypton Future Media)

---
Consider supporting me and the project! All donations are really appreciated ❤️

<a href='https://ko-fi.com/Z0I624VOHF' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi6.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>
# Supernova Editor
A VSRG chart editor built on the LOVE2D framework.

<img width="599" height="328" alt="Gif showcasing the editor and the preview." src="https://github.com/user-attachments/assets/a42c5b17-03af-49f7-960f-40cfdc6a6a2e" />

Supported/Planned features:
- [x] Windows, macOS, Linux, iOS, Android support
- [x] Live Co-op charting
- [x] Directly export to UntitledCharts within the editor
- [x] MMWS, SUS, USC, LevelData supported Importing & LevelData Exporting with Compatibilty Warning mode, and new editor Chart type
- [x] SV's (timescale) and SF's (scroll speed)
- [x] Preview
- [x] MV Support & MP4 Chart rendering (Rendering not available on mobile)
- [x] Song Browser
- [x] Layers & Dynamic Stages
- [x] Skill/Fever events
- [x] Editor Themes
- [x] Scripts and Variable property conditions
- [ ] .pjsk support


<img width="1920" height="1021" alt="Screenshot 2026-11-17 at 03 50 56" src="https://github.com/user-attachments/assets/a3f7fa6d-2973-478a-a607-cd4457d81b9d" />


### SV Keyframes
These function like timescale markers, although they have a few major differences. You can place multiple keyframes on the span of 6 lanes. Another difference is the fact that you can click and drag upwards to create a "long" keyframe, which will interpolate\* the sv value (by whatever easing you choose). How it works is whatever value you input into the long keyframe will be the *end* value. The *start* value is the value that was before, or the value that was set as the "Start Value". This SV system might change in the future so beware of that.

<img width="322" height="297" alt="image" src="https://github.com/user-attachments/assets/846f6986-d7a8-4da9-95f8-1bf546ff74da" />

The image above has a SV change to 0.5x, which will be instant (exactly like a normal timescale marker). Then from the starting point of the long keyframe, it will interpolate from 0.5x to 1.0x. Since only leveldata supports these keyframes, the editor automatically can convert keyframes to markers (you can select the division too), whenever you use a chart type that doesn't support them.

<img width="325" height="230" alt="image" src="https://github.com/user-attachments/assets/d3b0cf62-db4b-43ce-8014-7f49236ebb51" />

The image above does the same thing as before. It interpolates from the start value (0.5x) to the end value (1x).

\***Interpolation** - inserting values between one value and the other, creating a smooth transition.

### SF Keyframes
These function like SV's but they change scroll speed.

<img width="316" height="234" alt="Screenshot 2026-09-12 at 12 13 13" src="https://github.com/user-attachments/assets/0ad9f459-2c59-43b9-a9d7-02141d8e9264" />


### Compatibility Warning Mode (beta)
Warns the user if there are any objects in the chart that are unsupported by the filetype the user wants to export.

<img width="1278" height="856" alt="image" src="https://github.com/user-attachments/assets/e5e13065-4c92-4445-8b75-1b20e5103551" />

### Keybinds

Full list of keybinds are found in the editor settings.

You can hold shift while scrolling to scroll in a fancier way, and press alt to zoom in 1920div.

# Mobile

⚠️**Before reading any further**⚠️, when you open the mobile editor for the first time, **CONFIGURE SAFE AREAS** to not have UI outside of your screen borders

The mobile version of the chart editor is available in [Releases](https://github.com/Purplaxo/SupernovaEditor/releases). It features almost every feature from the PC version. 

<img width="292" height="633" alt="IMG_0549" src="https://github.com/user-attachments/assets/bd371054-a88c-4abf-8779-382771e741bc" />
<img width="633" height="292" alt="IMG_0550" src="https://github.com/user-attachments/assets/866962c1-cecb-4ea0-a5ca-eb321f256beb" />

### Gestures

- Scrolling: Drag the play button left/right (Alternatively, two finger scrolling)
- Zooming: Drag the MENU button left/right
- Undo: Two finger tap
- Redo: Three finger tap
- Layer/Stage List: Double tap the layer/stage pill button
- Note properties: Double tap on the note
- **Preview: Rotate your device to landscape**

# Downloads

⚠️ **Warning**: This software is in its early stages of development. If you experience any bugs, please report them [here](https://github.com/Purplaxo/SupernovaEditor/issues).
> This software was assisted in coding by AI. If you don't like it, don't use it. Nobody is forcing you to. Designs, functionality, ideas, and UI are designed and planned out in Figma by me. No textures have ever been created or modified using generative AI.

Fun fact: Supernova was forked from a different original editor I made for a different project. The original theme comes directly from that editor as a memory of where I started.

**You can find download files in [Releases](https://github.com/Purplaxo/SupernovaEditor/releases)**

Linux probably needs to do some terminal shenanigans:
- `chmod +x /path/to/appimage`
- if opening the file doesnt work, run the appimage through the terminal
- if THAT doesn't work, install love2d systemwide and run `love /path/to/appimage` (Love is bundled in the appimage though)
I'm not sure about these steps since I haven't tested this on my own (I don't have a computer running Linux). If you find an easier way of opening this editor, let me know.

### iOS

You need to sideload the `.ipa` file. Find out how to sideload apps with tools like AltStore [here](https://www.reddit.com/r/sideloaded/comments/1ak3x9t/how_to_sideload_application_on_ios_ipados/). (Use these sideloading services at your own risk, I'm not affiliated with them.)

Mobile local editor filesystem is usually located and found in "On My iPhone" > "Supernova" in the files app. You can find Autosaves, Exports, Audio, Charts, Jackets, Settings and Translation files there.

### Android

Open the `.apk` file found in releases. 

Mobile local editor filesystem is usually located and found in "Internal storage" > "Android" > "media" > "com.nova" in your phones designated files app if it has one. You can find Autosaves, Exports, Audio, Charts, Jackets, Settings and Translation files there.

### Modding/Licensing

[License](https://github.com/Purplaxo/SupernovaEditor/blob/main/LICENSE.md)
> Might be modified in the future.

I'm open to adding suggestions. Create them [in the discord server](https://discord.gg/P6RHTAQvAw).

### Other

Join the discord server: https://discord.gg/P6RHTAQvAw

> If you believe an attribution or license notice is missing or inaccurate, please contact me so it can be reviewed and corrected.

> Any third-party code and assets are covered by their own licenses. Mentions are found in [License](https://github.com/Purplaxo/SupernovaEditor/blob/main/LICENSE.md).
