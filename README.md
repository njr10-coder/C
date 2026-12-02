# C Programming

A small website that holds C programming: 26 programs in 13 topics, each with the question, the source code and the output.

It is built as a single HTML page, so there is nothing to install and no build step.

## What is inside

| No. | Topic |
|-----|-------|
| 1 | Simple C Programs |
| 2 | If-Else Statement |
| 3 | Switch-Case Statement |
| 4 | While Loop |
| 5 | Do-While Loop |
| 6 | For Loop |
| 7 | Array |
| 8 | String |
| 9 | Function (without argument, without return value) |
| 10 | Function (with argument, without return value) |
| 11 | Function (without argument, with return value) |
| 12 | Function (with argument, with return value) |
| 13 | Structure |

Every topic has two programs. Each program on the page has:

- the question
- the full source code
- a **copy** button for the code
- the output, shown in a black terminal box (what the user types is shown in yellow)

## How to open it

Open 'https://njr10-coder.github.io/C/' in any web browser. That is all.

## Things to know

- **`void main()`**: all programs use `void main()` instead of `int main()`. Because of that, I removed the `return 0;` at the end of each `main`. A `void` function cannot return a value.
- **Compiling**: some compilers (like GCC) give a warning for `void main()`. The programs still run. If you want a clean build, change `void main()` to `int main()` and add `return 0;` back.
- **Outputs are real**: I compiled and ran every program with sample inputs, so the outputs on the page are what the programs actually print. Your output will differ if you enter different numbers.
- **Long outputs**: the structure programs (topic 13) store 10 records, so their output is long. On the website it scrolls inside its box.

## Built by

```c
#include <stdio.h>
void main()
{
    printf("Built by %s, one segfault at a time.\n", "Nabin Khatiwada");
}
```

Output:

```
Built by Nabin Khatiwada, one segfault at a time.
```
