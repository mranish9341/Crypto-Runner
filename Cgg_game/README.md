# CryptoRunner Game

A fun, engaging endless runner game with blockchain integration and achievements.

## 🎮 Quick Start

1. **Run the server** (from this directory):
   ```bash
   python -m http.server 8000
   ```

2. **Open in browser**:
   ```
   http://localhost:8000
   ```

## 🎯 Game Features

### Core Gameplay
- **Endless Runner**: Avoid obstacles, collect coins
- **4 Controls**: Jump (W/↑), Move left (A/←), Slide (S/↓), Move right (D/→)
- **Score System**: Score increases as you run
- **High Score**: Personal best is tracked

### Coins & Economy
- **Collect Coins**: Pick up coins during gameplay
- **Spend Coins**: Use 100 coins to revive when you die
- **Upgrades**: Purchase shield and booster upgrades in store
- **Storage**: Coins saved in browser localStorage

### Save Me Feature
When you die in the game:
- **Cost**: 100 coins
- **Benefit**: Revive and continue playing with temporary shield
- **Alternative**: End game to save your score

### Debug Panel
Bottom-right corner debug tools:
- **Set Coins**: Input exact amount you want
- **Reset to 0**: Clear all coins
- **Add 1000**: Quick add 1000 coins
- **Refresh**: Reload page
- **Clear All**: Remove all game data

## 🛠️ Technical Details

### Files Structure
```
Cgg_game/
├── index.html          # Main entry point
├── style.css          # Game styles
├── scripts/
│   ├── game.js        # Core game logic and mechanics
│   ├── vars.js        # Game variables initialization
│   ├── loader.js      # Asset and sound loading
│   ├── walletConnect.js  # MetaMask/wallet integration
│   └── yandexScripts.js  # Yandex SDK integration
└── assets/
    ├── audio/         # Sound effects and music
    ├── sprites/       # Game characters and obstacles
    ├── bg/            # Background layers
    ├── fg/            # Foreground layers
    ├── gui/           # UI buttons and elements
    └── fonts/         # Custom fonts
```

### Key Variables (localStorage)
- `highScore`: Best score achieved
- `myCoins`: Total coins earned
- `jumps`: Total jump count
- `deaths`: Total death count
- `slides`: Total slide count
- `shieldLevel`: Shield upgrade level (1-4)
- `boosterLevel`: Booster upgrade level (1-4)

### How It Works
1. **Asset Loading**: PxLoader loads all images and sounds
2. **Canvas Rendering**: HTML5 canvas for graphics
3. **Game Loop**: RequestAnimationFrame for smooth 60fps gameplay
4. **Collision Detection**: Rectangle-based hit detection
5. **Procedural Generation**: Random obstacles spawn ahead

## 🐛 Development

### Testing Coin Management
Use the debug panel (bottom-right):
1. Click "Reset to 0" to start fresh
2. Click "Add 1000" to test upgrades
3. Or use "Set Coins" to input specific values

### Testing Save Me
1. Get some coins (use debug panel)
2. Die in the game
3. Click "Save Me!" button
4. Should revive if you have 100+ coins

## 🎓 Tips for Players

- **Early Game**: Focus on collecting coins
- **Mid Game**: Upgrade shield for safety
- **Late Game**: Upgrade booster for high scores
- **Strategy**: Save 100 coins for revive chance
- **Achievements**: Check achievements section for goals

## 📝 Notes

- Server required for asset loading (CORS)
- Works offline after initial load
- Data persists in browser
- Wallet connection optional (blockchain features)




