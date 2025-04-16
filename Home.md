# Rune Match

![Rune Match Banner](/api/placeholder/1200/400 "Rune Match - Norse-themed Match-3 Game")

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)](https://github.com/chrisnwasike/rune-match)
[![GitHub Stars](https://img.shields.io/github/stars/chrisnwasike/rune-match.svg)](https://github.com/chrisnwasike/rune-match/stargazers)
[![GitHub Issues](https://img.shields.io/github/issues/chrisnwasike/rune-match.svg)](https://github.com/chrisnwasike/rune-match/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/chrisnwasike/rune-match/pulls)

**Rune Match** is an open-source, Norse-themed match-3 puzzle game that combines engaging gameplay with Nordic mythology, built with vanilla JavaScript, jQuery, and Bootstrap 5 on a LAMP stack (Linux, Apache, MySQL, PHP).

[Play the Game](https://chrisnwasike.github.io/rune-match) | [Documentation](https://github.com/chrisnwasike/rune-match/wiki) | [Contribute](https://github.com/chrisnwasike/rune-match/blob/main/CONTRIBUTING.md) | [Development Blog](https://medium.com/@chrisnwasike)

## 🌟 Project Overview

Rune Match is a match-3 style puzzle game where players match Nordic runes to earn resources and special items. The game features time-limited rounds, special power-ups based on Norse mythology, and progression systems designed to drive engagement and retention.

This project is being built entirely in public as a showcase of game development practices, engagement system design, and the potential applications of these mechanics in web3 contexts.

### 🎮 Core Gameplay

- **Match-3 Mechanics**: Swap adjacent runes to create matches of 3 or more identical symbols
- **Special Combinations**: Create powerful Norse-themed effects by matching 4+ runes
- **Time-Limited Sessions**: Quick 1-2 minute gameplay rounds perfect for mobile
- **Resource Conversion**: Points earned convert to coins and seeds for the garden meta-game

### ⚡ Norse-Themed Power-ups

- **Thor's Hammer (Mjölnir)**: Clears an entire row with lightning power
- **Odin's Ravens (Huginn & Muninn)**: Clear all runes of one type across the board
- **Yggdrasil (World Tree)**: Clears a 3×3 area around the match
- **Heimdall's Horn (Gjallarhorn)**: Converts nearby runes to the same type
- **Rainbow Rune**: Can match with any rune type

### 🏆 Engagement Systems

- **Daily Challenges**: Complete special missions for increasing rewards
- **Consecutive Play Bonuses**: Earn additional rewards for playing multiple days in a row
- **Leaderboards**: Compete with other players on daily, weekly, and all-time rankings
- **Combo Systems**: Chain matches together for multiplied scores
- **"Combo Fever" Mode**: Random 2x points opportunities that appear during gameplay

## 🔧 Technology Stack

This project deliberately uses a straightforward technology stack to focus on fundamental principles and ensure accessibility to a wide range of developers who might want to learn from or contribute to the codebase.

### Frontend
- HTML5 with semantic markup
- CSS3 with custom animations
- Vanilla JavaScript (ES6+)
- jQuery for DOM manipulation
- Bootstrap 5 for responsive UI components

### Backend
- PHP 8.x for server-side logic
- MySQL 8.x for data persistence
- RESTful API architecture
- Apache 2.4.x web server

### Development Tools
- Git for version control
- GitHub Actions for CI/CD
- PHPUnit for PHP testing
- Jest for JavaScript testing
- ESLint for code quality

## 📁 Project Structure

The project follows a modular organization to keep code maintainable and extensible:

```
rune-match/
├── assets/                  # Frontend assets
│   ├── audio/               # Game sounds
│   ├── css/                 # Stylesheets
│   ├── images/              # Game images
│   │   ├── runes/           # Rune symbols
│   │   ├── backgrounds/     # Background images
│   │   └── items/           # Special items
│   └── js/                  # JavaScript files
│       ├── game/            # Game logic components
│       └── lib/             # Third-party libraries
├── config/                  # Configuration files
├── database/                # Database scripts
│   ├── migrations/          # Schema migrations
│   └── seeds/               # Initial data
├── includes/                # PHP includes
│   ├── api/                 # API endpoints
│   └── classes/             # PHP classes
├── tests/                   # Test suites
├── .github/                 # GitHub workflows and templates
├── .htaccess                # Apache configuration
├── index.php                # Main entry point
├── game.php                 # Game page
├── profile.php              # User profile
├── leaderboard.php          # Leaderboard page
├── CONTRIBUTING.md          # Contribution guidelines
├── LICENSE                  # MIT license
└── README.md                # This file
```

## 🚀 Getting Started

### Prerequisites
- PHP 8.0 or higher
- MySQL 8.0 or higher
- Apache web server with mod_rewrite enabled
- Composer for PHP dependencies

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/chrisnwasike/rune-match.git
   cd rune-match
   ```

2. **Set up the database**
   ```bash
   mysql -u root -p < database/migrations/schema.sql
   mysql -u root -p < database/seeds/initial_data.sql
   ```

3. **Configure the application**
   ```bash
   cp config/config.example.php config/config.php
   # Edit config.php with your database credentials
   ```

4. **Start the local server**
   ```bash
   php -S localhost:8000
   ```

5. **Access the game**
   Open your browser and navigate to `http://localhost:8000`

### Docker Setup (Alternative)

For those who prefer Docker, we provide a containerized setup:

```bash
docker-compose up -d
```

This will start the application at `http://localhost:8080`

## 📝 Development Roadmap

This project is being actively developed according to the following roadmap:

### Phase 1: Core Game Mechanics (Current)
- [x] Initial project setup
- [x] Game board implementation
- [x] Matching logic
- [ ] Basic UI and animations
- [ ] Score tracking

### Phase 2: Engagement Systems
- [ ] User accounts
- [ ] Progression systems
- [ ] Daily challenges
- [ ] Leaderboards

### Phase 3: Polish and Optimization
- [ ] Visual and audio enhancements
- [ ] Performance optimization
- [ ] Browser and device compatibility
- [ ] User testing and refinement

### Phase 4: Web3 Conceptual Integration
- [ ] Design NFT integration for special items
- [ ] Technical specification for on-chain achievements
- [ ] Conceptual tokenomics model
- [ ] DAO governance documentation

For a more detailed view of upcoming features and current progress, check out our [Project Board](https://github.com/chrisnwasike/rune-match/projects/1).

## 🧩 Core Game Components

### GameBoard Class
Manages the game board state and rendering, handles user interactions with the grid, and coordinates with other game components.

```javascript
class GameBoard {
    constructor(elementId, config) {
        this.elementId = elementId;
        this.config = config;
        this.gridSize = config.gridSize;
        this.grid = [];
        // ...
    }
    
    // Methods for board manipulation, match detection, etc.
}
```

### MatchManager Class
Responsible for identifying valid matches, processing match patterns, and determining when special pieces should be created.

### ScoreManager Class
Tracks points, calculates resource conversion, and manages the rewards system.

### AnimationController Class
Handles all visual effects including swaps, matches, and special power activations.

### GameSession Class
The main controller that coordinates all game components and manages the overall game flow.

## 🌱 Web3 Potential

While Rune Match is currently implemented as a traditional web game, its architecture is designed with potential web3 integrations in mind:

- **Digital Collectibles**: Special runes and items could be represented as NFTs
- **On-Chain Achievements**: Game accomplishments could be stored as verifiable credentials
- **Tokenized Economy**: The resource system could be adapted to use fungible tokens
- **Community Governance**: Game balance and features could be managed by a DAO
- **Play-to-Earn**: The reward mechanics could support sustainable P2E models

The project includes conceptual documentation for these potential extensions in the `docs/web3` directory.

## 🤝 How to Contribute

Contributions are welcome! Whether you're fixing bugs, improving the documentation, or proposing new features, your help is appreciated. See our [Contributing Guidelines](CONTRIBUTING.md) for more information on how to get started.

We use GitHub issues to track public bugs and feature requests. Before filing a new issue, please check if your issue has already been reported.

### Good First Issues

Looking for a way to contribute? Check out our [good first issues](https://github.com/chrisnwasike/rune-match/labels/good%20first%20issue) that are specifically tagged for new contributors.

## 🎮 Playing the Game

The latest stable version of the game is always available at [https://chrisnwasike.github.io/rune-match](https://chrisnwasike.github.io/rune-match).

For the best experience:
- Use a modern browser (Chrome, Firefox, Safari, Edge)
- Enable JavaScript and cookies
- Play on a device with a touch screen or mouse

## 📚 Learning Resources

This project serves as a learning resource for several topics:

- **Match-3 Game Development**: Core algorithms and patterns
- **Engagement System Design**: Psychology and implementation of retention mechanics
- **Frontend Performance Optimization**: Making smooth animations even on lower-end devices
- **PHP Backend Architecture**: Clean API design and database interactions
- **Web3 Integration Concepts**: How traditional games can integrate with blockchain technologies

Check our [Wiki](https://github.com/chrisnwasike/rune-match/wiki) for detailed explanations and tutorials.

## 📊 Project Analytics

We use GitHub's Insights tools to track project metrics, including:

- Code frequency
- Commit activity
- Issue resolution time
- Community engagement

These metrics are publicly available and updated weekly to provide transparency into the development process.

## 🏛️ Norse Mythology Context

The game draws inspiration from Norse mythology, particularly the concept of runes as powerful symbols with magical properties. In Norse tradition, runes were not just a writing system but were believed to hold mystical powers when properly used.

Key mythological elements incorporated:

- **Mjölnir (Thor's Hammer)**: The weapon of Thor, god of thunder
- **Huginn and Muninn**: Odin's ravens who flew around the world gathering information
- **Yggdrasil**: The world tree that connects the nine realms
- **Gjallarhorn**: Heimdall's horn that will be blown at the onset of Ragnarök
- **Elder Futhark**: The oldest form of runic alphabets used by Germanic tribes

These elements are not just aesthetic choices but are integrated into the gameplay mechanics to create an authentic Norse experience.

## 👥 Community

Join our growing community:

- **Discord**: [Join our server](https://discord.gg/yourdiscord)
- **Twitter**: [@RuneMatchGame](https://twitter.com/yourtwitterhandle)
- **Dev Blog**: [Medium](https://medium.com/@chrisnwasike)
- **YouTube**: [Development Videos](https://youtube.com/yourchannel)

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgements

- Norse mythology resources and consultation provided by [Nordic Heritage Museum](https://www.nordicmuseum.org/)
- Runic font by [Viking Font Creator](https://yourlink.com)
- Sound effects created using [Norse Sound Library](https://yourlink.com)
- Special thanks to the match-3 game development community for inspiration and shared knowledge

---

<p align="center">
  Built with ❤️ by <a href="https://github.com/chrisnwasike">chrisnwasike</a>
</p>