# CryptoRunner

CryptoRunner is an engaging and simple runner game where the player navigates through obstacles. The goal is to run as far as possible without colliding with obstacles. Built using basic HTML, CSS, and JavaScript, it's a fun project showcasing core web development skills.

## 🎮 Features

- **Dynamic Gameplay**: The game challenges players with increasing difficulty
- **Simple Controls**: Easy to learn, use arrow keys or WASD to control the runner
- **Collect Coins**: Earn coins by collecting them during gameplay
- **Save Me Feature**: Spend 100 coins to revive and continue playing
- **Upgrades**: Enhance your character with shield and booster upgrades
- **Achievements**: Unlock various achievements by completing challenges
- **Responsive Design**: Works seamlessly across devices
- **Local Storage**: Your progress is saved automatically

## 🔗 Play the Game
You can play CryptoRunner directly via this link:  
[CryptoRunner Game](https://crypto-runner.vercel.app/)

## 🛠️ Built With
- **HTML**: Structure of the game interface
- **CSS**: Styling and animations
- **JavaScript**: Game mechanics, obstacle generation, and user interaction
- **Ethers.js**: Blockchain integration for crypto features
- **Howler.js**: Sound management

## 🚀 Local Setup

### Prerequisites
- Python 3.x (for local development server)

### Installation & Running

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CryptoRunner-main
   ```

2. **Navigate to the game directory**
   ```bash
   cd Cgg_game
   ```

3. **Start a local server**
   
   For Python 3:
   ```bash
   python -m http.server 8000
   ```
   
   Or for Node.js:
   ```bash
   npx http-server -p 8000
   ```

4. **Open in browser**
   ```
   http://localhost:8000
   ```

## 🎮 How to Play

### Controls
- **W / ↑**: Jump over obstacles
- **A / ←**: Move left
- **S / ↓**: Slide under obstacles
- **D / →**: Move right
- **ESC**: Pause game

### Gameplay
1. **Start the game**: Click the "Play" button
2. **Avoid obstacles**: Jump over or slide under barriers
3. **Collect coins**: Gather coins as you run
4. **Upgrade**: Spend coins in the store to improve shield and booster
5. **Achievements**: Unlock achievements by reaching milestones

### Save Me Feature
When you die, you can:
- **Spend 100 coins** to revive and continue
- **End the game** to save your score

### Debug Panel (Development)
The game includes a debug panel in the bottom-right corner with:
- **Coin Display**: Shows current coin count in gold
- **Set Coins**: Input field to set exact coin amount
- **Reset to 0**: Reset coins to zero
- **Add 1000**: Add 1000 coins instantly
- **Refresh**: Reload the page
- **Clear All**: Clear all game data

## 🎯 Game Mechanics

- **Score**: Increases continuously as you run
- **High Score**: Your personal best is saved
- **Coins**: Used for upgrades and reviving
- **Shield**: Temporarily protects you from obstacles
- **Booster**: Increases speed and score multiplier
- **Difficulty**: Gradually increases with your score

## 📂 Project Structure

```
CryptoRunner-main/
├── Cgg_game/
│   ├── assets/
│   │   ├── audio/        # Game sounds and music
│   │   ├── bg/           # Background images
│   │   ├── fg/           # Foreground images
│   │   ├── fonts/        # Custom fonts
│   │   ├── gui/          # UI elements
│   │   └── sprites/      # Character and obstacle sprites
│   ├── scripts/
│   │   ├── game.js       # Main game logic
│   │   ├── vars.js       # Game variables
│   │   ├── loader.js     # Asset loading
│   │   ├── walletConnect.js  # Wallet integration
│   │   └── yandexScripts.js  # Yandex SDK integration
│   ├── index.html        # Main game file
│   └── style.css         # Game styles
└── README.md
```

## 🐛 Recent Fixes

- ✅ Fixed "Save Me" button functionality
- ✅ Added local fallback for `saveMe()` function
- ✅ Improved coin management with debug panel
- ✅ Added ability to set custom coin amounts
- ✅ Fixed blockchain integration to handle missing MetaMask

## 🎓 Tips

- Collect coins to purchase upgrades
- Use shield strategically when you see multiple obstacles
- Save 100 coins to revive when you die
- Upgrade shield and booster in the store for better performance
- Check your achievements to track your progress

## 📝 Notes

- All game data is stored in browser localStorage
- Wallet connection requires MetaMask or compatible wallet
- The debug panel is available for development and testing

