# Guessing Game

A simple number guessing game written in Rust to learn the fundamentals of the Rust programming language.

## Overview

This project implements a basic guessing game where the player attempts to guess a randomly generated number. It's an educational project designed to demonstrate core Rust concepts including user input handling, basic I/O operations, and game logic.

## Features

- 🎮 Interactive command-line guessing game
- 📝 User input handling with Rust's `std::io`
- ✨ Simple and clean code structure
- 🎓 Great starting point for learning Rust

## Getting Started

### Prerequisites

- Rust 1.56.0 or later
- Cargo (comes with Rust)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Nabil201-ctrl/Guessing_Game.git
cd Guessing_Game
```

2. Build the project:
```bash
cargo build
```

### Running the Game

To run the game in development mode:
```bash
cargo run
```

Or run the compiled binary directly:
```bash
./target/debug/Guessing_Game
```

## How to Play

1. Run the game using the instructions above
2. The game will prompt you to guess a number
3. Enter your guess and press Enter
4. The game will display your guess

## Project Structure

```
Guessing_Game/
├── Cargo.toml       # Project metadata and dependencies
├── src/
│   └── main.rs      # Main game logic
└── README.md        # This file
```

## Building for Release

To create an optimized release build:
```bash
cargo build --release
```

The compiled binary will be located at `./target/release/Guessing_Game`

## Learning Resources

This project is based on the [Guessing Game Tutorial](https://doc.rust-lang.org/book/ch02-00-programming-a-guessing-game.html) from the official Rust Book. It's an excellent resource for learning Rust fundamentals.

## Future Enhancements

- [ ] Implement actual number guessing logic
- [ ] Add difficulty levels
- [ ] Add score tracking
- [ ] Add replay functionality
- [ ] Implement proper random number generation
- [ ] Add hints system

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Created by [Nabil201-ctrl](https://github.com/Nabil201-ctrl)

## Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request.

---

Happy coding! 🚀
