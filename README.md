<div align="center">

# 🐍💧🔫 Snake, Water, Gun

### A simple command-line game built with Python

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Game](https://img.shields.io/badge/Game-CLI-2ea44f?style=for-the-badge)

**Play against the computer in a classic Snake, Water, Gun game!**

</div>

## 📖 About the Project

**Snake, Water, Gun** is a beginner-friendly Python command-line game inspired by Rock, Paper, Scissors. The player chooses Snake, Water, or Gun, while the computer makes a random choice. The program compares both choices and announces whether the player wins, loses, or draws.

This project demonstrates Python fundamentals including conditional statements, functions, user input, and the built-in `random` module.

## ✨ Features

- 🎮 Play against the computer in the terminal
- 🎲 Random computer choices
- 🐍 Three choices: Snake (`s`), Water (`w`), and Gun (`g`)
- 🏆 Automatic win, loss, and draw detection
- 🐍 Written entirely in Python, with no external dependencies

## 📜 Game Rules

| Player choice | Computer choice | Result |
|---|---|---|
| 🐍 Snake | 💧 Water | Player wins |
| 💧 Water | 🔫 Gun | Player wins |
| 🔫 Gun | 🐍 Snake | Player wins |
| Same choice | Same choice | Draw |

The opposite matchups result in a loss for the player.

## 🛠️ Tech Stack

- **Language:** Python 3
- **Module:** `random` (Python standard library)
- **Interface:** Command line / terminal

## 🚀 Getting Started

### Prerequisites

Install [Python 3](https://www.python.org/downloads/) on your computer.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Sankethks27/Snake-Water-Gun.git
   ```

2. Navigate into the project directory:

   ```bash
   cd Snake-Water-Gun
   ```

3. Run the game:

   ```bash
   python main.py
   ```

   On systems where Python 3 is invoked with `python3`, use `python3 main.py` instead.

## 🎯 How to Play

1. Start the program using the command above.
2. Enter one of the following letters when prompted:
   - `s` — Snake 🐍
   - `w` — Water 💧
   - `g` — Gun 🔫
3. The computer selects its move randomly.
4. View the choices and the result in the terminal.

> **Note:** The current implementation plays one round per run. To play again, restart the program. Enter `s`, `w`, or `g` for the expected result; other inputs are not validated in the current code.

## 💻 Example Output

```text
Computer's turn: Snake(s), Water (w), Gun (g)
Your turn: Snake(s), Water (w), Gun (g): s

You chose: s

Computer chose: w
You win!
```

*This is an example outcome; the computer's choice varies on each run.*

## 📂 Project Structure

```text
Snake-Water-Gun/
├── main.py       # Game logic and terminal interaction
└── README.md     # Project documentation
```

## 🧠 How It Works

The `game_win(user, computer)` function evaluates the outcome:

- `None` — Both players made the same choice (draw)
- `True` — The player wins
- `False` — The player loses

The computer uses `random.randint(1, 3)` to select one of the three options. The program then displays both selections and prints the result.

## 🔮 Possible Future Improvements

- Add input validation for invalid choices
- Let players play multiple rounds without restarting
- Track scores across rounds
- Add a graphical user interface (GUI)

## 👤 Author

**Sanketh** — [@Sankethks27](https://github.com/Sankethks27)

## ⭐ Support

If you found this project useful, consider giving the [repository](https://github.com/Sankethks27/Snake-Water-Gun) a star!

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
