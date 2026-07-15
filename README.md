# Pong Game 🎮

A modern, interactive implementation of the classic Pong game built with vanilla HTML5, CSS3, and JavaScript. Play against an intelligent computer opponent in this timeless arcade game.

## 🎯 Features

- **Player vs Computer Gameplay**: Challenge the AI opponent with intelligent ball tracking
- **Dual Control Methods**: 
  - Mouse tracking for smooth paddle control
  - Arrow keys (↑↓) for keyboard control
- **Real-time Physics**:
  - Realistic ball bouncing and collisions
  - Ball spin mechanics based on paddle hit position
  - Progressive difficulty with speed increase on each rally
- **Dynamic Scoring System**: Automatic score tracking and updates
- **Responsive Design**: Adapts seamlessly to different screen sizes
- **Modern UI**: 
  - Beautiful gradient backgrounds
  - Glowing effects and animations
  - Smooth button interactions
- **Game Controls**:
  - Start/Restart button for easy game initialization
  - Reset Score button to start fresh

## 🚀 Quick Start

### Play Online
Simply open `index.html` in any modern web browser to start playing immediately.

### Local Setup
1. Clone the repository:
```bash
git clone https://github.com/mahmadv3101-cpu/pong-game.git
cd pong-game
```

2. Open in your browser:
   - Double-click `index.html` or
   - Right-click and select "Open with Browser" or
   - Use a local server (recommended):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Python 2
     python -m SimpleHTTPServer 8000
     
     # Using Node.js (http-server)
     npx http-server
     ```
   Then visit `http://localhost:8000`

## 🎮 How to Play

1. **Click "Start Game"** to begin
2. **Move Your Paddle** (left side):
   - Use **Arrow Keys** (↑ ↓) OR
   - Move your **Mouse** to control the paddle position
3. **Score Points**: Hit the ball past the computer's paddle to score
4. **Computer Paddle**: The AI automatically responds to the ball position
5. **Click "Restart Game"** anytime to start a new round
6. **Reset Score** to clear the scoreboard

## 📋 Game Mechanics

### Ball Physics
- Ball bounces off top and bottom walls
- Ball direction changes based on where it hits the paddle
- Ball speed increases progressively (up to maximum) for longer rallies
- Ball returns to center after each score

### Paddle Collision
- Paddles prevent ball from going out of bounds on their side
- Paddle position affects ball trajectory with spin mechanics
- Paddles are constrained within game boundaries

### Scoring
- **Player Score**: Increases when ball passes computer paddle
- **Computer Score**: Increases when ball passes player paddle
- Scores displayed in real-time on the scoreboard

## 🛠️ Technical Stack

- **HTML5**: Game structure and canvas element
- **CSS3**: Styling, animations, and responsive design
- **JavaScript (Vanilla)**: Game logic, physics, and AI

## 📁 Project Structure

```
pong-game/
├── index.html      # Main HTML file with game structure
├── styles.css      # Styling and responsive design
├── script.js       # Game logic and AI implementation
└── README.md       # Project documentation
```

## 🎨 Customization

You can easily customize the game by modifying `script.js`:

- **Paddle Speed**: Adjust `player.speed` and `computer.speed` (lines 26, 34)
- **Ball Speed**: Change `ball.speed` and `ball.maxSpeed` (lines 45-46)
- **Game Colors**: Modify color values in `styles.css`
- **Canvas Size**: Change `width="800" height="400"` in `index.html`
- **AI Difficulty**: Adjust the computer's response threshold (line 104)

## 🔧 Browser Compatibility

- Chrome ✅
- Firefox ✅
- Safari ✅
- Edge ✅
- Opera ✅

Requires modern browser with HTML5 Canvas support.

## 📊 Game Statistics

| Aspect | Details |
|--------|---------|
| Canvas Size | 800x400 pixels |
| Paddle Dimensions | 10x80 pixels |
| Ball Size | 8 pixels (radius) |
| Base Ball Speed | 5 pixels/frame |
| Max Ball Speed | 7 pixels/frame |
| Player Paddle Speed | 6 pixels/frame |
| AI Paddle Speed | 4.5 pixels/frame |

## 🎓 Learning Resources

This project demonstrates:
- HTML5 Canvas API for 2D graphics
- JavaScript game loop with `requestAnimationFrame`
- Collision detection algorithms
- Basic AI pathfinding
- Event handling (keyboard and mouse)
- CSS Grid and Flexbox layouts
- Responsive web design principles

## 🐛 Known Issues

None currently reported. Please create an issue if you find any bugs.

## 💡 Future Enhancements

- [ ] Sound effects and background music
- [ ] Difficulty levels (Easy, Medium, Hard)
- [ ] Multiplayer mode (2 human players)
- [ ] Mobile touch controls
- [ ] High score persistence (localStorage)
- [ ] Power-ups and special abilities
- [ ] Different game modes and themes

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

Created by [mahmadv3101-cpu](https://github.com/mahmadv3101-cpu)

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📧 Contact & Support

If you have questions or suggestions, please open an issue on the repository.

---

**Enjoy the game! 🎮🏓**
