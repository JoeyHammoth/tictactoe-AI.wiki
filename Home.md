# What is Tic Tac Toe AI?

A Tic-Tac-Toe AI program using Tkinter provides a graphical user interface (GUI) for users to interact with the game, while integrating four different AI strategies: Random, Minimax, Monte Carlo Tree Search (MCTS), and Multilayer Perceptron (MLP) or Neural Networks (NN). The AI can be adjusted dynamically through parameters such as the max depth of Minimax, the exploration parameter of MCTS, and iterations and training games for the MLP/NN approach. The program facilitates playing with an AI player, or simulating a game between two AI players. Other notable features as part of the program includes:

- Changing who goes first (circle or cross)
- Scoring system 


# What is Tic Tac Toe AI for?
This application is used for experimenting with adversarial game playing AI algorithms in playing tic tac toe. It is a project to learn about Tkinter, multithreading in Python and AI/ML in adversarial game playing.  

# How does Tic Tac Toe AI work?

## Random AI
The Random AI selects a move at random from the available empty spaces on the board. This approach doesn't use any intelligence to predict or optimize moves, making it the least efficient of the four strategies.

## Minimax Algorithm
The Minimax algorithm evaluates the game tree and chooses the optimal move based on the assumption that both the AI and the opponent are playing optimally. It recursively explores all possible moves up to a certain depth, considering win/loss/tie outcomes.

### Max Depth Adjustment
The max depth determines how many moves ahead the algorithm should explore in the game tree. A higher depth will result in a more intelligent AI, but it will also increase computation time.

## Monte Carlo Tree Search (MCTS)
MCTS builds a game tree through random sampling of future moves. It balances exploration (trying new moves) and exploitation (choosing moves that have been successful in the past) using an exploration parameter (commonly the UCT formula).

### Exploration Parameter
The exploration parameter (C) is used in the UCT formula to control the balance between exploration and exploitation. A higher value increases exploration, and a lower value focuses more on exploitation.

### Iterations
The number of simulations (iterations) determines how many random moves MCTS simulates before deciding on the best move.

## Multilayer Perceptron (MLP) or Neural Network (NN)
The MLP/NN-based approach involves training a neural network to predict the best move given a game state. The network can be trained using historical game data, such as outcomes of random games or expert strategies. The model can be trained with labeled data, where each training example consists of a board configuration (input) and the best move (output). A typical neural network could consist of a few hidden layers and use an activation function like ReLU.

### Number of Games for Training
The number of training games can be adjusted by specifying how many random games or games played by an expert AI are used to generate training data.

## Tkinter GUI
The GUI for the application is created using Tkinter. Communication between Tkinter and the AI models were facilitated by multithreading, where there are two threads exchanging information in a turn based manner. Specifically, when a user has chosen a move, an arbiter gives that information from Tkinter to the AI model, which then changes it's own internal game state to reflect the newly added human move. After the AI model has generated a move itself, then the arbiter will give that information to Tkinter where it will update the board game UI to reflect the new game state. 
