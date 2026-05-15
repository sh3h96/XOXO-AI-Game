# AI Tic-Tac-Toe (XOXO) Game 🎮

This project is an interactive "Tic-Tac-Toe" (XOXO) game programmed in Python using the `pygame` library for the graphical user interface. What makes this project special is the integration of **Artificial Intelligence** using the **Minimax** algorithm, making the computer an unbeatable opponent!

## ✨ Features
- **Simple and Elegant GUI**: Built using the `pygame` library.
- **Unbeatable AI**: The computer uses the Minimax algorithm to calculate all possible moves and always chooses the best one, meaning you can never win against it (at best, you can draw).
- **Auto Restart**: When the game ends (whether by draw or a win), a message displays the result, and the board resets automatically.

## 🛠️ Prerequisites (Packages)
To run this project, you need to install Python along with a few essential libraries. The required libraries are:
1. `pygame`: To create the graphical interface and interact with mouse clicks.
2. `numpy`: To create and manage the game matrix programmatically (for fast mathematical win/draw checks).

### Installation Steps:
Open your terminal or command prompt (CMD) and run the following command to install the required packages:
```bash
pip install pygame numpy
```

## 🚀 How to Run the Project (Step-by-Step)
The project is written inside a Jupyter Notebook file (`Untitled5.ipynb`). Follow these steps to run it:

1. **Ensure you have installed the required packages** mentioned above.
2. Open the file `Untitled5.ipynb` using any editor that supports Jupyter environments (like VS Code or Jupyter Notebook).
3. Run the cell containing the game code by clicking the **Run** button or pressing `Shift + Enter`.
4. The game window will pop up immediately with the title "XOXO Game".
5. The first turn is always yours (you play as X or red circles). Click on any empty square to start playing, and the AI will respond instantly!

## 🧠 How the AI Works (Minimax Algorithm)
The computer relies on the **Minimax** algorithm, a mathematical algorithm used in game theory to determine the optimal move.
- **Core Concept**: The computer simulates all possible future moves in the game from the current state to the very end.
- **Evaluation**:
  - The computer gives itself a score of (+1) if it finds a path leading to its victory.
  - It gives a score of (-1) if the path leads to your victory.
  - It gives (0) for a draw.
- **Decision Making**: The computer chooses the path that guarantees a win, or a draw as the worst-case scenario, actively blocking any move that might lead to your victory. 
- **In the Code**: The `best_move()` function tries every possible move on the board and passes it to the `minimax()` function for evaluation, ultimately selecting the move with the highest score.

---
This project is uploaded as a practical example of integrating classic games with artificial intelligence algorithms.
