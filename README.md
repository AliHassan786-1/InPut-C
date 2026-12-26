# C Sum of Two Numbers (`index_2.c`)

A beginner C program that reads two integer values from the user, computes their sum, and prints the result.

## Project Structure

- `index_2.c` — Source code for the addition program (includes a commented-out age input/output snippet).

## Concepts Covered

- Reading integer input with `scanf("%d", &var)`
- Arithmetic addition (`int sum = a + b`)
- Printing formatted output with `printf`

## Prerequisites

- A C compiler (such as `gcc` / MinGW-w64)

## Build & Run

### Linux / macOS

```bash
gcc -Wall -Wextra -o index_2 index_2.c
./index_2
```

### Windows (MinGW / GCC)

```powershell
gcc -Wall -Wextra -o index_2.exe index_2.c
.\index_2.exe
```

## Example Usage

```text
Enter value of A
10
Enter value of B
25
The Result is 35
```

## GitHub Note

Keep compiled artifacts out of version control by adding a `.gitignore` file:

```gitignore
*.exe
*.o
*.out
```
