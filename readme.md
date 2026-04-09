# 🎮 GameBoy Simulator
### Object-Oriented Programming | FAST-NUCES Islamabad

A C++ and SFML recreation of the classic GameBoy experience featuring three fully playable games — **Snake**, **Wordle**, and **Hangman** — built with a comprehensive OOP architecture.

---

## 🕹️ Games Included

| Game | Description |
|------|-------------|
| 🐍 **Snake** | Classic reflex game — eat, grow, avoid walls |
| 📝 **Wordle** | Daily word-guessing puzzle with a virtual keyboard |
| 🪢 **Hangman** | Letter-guessing game with progressive hangman display |

---

## 🛠️ Tech Stack

- **Language:** C++
- **Graphics:** SFML (Simple and Fast Multimedia Library)
- **Paradigm:** Object-Oriented Programming

---

## 🏗️ Architecture Overview

```
GameBoy
├── GameBoy          # Main system — screen, menu, input, sound, on/off state
├── Player           # Player profile, scores, achievements
├── Game (abstract)  # Base class for all games
│   ├── Snake
│   ├── Wordle
│   └── Hangman
└── Screen (base)    # Display abstraction
```

### OOP Principles Applied

| Principle | Where Used |
|-----------|-----------|
| **Inheritance** | Snake/Wordle/Hangman inherit from `Game`; specialized Player types |
| **Polymorphism** | GameBoy handles all games through `Game*` pointers; unified interface |
| **Composition** | GameBoy is composed of Screen, InputHandler, SoundSystem, PlayerManager |
| **Aggregation** | GameBoy maintains a collection of `Game` objects; players own achievements |
| **Abstraction** | `Game` base class defines pure virtual methods for all games to implement |

---

## 📁 Project Structure

```
GameBoy/
├── src/
│   ├── main.cpp
│   ├── GameBoy.cpp / .h
│   ├── Player.cpp / .h
│   ├── Game.cpp / .h          # Abstract base
│   ├── Snake.cpp / .h
│   ├── Wordle.cpp / .h
│   ├── Hangman.cpp / .h
│   └── Screen.cpp / .h
├── assets/
│   ├── fonts/
│   ├── sounds/
│   └── images/
├── docs/
│   └── ClassDiagram.png
└── README.md
```

---

## 🚀 How to Build & Run

### Prerequisites
```bash
# Install SFML
sudo apt install libsfml-dev       # Linux
brew install sfml                  # macOS
# Windows: download from sfml-dev.org
```

### Build
```bash
g++ -std=c++17 src/*.cpp -o GameBoy -lsfml-graphics -lsfml-window -lsfml-audio -lsfml-system
./GameBoy
```

---

## 🎯 Game Details

### 🐍 Snake
- Controlled via arrow keys or WASD
- Snake grows on each food pickup
- Speed increases progressively
- High score tracking per player

### 📝 Wordle
- 5-letter word guessing with color feedback
- Virtual on-screen keyboard
- **3 attempts every 15 minutes** (timed lockout)
- Green = correct spot, Yellow = wrong spot, Gray = not in word

### 🪢 Hangman
- Progressive hangman drawing (6 lives)
- Multiple word categories (optional)
- Hint system included
- Tracks win/loss ratio

---

## 👤 Player System

- Create a profile at launch
- Tracks scores across all three games
- Maintains personal best / high scores
- Optional achievement system

---

## 📊 Grading Breakdown

| Criteria | Weight |
|----------|--------|
| OOP Principles | 40% |
| Game Completeness | 25% |
| Code Quality | 20% |
| Documentation | 15% |

---

## 📚 References

- [Play Snake](https://playsnake.org/)
- [Play Wordle](https://www.nytimes.com/games/wordle/index.html)
- [Play Hangman](https://hangmanwordgame.com/)
- [SFML Documentation](https://www.sfml-dev.org/documentation/)
