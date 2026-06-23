#include<iostream>
using namespace std;

char board[3][3];   // the game board
char currentPlayer; // X or O

void initBoard() {
    // fill board with numbers 1-9 so player knows which position to pick
    int count = 1;
    for(int i = 0; i < 3; i++) {
        for(int j = 0; j < 3; j++) {
            board[i][j] = '0' + count;
            count++;
        }
    }
}

void displayBoard() {
    cout << "\n";
    cout << " " << board[0][0] << " | " << board[0][1] << " | " << board[0][2] << "\n";
    cout << "---|---|---\n";
    cout << " " << board[1][0] << " | " << board[1][1] << " | " << board[1][2] << "\n";
    cout << "---|---|---\n";
    cout << " " << board[2][0] << " | " << board[2][1] << " | " << board[2][2] << "\n";
    cout << "\n";
}

bool makeMove(int pos) {
    // pos is 1-9
    if(pos < 1 || pos > 9) {
        cout << "Invalid position!\n";
        return false;
    }

    int row = (pos - 1) / 3;
    int col = (pos - 1) % 3;

    // check if position already taken
    if(board[row][col] == 'X' || board[row][col] == 'O') {
        cout << "Position already taken! Try again.\n";
        return false;
    }

    board[row][col] = currentPlayer;
    return true;
}

bool checkWin() {
    // check rows
    for(int i = 0; i < 3; i++) {
        if(board[i][0] == currentPlayer && board[i][1] == currentPlayer && board[i][2] == currentPlayer)
            return true;
    }

    // check columns
    for(int j = 0; j < 3; j++) {
        if(board[0][j] == currentPlayer && board[1][j] == currentPlayer && board[2][j] == currentPlayer)
            return true;
    }

    // check diagonals
    if(board[0][0] == currentPlayer && board[1][1] == currentPlayer && board[2][2] == currentPlayer)
        return true;
    if(board[0][2] == currentPlayer && board[1][1] == currentPlayer && board[2][0] == currentPlayer)
        return true;

    return false;
}

bool checkDraw() {
    for(int i = 0; i < 3; i++) {
        for(int j = 0; j < 3; j++) {
            if(board[i][j] != 'X' && board[i][j] != 'O')
                return false; // still empty spots
        }
    }
    return true; // all spots filled = draw
}

void switchPlayer() {
    if(currentPlayer == 'X')
        currentPlayer = 'O';
    else
        currentPlayer = 'X';
}

void playGame() {
    initBoard();
    currentPlayer = 'X';
    int moves = 0;

    cout << "\n=== TIC TAC TOE ===\n";
    cout << "Player 1 = X  |  Player 2 = O\n";
    cout << "Enter position (1-9) as shown on board\n";

    displayBoard();

    while(true) {
        cout << "Player " << currentPlayer << "'s turn. Enter position: ";
        int pos;
        cin >> pos;

        if(!makeMove(pos))
            continue;  // invalid move, try again

        moves++;
        displayBoard();

        if(checkWin()) {
            cout << "*** Player " << currentPlayer << " WINS! ***\n";
            break;
        }

        if(checkDraw()) {
            cout << "*** It's a DRAW! ***\n";
            break;
        }

        switchPlayer();
    }
}

int main() {
    char playagain;

    cout << "Welcome to Tic Tac Toe!\n";

    do {
        playGame();
        cout << "\nDo you want to play again? (y/n): ";
        cin >> playagain;
    } while(playagain == 'y' || playagain == 'Y');

    cout << "\nThanks for playing!\n";
    return 0;
}
