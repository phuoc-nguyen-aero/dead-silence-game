# Dead Silence 🫁👾

**A 3D horror game you play with your breath.** Built at the UB Hackathon (Fall 2026).

You're trapped in a sci-fi facility with a creature that hunts by sound. To escape, you reach four **breath stations** before time runs out and enter a code at each one, using only inhales and exhales picked up by your microphone. Run, bump into walls, or breathe at the wrong moment, and the creature hears you. One hit and you're dead.

---

## How it plays
- **Breath codes:** every letter is five breaths. `1` = inhale, `2` = exhale. The codes are shown on an in-game tablet.
- **Four stations:** walk up, press **E**, and breathe the code it asks for.
- **Sound is the threat:** sprinting and collisions make noise the creature tracks.
- **Fallback controls:** keys `1` / `2` stand in for inhale / exhale, and **M** toggles the mic.

## My role
- Designed the game concept: turning a breath-to-text accessibility prototype into a horror mechanic where breathing is both your input and your risk.
- Built the game in **Godot 4**: level layout, player controller, station interaction, noise system, creature behavior, and the breath-code input.

## Built on
- **Breath detection:** my teammate's model and protocol in [faisalkhan4k/dead-silence](https://github.com/faisalkhan4k/dead-silence). It classifies inhale/exhale in 50 ms audio windows and maps 5-breath codes to letters. That work is theirs; the game uses its code scheme.
- **Art:** [Modular SciFi MegaKit](https://quaternius.com) by Quaternius (CC0 public domain).
- **Optional creature voice:** ElevenLabs text-to-speech (needs your own API key in a local `.env`; no keys are included).

## Run it
1. Install **Godot 4.3+** (standard version, not .NET).
2. Get the project files (link in the team repo's README).
3. In Godot: **Import → `project.godot` → Import & Edit**, wait for the import, then press **F5**.
4. Plug in a headset mic. Or just use keys `1` / `2`.

## What I'd do next
- Calibrate the breath threshold per player at startup, so false triggers from background noise drop.
- Export a one-click Windows build.
- Playtest the difficulty curve (code length vs. timer).

## Lessons
Turning a noisy ML classifier into game input meant designing *around* its errors instead of hiding them. The keyboard fallback and mic toggle keep the game playable when detection misfires.
