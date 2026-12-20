# TNMOC - Computing History in Blender

**Explore the machines that shaped the history of computing, one signal at a time.**

What happens inside an Enigma when you press a key? How can a glowing gas-discharge tube perform arithmetic? And how can a computer store information using sound waves?

This repository contains the editable Blender projects created for Part 2 of my documentary series about [The National Museum of Computing (TNMOC)](https://www.tnmoc.org/) at Bletchley Park, UK. The series is available in Hungarian, with the English edition of Part 2 in preparation.

I'm sharing these projects so that anyone interested in computing history, electronics, engineering or 3D animation can explore the scenes, study the mechanisms and build upon them.

## Watch the documentary series

Choose your preferred language. The Blender projects and their documentation are in English, regardless of which version of the film you watch.

| Language | YouTube channel | Part 1: Museum tour | Part 2: How the machines work |
| :--- | :--- | :--- | :--- |
| English | [Kris On The Road \| Tech + Travel](https://www.youtube.com/@krisontheroadtravel) | [Watch Part 1](https://www.youtube.com/watch?v=5VhwnVkTMqo) | **Coming soon** |
| Magyar (Hungarian) | [Kris – Tech & Utazás](https://www.youtube.com/@krisontheroadHU) | [Watch Part 1 / 1. rész](https://www.youtube.com/watch?v=2rfMF2gHRIA) | [Available now / 2. rész](https://www.youtube.com/@krisontheroadHU/videos) |

Part 1 takes you through the museum. Part 2 explores how the Enigma, Bombe, WITCH and EDSAC work, using original museum footage and the 3D animations shared here. Each episode can be watched independently.

## The projects

The previews below are rendered frames from the educational animations.

### Enigma & Bombe

| Enigma encryption machine | British Bombe - drum contacts |
| :---: | :---: |
| ![Blender render of the Enigma machine, with keyboard, lampboard and plugboard](assets/enigma.webp) | ![Blender render showing the electrical contacts on a British Bombe drum](assets/bombe.webp) |

[`enigma-bombe.blend`](enigma-bombe.blend)

Explore the electrical and mechanical principles behind Enigma encryption and the British Bombe, including:

- Rotor wiring, stepping and the double-stepping mechanism
- The plugboard and reflector
- Known-plaintext assumptions (cribs) and their connection networks (menus)
- The Bombe's rotating drums, electrical search and candidate checking

### WITCH - Harwell Dekatron Computer

![Blender visualisation of a Dekatron counting tube and its G1 and G2 guide-electrode control pulses](assets/witch.webp)

[`witch.blend`](witch.blend)

Discover how a decimal computer can store and manipulate numbers using glowing gas-discharge tubes:

- Dekatron construction, counting and control pulses
- Decimal digit storage and transfer
- Addition, carry propagation and multiplication
- Relay-based control and paper-tape programming

### EDSAC - Acoustic delay-line memory

![Blender cutaway visualisation of an EDSAC acoustic delay line, showing a timed pulse sequence and the electronic return path](assets/edsac.webp)

[`edsac.blend`](edsac.blend)

Follow the journey of information through an acoustic memory system:

- Piezoelectric conversion between electrical signals and ultrasonic waves
- Mercury delay lines and timed pulse sequences
- Signal regeneration and recirculation
- Reading, writing and organising information into words

## Getting started

1. Download the project files from this repository or its Releases page, if available.
2. Open the desired `.blend` file in a compatible version of [Blender](https://www.blender.org/download/).
3. Explore the scenes, collections and timeline markers. Select a scene or frame range to preview or render.
4. Check the render output directory before starting a render. Output paths are relative to the project folder (`//renders/`).

The project documentation and explanatory labels are in English. Historical German lettering, rotor designations and the synthetic Enigma message have been retained.

> **Font note:** The Enigma & Bombe project uses Bahnschrift. If the font is missing on your system, relink a locally installed copy or substitute a suitable font. The font is not distributed with this repository, and substitution may affect text layout.

The files are standalone, editable Blender projects. The original generation scripts, external subtitles, finished documentary footage and music are not included.

## Historical accuracy

These animations are educational visualisations of historical engineering principles, rather than exact engineering replicas or complete hardware emulators.

The Enigma example uses a synthetic message and an illustrative Bombe search. The WITCH and EDSAC projects simplify selected physical details and timing so that processes normally invisible to the human eye can be followed more easily.

## Historical and technical references

**Enigma & Bombe**

- [Crypto Museum - Enigma working principles](https://www.cryptomuseum.com/crypto/enigma/working.htm)
- [Crypto Museum - Enigma wiring](https://www.cryptomuseum.com/crypto/enigma/wiring.htm)
- [TNMOC - Bombe description](https://www.tnmoc.org/bh-10-bombe-description)
- [TNMOC - Menus and cribs](https://www.tnmoc.org/bh-16-menus-and-cribs)
- [TNMOC - The Bombe rebuild project](https://www.tnmoc.org/bh-7-the-rebuild-project)

**WITCH**

- [Computer Conservation Society - An Electronic Digital Computor Using Cold Cathode Counting Tubes for Storage (1951)](https://www.computerconservationsociety.org/witch5.htm)
- [Computer Conservation Society - Faster Than Thought, Chapter 9: The Harwell Computer (1953)](https://www.computerconservationsociety.org/Witch13.htm)
- [TNMOC - Harwell Dekatron / WITCH](https://www.tnmoc.org/witch)

**EDSAC**

- [University of Cambridge - EDSAC statistics](https://www.cl.cam.ac.uk/events/EDSAC99/statistics.html)
- [TNMOC - EDSAC](https://www.tnmoc.org/edsac)
- [TNMOC - Delay line storage in EDSAC: Pick your poison](https://www.tnmoc.org/notes-from-the-museum/2020/3/31/delay-line-storage-in-edsac-pick-your-poison)

## Contributions

Corrections, historical insights and improvements are welcome. If you spot a technical or historical detail that could be improved, please open an issue and include a supporting reference where possible.

## Licence

Copyright © 2026 GG Digital Innovators Ltd.

The original 3D models and animations in this repository are licensed under the [Creative Commons Attribution 4.0 International Licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to share and adapt the material, including for commercial purposes, provided that you give appropriate credit, link to the licence and indicate whether changes were made.

Suggested attribution:

> 3D models and animations by **Kris – Tech & Utazás** (© GG Digital Innovators Ltd), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) - [English channel](https://www.youtube.com/@krisontheroadtravel) / [Hungarian channel](https://www.youtube.com/@krisontheroadHU).

See the [LICENSE](LICENSE) file for the full licence text. Third-party assets, including externally referenced fonts, remain subject to their own licences and are not covered by this licence.

## Acknowledgements

Thank you to The National Museum of Computing for the opportunity to film these remarkable machines, and to the engineers, volunteers and computing historians who keep their stories and technology alive.

**Kris** | [Tech + Travel (English)](https://www.youtube.com/@krisontheroadtravel) · [Tech & Utazás (Magyar)](https://www.youtube.com/@krisontheroadHU)
