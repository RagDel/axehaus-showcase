<p align="center">
  <a href="https://axehaus.pages.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo-light.svg" width="380" alt="Axehaus">
    </picture>
  </a>
</p>

<p align="center"><b>Design an electric guitar in your browser, and hear what every change does.</b></p>

<p align="center"><a href="https://axehaus.pages.dev"><b>Open Axehaus → axehaus.pages.dev</b></a><br>
Free · No account · Nothing to install · Desktop and phone</p>

https://github.com/user-attachments/assets/30dcfac5-bd80-4433-901b-07bb33352770

<p align="center"><sub>Trailer, 1:56, with sound · <a href="video/axehaus-trailer-1080p.mp4">1080p file</a></sub></p>

Axehaus puts a detailed 3D guitar in front of you and lets you change it. Drag a pickup, swap the wood, stretch the neck, retune a string. The guitar changes as you do it, and you can play it at any moment.

## Why use it

- **Explore ideas before you build or order.** Try combinations of look, size and sound in minutes, while changing your mind is still free.
- **Learn what the parts do.** Move a pickup towards the neck, roll off a tone knob or loosen a string, and hear the difference straight away.
- **See what it might cost.** The parts list follows your design, with real shop prices and links.
- **Talk to a builder with something in hand.** Print a sheet with your measurements, materials and the questions that are still open.

## What you can do

| | |
|---|---|
| **Look** | Pick one of twelve complete skins, or choose woods, finish, metalwork, pickup covers and knobs one by one |
| **Size** | Set pickup positions, scale length, neck width and string spacing. Axehaus shows what fits and explains what does not |
| **Sound** | Switch pickups, go from clean to mild drive, turn the volume and tone knobs, change tuning and string gauge |
| **Compare** | Hear the original and your version take turns on the same notes |
| **Play** | Tap strings, pick chords and strum, or let the guitar play one of three songs by itself |
| **Take apart** | Pull the guitar into its named parts, then put it back together |
| **Keep** | Save designs in your browser, download a picture, or move a design to another device |

![Six of the twelve skins: silver burst, toxic crackle, violet shift, gold top, blood fade and arctic white](images/skins.jpg)

### Hear your choices

The sound is calculated from the design itself: where the pickups sit, how long and how tight the strings are, how the knobs are set. If a string gets too slack for its tuning, Axehaus tells you and offers a fix. You can play chords and make some music, but this is a design tool, not a rhythm game.

![The guitar from the player's view, with the sound controls open](images/sound.jpg)

### Look inside, and at the bill

![The guitar taken apart into named parts, next to a list of parts with prices](images/parts-and-prices.jpg)

## How it is made

| | |
|---|---|
| **3D model** | Built in **Blender** with Python scripts, starting from CAD templates of a short-scale guitar |
| **In the browser** | **Three.js** with custom wood and finish shaders. It draws only when something changes |
| **Sound** | A string and pickup simulation written for this project, running in the Web Audio API. No recorded samples |
| **App** | Plain JavaScript modules and **Vite**, with no framework and no server code |
| **Hosting** | Static files on **Cloudflare Pages** |

**The process.** It began as a set of still renders of one guitar, then became something you could touch. The rules of the instrument (sizes, tension, what fits) live apart from the graphics and the sound, so all three always agree. After that, most of the work was taking things away: repeated reviews against a 12-point usability checklist cut the controls on the first screen from 68 to 30.

**Testing.** More than 60 automated tests cover fret positions, string tension, pitch and timing, and 45 browser checks cover real use, from the first visit to phone screens.

**The trailer** is the real app, drawn one frame at a time, and its guitar is the app's own sound engine.

## Good to know

- The sound is a simulation for comparing settings. A finished guitar will sound different.
- The printed sheet is a starting point for a conversation with a builder, not a fabrication plan.
- Prices are dated listings from one European shop, and the fit of parts is not verified.
- Axehaus needs a browser with WebGL 2. It has been tested mainly in Chrome.

---

This is a showcase. The source code is in a private repository.

Solo-directed, AI-assisted development by [RagDel](https://github.com/RagDel).
