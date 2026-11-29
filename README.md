#include <stdio.h>

char board[3][3];
char current_marker;
int current_player;

void resetBoard() {
    char count = '1';
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            board[i][j] = count++;
        }
    }
}

void drawBoard() {
    printf("\n");
    for (int i = 0; i < 3; i++) {
        printf(" %c | %c | %c \n", board[i][0], board[i][1], board[i][2]);
        if (i < 2) printf("---|---|---\n");
    }
    printf("\n");
}

int placeMarker(int slot) {
    int row = (slot - 1) / 3;
    int col = (slot - 1) % 3;

    if (slot < 1 || slot > 9 || board[row][col] == 'X' || board[row][col] == 'O') {
        return 0;
    }
    board[row][col] = current_marker;
    return 1;
}

int checkWinner() {
    for (int i = 0; i < 3; i++) {
        if (board[i][0] == board[i][1] && board[i][1] == board[i][2]) return current_player;
        if (board[0][i] == board[1][i] && board[1][i] == board[2][i]) return current_player;
    }
    if (board[0][0] == board[1][1] && board[1][1] == board[2][2]) return current_player;
    if (board[0][2] == board[1][1] && board[1][1] == board[2][0]) return current_player;

    return 0;
}

void swapPlayerAndMarker() {
    if (current_marker == 'X') current_marker = 'O';
    else current_marker = 'X';

    if (current_player == 1) current_player = 2;
    else current_player = 1;
}

int main() {
    resetBoard();
    current_marker = 'X';
    current_player = 1;
    int winner = 0;
    int slot;

    printf("=== TIC-TAC-TOE GAME ===\n");
    printf("Player 1: X  |  Player 2: O\n");

    for (int i = 0; i < 9; i++) {
        drawBoard();
        printf("Player %d (%c), enter slot (1-9): ", current_player, current_marker);
        scanf("%d", &slot);

        if (!placeMarker(slot)) {
            printf("Invalid move! Try another slot.\n");
            i--;
            continue;
        }

        winner = checkWinner();
        if (winner != 0) {
            drawBoard();
            printf("Congratulations! Player %d wins!\n", winner);
            break;
        }
        swapPlayerAndMarker();
    }

    if (winner == 0) {
        drawBoard();
        printf("It's a Draw!\n");
    }

    return 0;
}

