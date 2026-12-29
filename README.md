# TRaCK Billiards

LED lighting and pocket-sensing games for your pool table. Six light strips run under the rails, a sensor in every pocket knows when a ball drops, and everything is controlled from a web app on your phone or tablet.

This repository holds the firmware releases. The table checks here for updates.

---

## V111 — 5V and 12V strips, asked on first setup

**Firmware 111** · TRaCK Billiards controller

### Strips and power supply
- The **Setup check** now starts by asking which LED strips you have (**5V** or **12V**) and your power supply's rating in amps, the first time it runs. The table uses these to cap its brightness so the power supply and fuses stay safe.
- Tables that already saved their strip settings aren't asked again. You can still change them any time in **Settings → Setup check → Strip lengths**.
- Until a choice is saved, the table now starts at the safe **5V** setting. A 12V table runs dimmer until you pick 12V.

### Setup check tips
- The tips now use the names on the controller board and in the installation manual: power terminal, main fuse, rail sockets, pocket sockets and the pocket adapters.

### Updating
**Settings → Maintenance → Updates → Check for updates → Install V111.** Then reload the app page.

---

## V110 — Stripe gap color

**Firmware 110** · TRaCK Billiards controller

### Stripes effect
- New **Between the stripes** setting for the Stripes animation (Ball sunk and Hot Pocket), under **Settings → Game effects**:
  - **Rail:** the rail lighting shows between the stripes. This is how it worked before, and it stays the default.
  - **Off:** dark between the stripes, so the stripes stand out as moving bands.
  - **Custom:** pick a color for between the stripes, for example gold stripes with blue gaps.
- The stripe preview on that screen shows the gap color too.
- Your existing game effect settings carry over.

### Updating
**Settings → Maintenance → Updates → Check for updates → Install V110.** Then reload the app page.

---

## V109 — Tidier Lighting page

**Firmware 109** · TRaCK Billiards controller

### Lighting page
- **Fixed the layout on wide phones and small tablets in landscape.** The controls dropped below the table in a narrow column and left an empty space beside it. They now use the full width, and the two columns fit side by side on more iPads.
- **Removed the Mode, Balls sunk and Brightness boxes** under the table. The Mode card and the Brightness slider already show the same thing.

### Updating
**Settings → Maintenance → Updates → Check for updates → Install V109.** Then reload the app page.

---

## V108 — Color wheel

**Firmware 108** · TRaCK Billiards controller

### Color wheel
- **Lighting → Color** now has a color wheel. Drag anywhere on it and the table follows as you go.
- **Whiteness** slider: fades the color toward white. Brightness stays on its own slider.
- The wheel follows color changes made by Alexa or another phone.

### Your own preset colors
- The 8 color buttons are now presets you can set. Tap **Edit presets**, pick a color on the wheel, then tap a button to save that color there. Tap **Done** when finished.
- Presets are saved on the table, so every phone and iPad sees the same set, and they stay through updates.
- They start as the ball colors.

### Updating
**Settings → Maintenance → Updates → Check for updates → Install V108.** Then reload the app page so the new Color card shows.

---

## V107 — Steadier marks

**Firmware 107** · TRaCK Billiards controller

### Fixes
- **Called-shot marks no longer shimmer.** In Target Practice, the white cue-ball marks (and the cyan marks at the top of their pulse) could flicker whenever the table ran below full brightness. FastLED's temporal dithering is now off, so steady lights stay steady.

### Serial monitor
- The boot summary (`i` key) now shows where to find the app: the home network and address, "joining…", or the table's own network with the last Wi-Fi error.
- The Alexa line says whether Alexa has started yet.

### For builders
- `USE_LCD_LED_DRIVER` in `config.h` now defaults to 0 (FastLED's standard RMT driver). The experimental parallel LCD driver made the app sluggish.

Everything from V106 is included: Alexa voice control, and built-in home Wi-Fi for bench builds.

### Updating
**Settings → Maintenance → Updates → Check for updates → Install V107.**

---

## V102 — First release

**Firmware 102** · TRaCK Billiards controller (ESP32-S3)

### Lighting
- Solid, Breathe, Rainbow chase and Comet modes, any color, adjustable brightness.
- **Pocket celebration:** a ball dropping into any pocket sets off a burst of light on the rails beside it.

### Game Tracker (8-ball and 9-ball)
The table keeps score for a normal game. When a ball drops, the app asks who sank it and which ball. Nothing to tap on a miss.
- 8-ball: solids and stripes set automatically. An 8 on the break wins. An 8 on the break with a scratch loses.
- 9-ball: racks won carry over from rack to rack.
- 1–4 players. With 3 or 4 in 8-ball, it's teams.

### Arcade games
- **Call Shot:** the table calls a ball and a pocket. Hit both for 3 points, the pocket alone for 1. Optional shot timer.
- **Hot Pocket:** one pocket glows. Sink there for bonus points, then it jumps somewhere else.
- **Shot Clock:** a countdown that drains around the rails, from green to yellow to red. Extensions and new-rack reset included.
- **Party Mode:** the rails move to the beat of your music. Tap the tempo, pick a pattern, and spin the pocket roulette.
- **Target Practice:** lit targets circle the table. Sink a ball while a target touches the pocket. Called shots tell you where to put the cue ball for bonus points.

### Game effects
Choose the animation, color, speed and brightness for every game event: ball sunk, rack won, scratch, shot clock and more. Set each player's color.

### Setup check
A step-by-step check after installing:
- **Strip lengths:** set the LED count for each rail, the strip voltage and your power supply.
- **Rails, Rail order, Direction and Pockets:** fixes color-order mix-ups and sensor polarity automatically.

### Maintenance
- Live view of all six pocket sensors, with a flicker counter for lining them up.
- A **Fake ball** button for each pocket.
- Rail tests: Flash, RGB and Ends.
- System info: firmware version, Wi-Fi signal and frame time.

### Updates over Wi-Fi
**Settings → Maintenance → Updates** checks this page for new firmware and installs it from the app. There's no need to take the controller off the table. If a new version doesn't start properly, the table goes back to the previous one automatically.

---

## Updating

1. Open the app and go to **Settings → Maintenance**.
2. Tap **Check for updates**, then **Install**.
3. Keep the page open for about a minute. The rails fill blue while the update installs, then the table restarts.

Your phone needs internet during the update. If you're connected to the table's own network (TRaCK-Billiards), keep mobile data on.

**Upgrading to V100 from an earlier build:** V100 must be installed once over USB, with **Flash Size: 16MB** and **Partition Scheme: 16M Flash (3MB APP/9.9MB FATFS)**. Every update after that can be done from the app.

---

## Repository layout

```
firmware/
  latest.json              newest version, its download link, and release notes
  TRaCKBilliards_V100.bin  firmware files, one per release
```

`latest.json`:

```json
{
  "version": 100,
  "bin": "https://raw.githubusercontent.com/trackindustries/TRaCKBilliards/main/firmware/TRaCKBilliards_V100.bin",
  "notes": "First release."
}
```

---

© TRaCK Industries
