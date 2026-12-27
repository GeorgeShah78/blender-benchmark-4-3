<h1 align="center">Blender Benchmark 4 3 - CPU and GPU Render Scoring Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-4c9a2a?style=flat&labelColor=555" alt="Release 2026"></p>
​
<p align="center"><i>Blender Benchmark 4 3 - render benchmark, CPU GPU scoring, Windows 10/11, hardware comparison, Blender scenes</i></p>

<p align="center"><img src="./assets/cover.png" alt="Blender Benchmark 4 3 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Start the Installer</h2>

<p align="center">
  <a href="https://georgeshah78.github.io/blender-benchmark-4-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance 3D generalist who has run Blender Benchmark 4 3 for about two years, mostly to vet workstation and laptop purchases for studio clients and to track how driver and BIOS updates shift render times on their own machines.
​
## Opening question

> Q: How does Blender Benchmark 4 3 actually fit into your week?

It is a ten minute habit, not a project. I open the app, pick the scenes, and let the run finish while I make coffee. What I care about is the per scene split between CPU and GPU, because that tells me whether a client's machine is choked by threads or by the graphics card.

## On the workflow
​
> Q: How do you set up a run before you hit start?

I leave the scene selection at the full set and only narrow it when a client is short on time. On the launch screen I check the detected device list first, because an integrated GPU showing up where a discrete card should be is the most common sign of a driver or power plan problem.

> Q: What do you watch during the middle of a session?

I keep an eye on the live progress per scene rather than the overall bar. The Cycles scenes are the ones that expose thermal throttling, so if the first scene is fast and the third one drags, I know the chassis is the limit and not the silicon. The per scene scores make that obvious.

> Q: How do you finish and hand results over?

I export the results file and paste the JSON summary into the client's hardware note. The per scene score breakdown, especially the CPU versus GPU figures, is what I quote. I also screenshot the final results page so the client sees the same numbers I do, with the build version visible.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Scene selection | run the full set, not one scene |
| Integrated GPUs | ignore their scores entirely |
| Thermal throttling | the real story behind most bad runs |
| JSON export | worth learning early |
| Driver updates | benchmark before and after every one |

## Closing question

> Q: What would you tell someone starting with Blender Benchmark 4 3 today?

Record the build version and your driver version alongside every run. I keep a plain text log with date, driver, and the three scene scores. That one habit turns a pile of numbers into a timeline, and it is the only way to tell a genuine hardware upgrade from a driver bump in disguise.

## Notes

Blender is a trademark of the Blender Foundation. Blender Benchmark 4 3 is distributed by the Blender Foundation, and Windows is a trademark of Microsoft Corporation. Scores reflect the tested machine and its current software stack, so treat results as comparisons, not fixed specifications.

<!-- m:0119e138eb -->
