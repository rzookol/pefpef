
[![Support my work](https://img.shields.io/badge/PayPal-Support%20my%20work-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/rzookol)

Author:       Michal Zukowski

Requires:     MorphOS 3.x

<img width="1774" height="887" alt="Pistolet i roztrzaskane jabłko" src="https://github.com/user-attachments/assets/67f735e1-4c46-4bbb-a5dd-e0c0bf689148" />

PEFPEF
======

PEFPEF runs classic Macintosh games and applications on MorphOS using
the PEFBridge compatibility layer. PowerPC code runs natively, while
supported 68k applications use the emulator built into MorphOS.

Highlights
----------
- Support for classic Mac OS applications and selected Carbon software.
- PEF loading, CFM libraries and embedded application libraries.
- QuickDraw graphics, windows, menus, keyboard and mouse input.
- OpenGL/AGL, RAVE and DrawSprocket compatibility.
- AHI audio output and selected QuickTime services.
- Case-insensitive file lookup and optional CD image support.
- Display modes with 8-bit, 16-bit and 32-bit colour.

Installation
------------
Extract the package into a drawer. Keep each Macintosh application's
original data files, libraries and folder structure together. Preserve
resource forks, including .rsrc and .finf directories when present.
Applications that save preferences or games need a writable drawer.
Hardware-accelerated OpenGL requires a supported graphics card and driver.
In most cases install game in Basilisk2 or Sheepshaver and copy data to
the host filesystem.

Usage
-----
Open a Shell in the application's drawer and run

  path/to/pef-runner "Application name"

Optional settings

  path/to/pef-runner "Application name" --macos-version 9.2
  path/to/pef-runner "Application name" --cd-image "disc.bin"

Replace path/to/pef-runner with the location of the supplied executable.


Application compatibility
-------------------------
Compatibility is still under development. Support for Mac OS APIs,
Carbon, QuickTime and 3D graphics is incomplete. Applications may show
graphics or sound issues, fail to start, or require unavailable services.
The following games have been reported running. Compatibility varies
between applications; graphics, sound or input issues may remain.

- Bonkheads Deluxe
- Duke Nukem 3D Demo PPC
- StarCraft Demo/Starcraft
- Warcraft III Demo
- Total Immersion Racing Demo
- WipeOut 2097
- Tomb Raider III Demo
- Tony Hawk Demo
- Quake
- Oni Demo
- Total Annihilation Demo
- Links LS 2000
- Madden NFL 2000


Partially working
-----------------
- Rayman 3 Demo - Rayman is black, loading is slow
- Shogo/Shogo Demo - graphics issues have been reported.
- LightWave / Modeler - interface and basic interaction work;
  functionality is incomplete.
- Kawasaki Jet Ski Demo
- Creep Night
- Toast Deluxe 4.1.3 - interface only; disc writing is not verified.
- Speedometer
- Driver demo (slowness)
- Warcraft 2 (graphics issues)


Other games may also work

<img width="640" height="502" alt="obraz" src="https://github.com/user-attachments/assets/9310e914-5744-428c-98c2-eb3e970a9a19" />

<img width="512" height="396" alt="obraz" src="https://github.com/user-attachments/assets/204d5b11-5792-4a59-a7da-51d30df91dba" />

<img width="600" height="468" alt="obraz" src="https://github.com/user-attachments/assets/fd0a2ea2-afd0-456a-b917-93c2fd359f33" />

<img width="610" height="467" alt="obraz" src="https://github.com/user-attachments/assets/f4e71b9f-b38e-4f5a-bc29-13ba742867d2" />



.
