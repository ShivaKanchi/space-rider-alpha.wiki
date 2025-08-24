# 🚀 Space Rider Alpha - Complete Wiki

## 🎮 Getting Started

### Quick Play
1. Visit [Play Space Rider Alpha](https://shivakanchi.github.io/space-rider-alpha/)
2. Click "Start Game"
3. Survive and destroy asteroids for points

### Controls
**Desktop**: `WASD`/Arrow Keys (move), `Spacebar`/Click (shoot), `Escape` (pause)
**Mobile**: Drag (move), Tap (shoot), Pause button

### Game Mechanics
- **10 points** per asteroid destroyed
- **Speed increases** every 30 seconds
- **Auto-pause** when switching tabs
- **High score** saved locally

## 🛠️ Development Setup

### Installation
```bash
git clone https://github.com/yourusername/space-rider-alpha.git
cd space-rider-alpha
python -m http.server 8000  # or npx serve .
```
Open `http://localhost:8000`

### Project Structure
```
├── js/game.js          # Core game logic
├── css/styles.css      # Styling
├── index.html          # Main page
└── assets/models/      # 3D models
```

## 📋 API Reference

### Core Functions
- `startGame()` - Initialize new game
- `pauseGame()` - Pause current game
- `gameOver()` - End game and show results
- `spawnAsteroid()` - Create new asteroid
- `shootBullet()` - Fire projectile
- `update()` - Main game loop

### Key Variables
- `isGameOver` - Game state flag
- `isPaused` - Pause state flag
- `score` - Current score
- `gameSpeed` - Current difficulty multiplier
- `spaceship` - Player 3D model
- `asteroids[]` - Active asteroids array
- `bullets[]` - Active bullets array

## 🎯 Gameplay Tips

### Strategies
- **Stay mobile** - constant movement avoids collisions
- **Shoot frequently** - unlimited bullets
- **Use screen edges** carefully
- **Learn patterns** - asteroids have predictable movement

### Scoring
- Focus on **survival time** over aggressive shooting
- **Early game** is easier - build score foundation
- **Late game** requires precise movement

## 🔧 Contributing

### Bug Reports
Include: browser version, steps to reproduce, expected vs actual behavior

### Feature Requests
Describe: the feature, why it's valuable, how it might work

### Pull Requests
1. Fork repository
2. Create feature branch
3. Test thoroughly
4. Submit PR with clear description

### Areas Needing Help
- **3D Artists** - models, textures
- **Sound Designers** - effects, music
- **Developers** - features, optimization
- **Testers** - cross-platform testing

## ⚡ Performance Optimization

### Browser Settings
- Enable **hardware acceleration**
- Close unnecessary tabs
- Use **latest browser version**

### Game Settings
- Lower **asteroid spawn rate** for slower devices
- Reduce **star count** if needed
- Disable **anti-aliasing** on mobile

### Development Tips
- Use `requestAnimationFrame` for smooth animation
- Minimize object creation in game loop
- Reuse geometries and materials
- Profile with browser DevTools

## 🌐 Browser Compatibility

| Browser | Version | Status |
|---------|---------|--------|
| Chrome  | 80+     | ✅ Full |
| Firefox | 75+     | ✅ Full |
| Safari  | 13+     | ✅ Full |
| Edge    | 80+     | ✅ Full |
| Mobile  | iOS 13+/Android 8+ | ✅ Full |

**Requirements**: WebGL 2.0, ES6 support

## 🐛 Troubleshooting

### Common Issues

**Game won't load**
- Check browser WebGL support
- Disable ad blockers
- Clear browser cache

**Poor performance**
- Close other tabs
- Enable hardware acceleration
- Try different browser

**Touch controls not working**
- Ensure touch events enabled
- Try different mobile browser
- Check for conflicting gestures

**Model not appearing**
- Check network connection
- Verify GLTF file integrity
- Look for console errors

### Debug Mode
Open browser console (`F12`) to see detailed error messages and performance metrics.

## 📞 Support

- **Email**: shivakanchi111@gmail.com
- **Issues**: GitHub Issues tab
- **Discussions**: GitHub Discussions

---

*Complete wiki for Space Rider Alpha - Last updated December 2024*