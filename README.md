<h1 align="center">Cinematic Studio Brass - Orchestral Brass Sample Library on Windows 10/11</h1>

<p align="center"><i>Cinematic Studio Brass is a sampled orchestral brass library built for film, television, and game scoring on Windows. It gives composers playable section and solo brass with multiple articulations and smooth dynamic control, so a keyboard or MIDI controller feels close to conducting a real ensemble. It is aimed at media composers, arrangers, and producers who need convincing brass inside a DAW.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ffa500?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Cinematic Studio Brass on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://lopez-prasetyo1997.github.io/cinematic-studio-brass/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cinematic Studio Brass

Cinematic Studio Brass is a recorded brass sample library from the Cinematic Studio series, distributed for use inside a sampler host rather than as a standalone synthesizer. What separates it from simpler brass packs is that each instrument was captured across many playing styles, so staccato, sustained, and swelling notes are all available from one patch rather than stitched together from unrelated one-shots. It also includes separate section and solo instruments, letting you write for a full horn section or a single solo trumpet without swapping libraries.

The library was designed for scoring sessions where brass needs to sit in a mix with strings, woodwinds, and percussion. On Windows it runs inside a compatible sampler plugin loaded by your DAW, so it works with the sequencer you already use for composition. Its files live on your sample drive, its mixer presets store your balance choices, and it slots alongside your other virtual instruments as just another track source in the project.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core 2.5 GHz | Eight-core 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| Storage | 60 GB free on an internal SSD | 120 GB free on a dedicated NVMe SSD |
| Host | A DAW that loads 64-bit VST3 plugins | A DAW with disk streaming and multi-core audio processing |
| Sampler | A compatible sampler engine installed and authorized | The latest build of that sampler engine with its content path set |

## What It Does

* Loads section and solo brass instruments as playable patches inside your sampler host.
* Switches between articulations such as staccato, sustain, marcato, and swells from a single patch.
* Crossfades continuously between soft and loud dynamics using a MIDI controller or mod wheel.
* Applies mixer presets that set instrument balance and space for a full brass section.
* Streams samples from disk so large articulations load without filling all your RAM.
* Responds to velocity and expression input so phrasing follows how hard and how smoothly you play.
* Saves your patch and preset choices with the project so sessions reopen the way you left them.

## Why It's Useful

If you have ever tried to mock up a brass line with a general-purpose synth, you know the problem: sustained notes sound static and short notes sound like the same sample replayed. A dedicated library solves that by giving you separate recordings for each playing style, so a fast passage and a held chord both sound like a real player made them. That difference is what makes a demo pass as a sketch rather than a placeholder.

Arranging for brass is also slow when you have to build each section from individual solo players. Having section patches ready means you can write a four-part horn line and hear it balanced within minutes, then switch to solo instruments when a passage needs a single voice in front. The dynamic crossfade is the other big time saver, because shaping a crescendo with one controller beat drawing volume curves by hand every time.

Finally, brass is one of the easiest sections to get wrong in a mix. The included mixer presets give you a sensible starting balance and space, which means you spend your first hour writing instead of hunting for reverb settings. You can still adjust everything, but you are not starting from silence.

## Getting Started

1. Run the installer and point the content location at a fast internal SSD with at least 60 GB free.
2. Open your DAW, add a new instrument track, and load the sampler plugin that hosts the library.
3. In the sampler, add the Cinematic Studio Brass content folder to its library path and let it scan.
4. Load the full brass section patch first, then play a few notes and move your mod wheel to hear the dynamic crossfade.
5. Open the mixer preset menu inside the patch and pick the orchestral balance preset that matches your template.
6. Save the project, close it, and reopen it to confirm the patch and preset reload correctly.

## Common Tasks

**Write a short brass stab for a trailer hit.** Load the section patch, choose the staccato articulation, and play the chord at a high velocity. Shorten the note lengths in your piano roll so the cut is clean against the percussion.

**Shape a crescendo across two bars.** Set the patch to a sustained articulation, then draw a mod wheel curve in your DAW from low to high across the phrase. The library crossfades between dynamic layers instead of just raising volume.

**Switch from section to solo for a melody.** Keep the section patch on your chord track and add a second track with the solo trumpet or horn patch. Copy the melody line onto the solo track and adjust its mixer preset so it sits above the section.

**Balance the brass against the rest of the orchestra.** Open the mixer preset list in the patch and load the full-orchestra balance option, then trim the brass fader in your DAW to taste. Save the adjusted state as your own preset for reuse in the next cue.

## FAQ

### Can I use Cinematic Studio Brass without a DAW?
No, the library is a set of sampled instruments that must be loaded by a compatible sampler plugin inside a host application. You need a DAW or a standalone plugin host on Windows to play it.

### How much disk space does the full library take?
A complete install is roughly 60 GB, and you should keep extra headroom on the drive for project files and sampler caches. Installing to a slower mechanical drive works but can cause dropouts during dense passages.

### Does the library support keyswitches for articulation changes?
Yes, articulations can be switched with assigned keys on your MIDI keyboard or with MIDI CC messages from your DAW. The mapping is shown inside the patch interface so you can match it to your template.

### Can I use my own reverb instead of the built-in mixer presets?
Yes, the mixer presets are starting points and the dry signal can be routed to your own reverb chain. Many composers turn off the built-in space and send the brass to a shared hall reverb for a unified room.

## Notes

Cinematic Studio Brass is a product of Cinematic Studio Series. Windows, VST3, and any DAW or sampler names mentioned are trademarks of their respective owners. This page describes the library for Windows users and is not an official vendor publication.