# World Gen — Quiet World Simulator

## Project Overview
A single-file HTML/Canvas god game where you place terrain (land/sea) and creatures that interact in a living ecosystem. Aesthetic: liminal, quiet, Proteus-meets-zen-garden. LOTR elvish generative music.

## Architecture
- **Single file**: `index.html` — everything lives here (~1800+ lines)
- **Canvas 2D** rendering with 28px tile grid
- **Web Audio API** generative ambient music (elvish modal harmony)
- No build tools, no dependencies, no frameworks

## Creatures & Food Chain
| Creature | Terrain | Key | Role |
|----------|---------|-----|------|
| Fish | Sea | 3 | Schooling prey, feeds near shore |
| Bear | Land | 4 | Hunts deer+fish, evolves to elder at 3 kills |
| Deer | Land | 5 | Herd herbivore, alert→flee behavior |
| Raptor | Land | 6 | Pack hunter, flanking tactics |
| T-Rex | Land | 7 | Apex predator, intimidate→charge phases |
| Bronto | Land | 8 | Gentle giant, grazes, herds, stomps |
| Ptero | Flies | 9 | Soars over everything, dives for fish |
| Mega | Sea | 0 | Megalodon, circles then strikes fish |

### Key Mechanics
- **Elder Bears**: Bear eats 3 deer → 2x size, darker, aura, scar marks, hunts other bears
- **Raptor Packs**: 2+ raptors = wider hunt range, faster, flanking maneuvers; 4+ can take brontos
- **T-Rex Phases**: Intimidation (slow approach + roar) → Charge (burst speed)
- **Ptero Flight**: terrain: -1 means validTile accepts any non-void tile
- **Mega Deep Dives**: Temporarily goes semi-invisible, repositions underwater
- **Deer Alerts**: Freeze and face threat before fleeing (alert state)
- **Fish Boids**: Alignment + cohesion + separation schooling, feed near shore

## Code Structure
- **CSS/HTML** (~lines 1-230): Styles, vignette, grain, palette UI, overlay divs
- **Config** (~230-275): TILE=28, grid, colors, ANIMAL_TYPES with terrain/-1 for flyers
- **Animal class** (~277-900+): Constructor with state vars, utility methods (distTo, nearest, countNearby, flockCenter, tryMove, moveToward, moveAway, wander), update() with per-type AI, _finishMove() with state-based speeds
- **Animal draw** (~900-1100+): Per-type rendering (fish ellipse, bear with elder system, deer with antlers, raptor with tail, T-Rex with jaw/arms, bronto with neck/tail, ptero with flapping wings, mega shark shape)
- **Particles** (~1100+): Dust motes → fireflies at night
- **Tile rendering**: Void/land/sea with ocean waves (3 wave lines, caustics, shore foam)
- **Day/night cycle**: 120s period, dawn/day/dusk/night, vignette + fog
- **Audio** (~1400+): Elvish ambient — Aeolian modal pad, harp arpeggios, voice, horn, wind, ocean noise

## Conventions
- All state changes happen in `update()` per animal type
- `_finishMove()` handles smooth interpolation + terrain validation
- `validTile(gx, gy, terrain)` — terrain=-1 means any non-void (ptero)
- `hasAdjacentTerrain(gx, gy, type)` — used for shore detection
- Kill flash values: 0.5 (small), 0.8 (medium), 1.0+ (big kills)
- Hunger: 0=full, 1=starving; different thresholds per species
- Movement: `moveTimer` counts down, actions happen when <=0

## Audio System
- Key of E minor (Aeolian/Phrygian)
- 5-voice oscillator pad with slow chord progressions
- Harp with pre-composed melody fragments + pluck synthesis
- Elvish voice (layered osc + vibrato + formant bandpass)
- Distant horn (filtered sawtooth with pitch bend)
- Forest wind (2 noise layers)
- Ocean ambient (low-pass noise + wave rhythm LFOs + surf hiss)
- 5.5s convolver reverb (Rivendell hall)

## Things To Remember
- Everything is in ONE file — no splitting
- Keep the quiet/liminal aesthetic — muted colors, subtle effects
- Animal draw methods use canvas transforms (save/restore)
- Keyboard shortcuts: 1-5 original, 6-0 dinos, E/X erase
- Grid: 0=void, 1=land, 2=sea
