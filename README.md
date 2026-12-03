<h1 align="center">Cyberlink Audiodirector 15 - Multi-Track Audio Editing Suite on Windows 10/11</h1>

<p align="center"><i>Cyberlink Audiodirector 15 is a multi-track audio editor built for surround mixing, dialogue cleanup, and disc authoring. It is used by home theater hobbyists, video editors, and anyone assembling soundtracks for their own projects.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0a65c2?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Cyberlink Audiodirector 15 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://fireworks6134.github.io/cyberlink-audiodirector-15/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cyberlink Audiodirector 15

Cyberlink Audiodirector 15 is a multi-track audio editing application from Cyberlink, sold as part of the company's Director family of media tools. It differs from general-purpose DAWs by centering on surround mixing and disc authoring rather than music production, and it differs from basic audio editors by working with separate dialogue, music, and effects tracks across a full timeline.

The program was built for people who assemble sound for video and home theater projects on Windows. It handles common audio formats plus the surround layouts used by DVD and Blu-ray, and it works alongside video editors and media players already on the machine. You can load source audio, arrange clips across tracks, adjust levels per channel, and export either a finished mix or a playable disc image.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 2 GB VRAM | DirectX 12 capable, 4 GB VRAM |
| Storage | 10 GB free for install and project cache | SSD with 50 GB free for media and disc images |
| Audio output | Stereo output device | 5.1 or 7.1 capable output device for surround monitoring |

## What It Does

* Arranges dialogue, music, and effects clips across multiple synchronized tracks on a single timeline.
* Mixes audio into 5.1 and 7.1 surround layouts with per-channel level and pan controls.
* Lowers music and effects automatically when dialogue is present using audio ducking.
* Cleans up spoken-word recordings with noise reduction, normalization, and clip gain adjustments.
* Exports finished mixes to standard audio formats or to disc images for burning.
* Authors DVD and Blu-ray audio discs with chapter markers and track menus.
* Previews surround mixes on connected output devices before committing to a final render.

## Why It's Useful

If you have ever tried to balance background music against a narrator in a video editor's built-in audio panel, you know how cramped those tools can be. Audiodirector gives you a dedicated timeline where voice, music, and effects sit on their own tracks, so adjusting one does not disturb the others. That separation is the difference between a mix that sounds intentional and one that sounds like everything is fighting for the same space.

Surround projects are the other common reason people end up here. Most video editors on a typical Windows machine can export stereo but stumble when you need six discrete channels with correct speaker assignment. Audiodirector treats those layouts as first-class citizens, so you can position a sound in the rear surrounds and hear it there during preview rather than guessing at channel mapping.

Disc authoring closes the loop for home theater users. Instead of exporting audio, opening a separate burning program, and rebuilding the chapter structure by hand, you mark chapters in the timeline and let the program produce a disc image ready to burn. That saves a round trip and keeps the chapter points consistent with the edit.

## Getting Started

1. Run the installer, accept the license, and choose a destination folder on a drive with at least 10 GB free.
2. Launch the program and open Settings > General to set a project folder on your fastest drive.
3. Open Settings > Audio and select your output device, choosing 5.1 or 7.1 if you have a surround receiver connected.
4. Create a new project, then drag your dialogue, music, and effects files onto separate tracks in the timeline.
5. Press play and adjust the track faders until dialogue sits clearly above the music, then save the project.

## Common Tasks

**Duck music under narration.** Add your narration and music to separate tracks, then open the audio ducking panel and point it at the narration track. The music track level drops automatically whenever speech is detected.

**Mix a 5.1 surround soundtrack.** Create a project, set the output layout to 5.1 in project properties, then assign each track a speaker position with the pan controls. Preview through your receiver before exporting.

**Author a DVD with chapters.** Place chapter markers at scene boundaries on the timeline, open the disc authoring panel, and choose DVD as the target. The program builds a menu structure from your markers and writes an image file.

**Clean up a noisy recording.** Select the dialogue clip, open the noise reduction tool, capture a sample of the background hiss, and apply the profile. Finish with normalization to bring peaks to a consistent level.

## FAQ

### Can I monitor a surround mix without a dedicated sound card?

Yes, as long as your output device exposes the required channels to Windows. Many motherboards route 5.1 over HDMI to a receiver, which is the usual setup. If only stereo is available, the program still renders the surround file correctly, but you will not hear discrete rear channels during preview.

### Does audio ducking work with music that has vocals in it?

It works best when the ducking trigger comes from a dedicated dialogue track. If your music bed contains vocals, isolate them or use a sidechain source that contains only speech, otherwise the music will dip in response to its own singer.

### What disc formats can I produce?

The authoring panel targets DVD-Video and Blu-ray audio layouts, producing a disc image you can burn with your preferred burning tool. Chapter markers you place on the timeline become the disc's chapter points, so the structure you see in the editor is what the viewer navigates.

### Can I move a project to another Windows machine?

Yes. Save the project with the collect files option enabled so all referenced media is copied into a single folder. Move that folder to the new machine, open the project file there, and relink if any drive letters changed.

## Notes

Cyberlink Audiodirector is a trademark of Cyberlink Corp. Features and interface details may differ between builds and regional releases. Refer to the vendor's official documentation for the version you have installed.