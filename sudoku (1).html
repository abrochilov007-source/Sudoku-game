#include <iostream>
#include <vector>
#include <iomanip>

using namespace std;

const int N = 9;

// Boshlang'ich Sudoku doskasi (0 - bo'sh kataklar)
int board[N][N] = {
    {5, 3, 0, 0, 7, 0, 0, 0, 0},
    {6, 0, 0, 1, 9, 5, 0, 0, 0},
    {0, 9, 8, 0, 0, 0, 0, 6, 0},
    {8, 0, 0, 0, 6, 0, 0, 0, 3},
    {4, 0, 0, 8, 0, 3, 0, 0, 1},
    {7, 0, 0, 0, 2, 0, 0, 0, 6},
    {0, 6, 0, 0, 0, 0, 2, 8, 0},
    {0, 0, 0, 4, 1, 9, 0, 0, 5},
    {0, 0, 0, 0, 8, 0, 0, 7, 9}
};

// O'zgartirib bo'lmaydigan boshlang'ich kataklarni eslab qolish
bool fixedCell[N][N];

void initFixedCells() {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            fixedCell[i][j] = (board[i][j] != 0);
        }
    }
}

// Doskani chiroyli qilib konsolga chiqarish
void printBoard() {
    cout << "\n    1 2 3   4 5 6   7 8 9\n";
    cout << "  +-------+-------+-------+\n";
    for (int i = 0; i < N; i++) {
        cout << i + 1 << " | ";
        for (int j = 0; j < N; j++) {
            if (board[i][j] == 0)
                cout << ". ";
            else
                cout << board[i][j] << " ";

            if ((j + 1) % 3 == 0) cout << "| ";
        }
        cout << "\n";
        if ((i + 1) % 3 == 0) {
            cout << "  +-------+-------+-------+\n";
        }
    }
}

// Kiritilgan son qoidalarga mos kelishini tekshirish
bool isValid(int row, int col, int num) {
    // Qator va ustunni tekshirish
    for (int x = 0; x < N; x++) {
        if (board[row][x] == num || board[x][col] == num) {
            return false;
        }
    }

    // 3x3 kvadratni tekshirish
    int startRow = row - row % 3;
    int startCol = col - col % 3;
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            if (board[i + startRow][j + startCol] == num) {
                return false;
            }
        }
    }
    return true;
}

// O'yin tugaganini tekshirish
bool isCompleted() {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            if (board[i][j] == 0) return false;
        }
    }
    return true;
}

int main() {
    initFixedCells();
    int row, col, num;

    cout << "=== SUDOKU O'YINI (C++ / CLion) ===\n";
    cout << "Chiqish uchun qator o'rniga 0 kiriting.\n";

    while (!isCompleted()) {
        printBoard();
        cout << "\nQator (1-9), Ustun (1-9) va Son (1-9) kiriting (masalan: 1 3 4): ";
        cin >> row;

        if (row == 0) {
            cout << "O'yin to'xtatildi.\n";
            return 0;
        }

        cin >> col >> num;

        if (row < 1 || row > 9 || col < 1 || col > 9 || num < 1 || num > 9) {
            cout << "[Xato] 1 dan 9 gacha son kiriting!\n";
            continue;
        }

        int r = row - 1;
        int c = col - 1;

        if (fixedCell[r][c]) {
            cout << "[Xato] Bu boshlang'ich katak, uni o'zgartirib bo'lmaydi!\n";
            continue;
        }

        if (isValid(r, c, num)) {
            board[r][c] = num;
            cout << "[OK] Qabul qilindi!\n";
        } else {
            cout << "[Xato] Bu son qator, ustun yoki 3x3 blokda allaqachon bor!\n";
        }
    }

    printBoard();
    cout << "\nTabriklaymiz! Siz Sudokuni muvaffaqiyatli yechdingiz!\n";
    return 0;
}
