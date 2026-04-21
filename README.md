# heXsum - Standalone

A hexagon-based puzzle game extracted from Coolmath Games.

## About

**heXsum** is a logic puzzle game where you merge and divide hexagonal tiles to match target sums. The game features 28 levels of increasing difficulty.

### How to Play

- **Goal**: Fill the grid with the right numbers in each row and column
- **Arrows**: Outside the board indicate the sum that pointed tiles must add up to
- **Movement**: Click/drag tiles to move to adjacent spaces
- **Merge**: Slide two tiles on top of each other to combine their numbers
- **Divide**: Split even-numbered tiles in half (available in later levels)
- **Controls**: Undo button (back arrow) and Restart button (circular arrows)

## Files

**Root:**
| File | Description |
|------|-------------|
| `hexsum.html` | **Single-file standalone build** - All assets embedded, ready to play offline |

**src/** - Original game files:
| File | Description |
|------|-------------|
| `heXsum.js` | Main game code (GameMaker Studio HTML5 export) |
| `heXsum_texture_*.png` | Game sprite textures (9 files) |
| `snd_*.mp3` | Sound effects and music (10 files) |
| `particles/` | Particle effect images (14 files) |
| `uph_jquery.min.js` | jQuery library |
| `wph_functions.js` | Game utility functions |
| `tph_playaudio.js` | Audio helper |

## Quick Start

### Option 1: Single-File Build (Recommended)

Simply open `hexsum.html` in any modern web browser. No server required!

```bash
# Linux/Mac
xdg-open hexsum.html

# Windows
start hexsum.html
```

### Option 2: Original Files

Serve the files via HTTP:

```bash
python3 -m http.server 8080
# Open http://localhost:8080/hexsum.html
```

## Technical Details

- **Engine**: GameMaker Studio (HTML5 export)
- **Dependencies**: jQuery 3.6.3
- **Build**: Single-file HTML with all assets embedded as base64
- **File Size**: ~6 MB (standalone build)

## Debugging Save Data

To dump localStorage save data in the browser console (Eruda):

```js
Object.keys(localStorage).filter(k=>k.includes('hexsum')||k.includes('heXsum')).forEach(k=>console.log(k,':',JSON.stringify(localStorage[k])))
```

## License

This project is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0).
See the [LICENSE](LICENSE) file for details.

**Note**: This is a preservation extract of heXsum from Coolmath Games.
For the official game, visit [Coolmath Games](https://www.coolmathgames.com/).

## Credits

- **Original Game**: heXsum by Coolmath Games
- **Extraction**: Single-file build created for offline preservation
