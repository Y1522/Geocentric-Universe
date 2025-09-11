# 🌌 Geocentric Universe - Interactive Astronomical Visualization

An immersive, interactive web application that brings the historical geocentric model of the universe to life with stunning animations, educational content, and engaging gameplay mechanics.

![Geocentric Universe Preview](https://img.shields.io/badge/Status-Live-brightgreen) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

### 🎭 **Visual Experience**
- **Stunning 3D Animations**: Watch planets orbit Earth in beautiful, smooth animations
- **Realistic Celestial Bodies**: Detailed representations of planets with unique characteristics
  - 🌍 **Earth**: Continental features, cloud formations, and city lights
  - 🌙 **Moon**: Realistic crater formations and lunar phases
  - ☿ **Mercury**: Cratered surface with authentic textures
  - ♀ **Venus**: Atmospheric effects and surface features
  - ☉ **Sun**: Glowing solar effects with dynamic lighting
  - ♂ **Mars**: Ice caps and surface storm patterns
  - ♃ **Jupiter**: Great Red Spot and atmospheric bands
  - ♄ **Saturn**: Iconic rings with shadow effects
- **Starfield Background**: Twinkling stars that move in orbital patterns
- **Nebula & Galaxy**: Deep space objects with particle effects

### 🎮 **Interactive Gaming System**

#### **Game Modes**
1. **🎯 Alignment Mode** (Easy)
   - 60-second challenges
   - Learn planetary movements and timing
   - 95% alignment threshold
   - Perfect for beginners

2. **⚡ Speed Run Mode** (Medium)
   - Fast-paced 30-second rounds
   - Quick thinking and reflexes
   - 90% alignment threshold
   - Race against time

3. **🎯 Precision Mode** (Hard)
   - 90-second extended gameplay
   - 98% alignment accuracy required
   - Master-level difficulty
   - For skilled astronomers

4. **🧠 Memory Mode** (Expert)
   - 120-second challenges
   - Remember and recreate configurations
   - 96% alignment threshold
   - Enhances orbital pattern understanding

#### **Achievement System** 🏆
- **🌟 First Alignment**: Complete your first successful alignment
- **⚡ Speed Demon**: Achieve 5x combo streak
- **👑 Master Aligner**: Reach level 5
- **🎯 Precision Master**: 3 perfect alignments in Precision Mode
- **🏃‍♂️ Speed Runner**: Score 1000+ points in Speed Run
- **🧠 Memory Genius**: Complete 5 perfect memory challenges

### 🎵 **Audio & Visual Effects**
- **Procedural Sound Effects**: Web Audio API generated tones
- **Particle Systems**: Explosive effects for successful alignments
- **Success Animations**: Pulsing visual feedback
- **Achievement Notifications**: Sliding notification system
- **Dynamic Color Coding**: Real-time alignment progress indicators

### 🎛️ **Control System**
- **Interactive Controls**: Play/pause, speed adjustment, game modes
- **Keyboard Shortcuts**:
  - `Space`: Play/Pause animation
  - `S`: Cycle animation speed (0.25x - 4x)
  - `I`: Toggle information panel
  - `G`: Open/close game panel
  - `Enter`: Start game
- **Mouse Interactions**: Hover effects on celestial bodies
- **Touch Support**: Full mobile compatibility

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No additional installations required!

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/geocentric-universe.git
   ```

2. Navigate to the project directory:
   ```bash
   cd geocentric-universe
   ```

3. Open `Index.html` in your web browser:
   ```bash
   # On macOS
   open Index.html
   
   # On Windows
   start Index.html
   
   # On Linux
   xdg-open Index.html
   ```

### Alternative: Direct Download
1. Download the project files
2. Extract to your desired location
3. Double-click `Index.html` to launch

## 🎯 How to Play

### Basic Navigation
1. **Launch**: Open the application in your browser
2. **Explore**: Watch the beautiful planetary animations
3. **Learn**: Click the ℹ️ button to read about the geocentric model
4. **Play**: Click the 🎮 button to start gaming

### Game Instructions
1. **Choose Mode**: Select from 4 different difficulty levels
2. **Start Game**: Click "Start Game" or press Enter
3. **Align Planets**: Watch for planetary alignments in straight lines
4. **Score Points**: Achieve perfect alignments (95%+ accuracy)
5. **Build Combos**: Chain successful alignments for bonus points
6. **Unlock Achievements**: Complete challenges to earn rewards

### Scoring System
- **Base Points**: 100-300 per alignment (varies by challenge)
- **Combo Multiplier**: Consecutive alignments increase score
- **Mode Bonuses**: Higher difficulty modes offer better rewards
- **Time Bonuses**: Complete levels for extra time

## 🛠️ Technical Details

### Technologies Used
- **HTML5**: Semantic structure and accessibility
- **CSS3**: Advanced animations, 3D transforms, and responsive design
- **Vanilla JavaScript**: Game logic, audio generation, and interactivity
- **Web Audio API**: Procedural sound effect generation
- **CSS Custom Properties**: Dynamic theming and responsive scaling
- **Local Storage**: Achievement persistence

### Browser Compatibility
- ✅ Chrome 80+
- ✅ Firefox 75+
- ✅ Safari 13+
- ✅ Edge 80+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

### Performance Features
- **Hardware Acceleration**: GPU-optimized CSS transforms
- **Efficient Animations**: RequestAnimationFrame for smooth gameplay
- **Lazy Loading**: Deferred operations for faster initial load
- **Memory Management**: Automatic cleanup of particle effects
- **Performance Monitoring**: Built-in performance tracking

## 📱 Responsive Design

### Desktop (1200px+)
- Full-featured experience
- Side panels for information and gaming
- Hover effects and detailed interactions

### Tablet (768px - 1199px)
- Optimized layout with adjusted controls
- Touch-friendly interface
- Maintained visual quality

### Mobile (< 768px)
- Full-screen panels
- Simplified controls
- Optimized orbital sizes
- Touch gestures support

## 🎨 Customization

### CSS Variables
The application uses CSS custom properties for easy theming:

```css
:root {
  --primary-color: #6366f1;    /* Main accent color */
  --secondary-color: #8b5cf6;  /* Secondary accent */
  --accent-color: #f59e0b;     /* Game elements */
  --bg-color: #0a0a0f;         /* Background */
  --text-color: #e5e7eb;       /* Primary text */
  --text-muted: #9ca3af;       /* Secondary text */
}
```

### Animation Speed
Adjust the global animation speed:
```css
:root {
  --day: 14s; /* One complete orbital cycle */
}
```

### Orbital Sizes
Customize planet orbital distances:
```css
:root {
  --moon-orbit-size: 12dvmin;
  --mercury-orbit-size: 24dvmin;
  --venus-orbit-size: 36dvmin;
  /* ... and more */
}
```

## 🔧 Advanced Features

### Game Development
- **Modular Architecture**: Easy to add new game modes
- **Achievement System**: Extensible reward framework
- **Scoring Engine**: Flexible point calculation system
- **State Management**: Persistent game progress

### Accessibility
- **ARIA Labels**: Screen reader compatibility
- **Keyboard Navigation**: Full keyboard control
- **Reduced Motion**: Respects user motion preferences
- **High Contrast**: Readable in various lighting conditions
- **Semantic HTML**: Proper document structure

### Educational Value
- **Historical Context**: Learn about geocentric astronomy
- **Interactive Learning**: Hands-on planetary mechanics
- **Progressive Difficulty**: Skill-building game progression
- **Visual Feedback**: Immediate learning reinforcement

## 🌟 Future Enhancements

### Planned Features
- [ ] **Sound Toggle**: Mute/unmute audio controls
- [ ] **Custom Challenges**: User-created alignment patterns
- [ ] **Leaderboards**: High score tracking and sharing
- [ ] **Educational Mode**: Guided tutorials and lessons
- [ ] **Planet Information**: Detailed astronomical data
- [ ] **Historical Timeline**: Evolution of astronomical models
- [ ] **Export Functionality**: Save and share achievements

### Advanced Gameplay
- [ ] **Multiplayer Mode**: Competitive alignment challenges
- [ ] **Daily Challenges**: Special limited-time events
- [ ] **Seasonal Events**: Holiday-themed content
- [ ] **Advanced Physics**: More realistic orbital mechanics
- [ ] **Custom Orbits**: User-defined planetary paths

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Development Setup
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🐛 Bug Reports

If you discover a bug, please create an issue on GitHub with:
- Detailed description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Browser and device information
- Screenshots if applicable

## 💡 Feature Requests

Have an idea for improvement? Open an issue with:
- Clear description of the feature
- Use case and benefits
- Any implementation suggestions
- Examples or mockups if available

## 📞 Support

- **Documentation**: Check this README for detailed information
- **Issues**: Use GitHub Issues for bug reports and feature requests
- **Discussions**: Join GitHub Discussions for general questions

## 🙏 Acknowledgments

- **Inspiration**: Historical astronomical models and modern web technologies
- **Design**: Modern glassmorphism and space-themed aesthetics
- **Education**: Making astronomy accessible and engaging
- **Community**: Thanks to all contributors and users

## 📊 Project Stats

- **Lines of Code**: 4,000+
- **CSS Animations**: 50+ keyframe sequences
- **Game Modes**: 4 difficulty levels
- **Achievements**: 6 unlockable rewards
- **Responsive Breakpoints**: 3 device categories
- **Browser Support**: 95%+ compatibility

---

**🌌 Experience the universe from Earth's perspective - where every planet dances around our home world in perfect celestial harmony! 🌍**

*Made with ❤️ and lots of ☕ by Y.S*
