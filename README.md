# Kip's Quest

An original 2D platformer in the spirit of classic 16-bit side-scrollers: power-ups, coins,
secrets, nine world maps, fortresses, airships and castle bosses. All characters, art, music and
levels are original.

Kip must cross nine worlds, win back the eight crown jewels and take the Comet Crown
from Baron Bramble.

<p>
<img src="img/story-intro.png" width="256" alt="The story: the comet falls">
<img src="img/map1.png" width="256" alt="World 1 map">
<img src="img/boss1.png" width="256" alt="World 1 castle boss">
</p>
<p>
<img src="img/secret1.png" width="256" alt="A secret course">
<img src="img/gondola.png" width="256" alt="Gold Gondola">
<img src="img/smap4.png" width="256" alt="World 4 map with its secrets">
</p>

## Play

- **In the browser:** https://lambdast.itch.io/kips-quest or https://davidgonzalezh.github.io/kip-quest-play/ (also on phones and tablets, with touch buttons).
- **Windows:** download `KipQuest-1.0.0-windows.zip` from [Releases](../../releases/latest), unzip it and run `KipQuest.exe`. Nothing to install. It needs the Microsoft Edge WebView2 Runtime, which comes with Windows 10 and 11.
- **Browser, offline:** download `kip-quest-1.0.0.html` from [Releases](../../releases/latest) and open it in Chrome, Edge or Firefox.

Progress is saved by itself, in one of five files.

## Controls

The Windows and browser versions save progress by themselves, in one of five files (START opens FILE SELECT; an empty file starts a new game, COPY FILE and ERASE FILE manage them, and on a used file SELECT erases it and X copies it). Star gems and secret finds go into the save the moment Kip takes them: a lost life, a lantern respawn or quitting never takes them back, and only a game over resets them. Sound, graphics and unlocks are shared by every file.

| Action | Keyboard | Gamepad | Touch |
| --- | --- | --- | --- |
| Move / climb / crouch / enter logs | Arrow keys or WASD | D-pad or stick | D-pad |
| Jump / swim / flutter / fly | Z, Space or K | B / A | JUMP |
| Run, throw sparks, spin, carry shells, punch on a trellis; on the map: open the satchel | X, Shift or J | Y (left face button) | RUN |
| Twirl hop (a spinning jump; a big Kip breaks crates) | V or L | X (top face button) | TWIRL |
| Pause in a course (CONTINUE only; in a course already cleared also EXIT TO MAP and TITLE SCREEN), map menu on the map (SATCHEL, WORLD CHECKLIST, TITLE SCREEN, BACK), confirm | Enter, P or Esc | START | PAUSE (MENU on the map) |
| Choose the pouch item: in the satchel on the map, and in a course (the items that only work on the map are skipped) | Q / E | L / R | ITEM L / ITEM R |
| Use the pouch item: it floats down in a bubble (on the map: the world checklist) | C or Backspace | SELECT | USE (LIST on the map) |
| Back to the title screen (jump asks QUIT TO TITLE?, jump again saves and quits) | TITLE SCREEN in the pause or the map menu; on the map also C, then ↓ | START: TITLE SCREEN; on the map also SELECT, then ↓ | PAUSE / MENU: TITLE SCREEN; on the map also LIST, then ↓ |
| Mute | M | | |


## Copyright

Copyright (c) 2026 David Gonzalez. All rights reserved. See [LICENSE](LICENSE).
