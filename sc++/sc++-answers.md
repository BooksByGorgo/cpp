---
title: "Gorgo Starting C++ --- Answer Key"
toc: true
toc-depth: 2
colorlinks: true
header-includes:
  - \usepackage[most]{tcolorbox}
---

# Chapter 1: Introduction

**1. What does the following program print?**

```cpp
#include <iostream>

int main() {
    std::cout << "A" << "B" << std::endl;
    std::cout << "C" << std::endl;
    return 0;
}
```

It prints:

```
AB
C
```

The first line chains `"A"` and `"B"` together on the same line, then `std::endl` ends the line.
The second line prints `"C"` on a new line.

**2. What is wrong with the following program?**

```cpp
#include <iostream>

int main() {
    std::cout << "Here we are now" << std::endl
    return 0;
}
```

There is a missing semicolon at the end of the `std::cout` line.
The line `std::cout << "Here we are now" << std::endl` needs a `;` after `std::endl`.
Without it, the compiler sees `std::endl return` which is not valid C++.

**3. Why does `std::cout` have `std::` in front of it? What would happen if you removed the `std::` without adding a `using namespace std;` directive?**

`std::cout` lives in the `std` namespace, which is where the C++ standard library places all of its names.
The `std::` prefix tells the compiler to look for `cout` inside the `std` namespace.
If you removed `std::` without adding `using namespace std;`, the compiler would not know where to find `cout` and would report an error saying `cout` was not declared.

**4. When you compile a program with `c++ -o hello hello.cpp`, what does the `-o hello` part do? What would happen if you left it out?**

The `-o hello` flag tells the compiler to name the output executable `hello`.
If you left it out, the compiler would use the default output name, which is typically `a.out` on Linux and macOS.

**5. Consider the following program:**

```cpp
#include <iostream>

int main(int argc, char *argv[]) {
    std::cout << argv[2] << std::endl;
    return 0;
}
```

**What happens if you run it with `./program alpha beta gamma`?**
It prints `beta`.
`argv[0]` is `./program`, `argv[1]` is `alpha`, `argv[2]` is `beta`, and `argv[3]` is `gamma`.

**What happens if you run it with `./program alpha`?**
This is undefined behavior.
`argc` is 2, and the standard guarantees that `argv[argc]` is a null pointer --- so `argv[2]` is not out of bounds, it is `nullptr`.
The undefined behavior comes from inserting that null `char *` into `std::cout`.
The program might crash, print garbage, or (as g++/libstdc++ actually does) print nothing and silently put the stream into a failed state.

**6. If `argc` is 4, how many arguments did the user provide on the command line (not counting the program name)?**

3 arguments.
`argc` counts all arguments including the program name (`argv[0]`), so the user provided `argc - 1 = 3` arguments.

**7. Write a program that asks for the user's name and favorite number, then prints a message using both. For example: "Hola, Carlos! Your favorite number is 7."**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string name;
    int number;

    std::cout << "What is your name? ";
    std::getline(std::cin, name);

    std::cout << "What is your favorite number? ";
    std::cin >> number;

    std::cout << "Hola, " << name << "! Your favorite number is "
              << number << "." << std::endl;

    return 0;
}
```

**8. Think about it: What is the difference between writing `std::endl` and writing `"\n"` at the end of a line? When does it actually matter, and when is it the same?**

Both write a newline character, so the cursor moves to the next line in either case.
The difference is that `std::endl` *also* flushes the output buffer.
`"\n"` is just a character --- the runtime is free to keep it (and everything before it) sitting in the buffer until the buffer fills up or the program flushes it some other way (program exit, `std::cin >>`, an explicit `std::cout.flush()`, etc.).

When does the difference matter?
Anywhere you need the user to see output *right now*, before the next thing happens: progress messages during a long computation, prompts that come before a `std::cin`, log lines you want to read while a program is still running, and so on.
For most everyday output the difference is invisible because the buffer is flushed often enough on its own, and `"\n"` is faster (no flush).

**9. Where is the bug? A program does this:**

```cpp
#include <iostream>

int main() {
    std::cout << "Loading...";
    // ... pretend a long computation happens here ...
    std::cout << "Done!\n";
    return 0;
}
```

**The user reports that "Loading..." does not appear on the screen until the computation finishes and the program exits.**
**Why does that happen, and how would you fix it so "Loading..." shows up immediately?**

`std::cout` is buffered.
`"Loading..."` has no newline at the end and nothing in the program flushes the buffer, so the characters sit in `std::cout`'s buffer through the long computation and only get written when the program exits and the buffer is finally flushed.

The fix is to flush the buffer explicitly so the message reaches the terminal before the computation runs:

```cpp
std::cout << "Loading..." << std::endl;
// or
std::cout << "Loading..." << std::flush;
```

Either change makes "Loading..." appear immediately.

**10. What does this program print if the user types `Como estas` and presses Enter?**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string greeting;
    std::cout << "Greeting: ";
    std::cin >> greeting;
    std::cout << "[" << greeting << "]\n";
    return 0;
}
```

**Now change the line**

```cpp
std::cin >> greeting;
```

**to**

```cpp
std::getline(std::cin, greeting);
```

**and answer the same question.**
**What is the difference, and why?**

With `std::cin >> greeting;` the program prints `[Como]`.
The `>>` operator on `std::string` reads characters until it sees whitespace, so it stops at the space between `Como` and `estas` and only the first word ends up in `greeting`.
The rest of the line (` estas\n`) is left sitting in the input buffer.

With `std::getline(std::cin, greeting);` the program prints `[Como estas]`.
`std::getline` reads characters until it sees a newline (which it consumes but does not store), so the entire `Como estas` becomes one string, spaces and all.

Use `>>` when you want to read one whitespace-delimited token; use `std::getline` when you want a whole line of input including any internal spaces.

**11. Where is the bug? The author wants to print `He said "wassup" and left.` but the compiler refuses to build this:**

```cpp
#include <iostream>

int main() {
    std::cout << "He said "wassup" and left." << std::endl;
    return 0;
}
```

**Explain what the compiler sees and rewrite the line so it prints the intended text.**

The compiler reads a string literal as everything between an opening `"` and the next `"`.
Given `"He said "wassup" and left."` the string ends after `He said `, and g++ tries to glue `wassup` onto it as a *literal suffix*, complaining about a missing "string literal operator".
The inner double quotes need to be escaped so they become part of the string instead of ending it:

```cpp
std::cout << "He said \"wassup\" and left." << std::endl;
```

That prints `He said "wassup" and left.` as intended.

**12. What does the following program print?**

```cpp
#include <iostream>

int main() {
    std::cout << "a\\b\tc\nd" << std::endl;
    return 0;
}
```

```
a\b	c
d
```

`\\` is a single backslash, `\t` is a tab, and `\n` is a newline, so the string is seven characters: `a`, `\`, `b`, tab, `c`, newline, `d`, and then `std::endl` adds another newline.

**13. What does this print?**

```cpp
#include <iostream>

int main() {
    std::cout << "You've got mail!" << std::endl;
    return 0;
    std::cout << "Goodbye!" << std::endl;
}
```

```
You've got mail!
```

`return 0;` ends `main`, and the program ends with it, so the statement after it never runs and `Goodbye!` is never printed.
A statement that can never run is still legal C++, so the compiler builds the program.

**14. Calculation: What is the exit code of a program whose `main` is each of the following? The third program is run on Linux or macOS.**

```cpp
int main() {
}
```

```cpp
int main() {
    return 3 + 4;
}
```

```cpp
int main() {
    return 256;
}
```

**Check your answers by running each program and displaying its exit code.**

The exit codes are `0`, `7`, and `0`.

The first `main` has no `return` statement, so reaching its closing `}` has the same effect as `return 0;`.
The second returns the value of `3 + 4`, which is `7`.
The third returns `256`, but on Linux and macOS the shell receives only a value from 0 to 255, and `256` arrives as `0`.
A program that returned `256` to report a failure would report success.

To display the exit code after each run, use `echo $?` on Linux and macOS, `echo %ERRORLEVEL%` in the Windows Command Prompt, or `echo $LASTEXITCODE` in PowerShell.

**15. Where is the bug? This version of the `greet` program is supposed to print a USAGE message and stop when it is run without an argument:**

```cpp
#include <iostream>

int main(int argc, char *argv[]) {
    if (argc < 2) {
        std::cout << "USAGE: " << argv[0] << " <name>"
                  << std::endl;
    }

    std::cout << "Hello, " << argv[1] << "!" << std::endl;
    return 0;
}
```

**What does it do when it is run without an argument, and what exit code does it report?**

The `return 1;` after the USAGE message is missing.
Printing the message does not stop `main`.
Only a `return` statement does, so execution continues with the statement that prints the greeting.

That statement uses `argv[1]`, which is a null pointer when no argument was given, so the behavior is undefined.
Compiled with g++ on Linux, the program printed the USAGE message and then `Hello, ` with nothing after it.
It then reached `return 0;`, so its exit code was `0`, and a run that failed reported success.

The fix is to return from `main` as soon as the problem has been reported:

```cpp
if (argc < 2) {
    std::cout << "USAGE: " << argv[0] << " <name>"
              << std::endl;
    return 1;
}
```

**16. Think about it: A program can print a message such as `Error: file not found` when something goes wrong. Why is it useful for the program to return a non-zero exit code as well?**

The message is for a person, and the exit code is for other programs.
A script that runs your program cannot reliably tell from the output whether the run succeeded, because it would have to recognize the wording of every message the program can print.
Checking whether a number is `0` is simple and does not change when the wording does.

The shell uses exit codes this way.
In `c++ -o hello hello.cpp && ./hello`, the `&&` runs `./hello` only if the compiler's exit code was `0`, so a program that failed to compile is not run.

# Chapter 2: Variables

**1. On a system where `int` is 4 bytes, what is `sizeof(scores)` for `int scores[10]`?**

40 bytes.
Each `int` is 4 bytes, and the array has 10 elements, so `sizeof(scores)` is `4 * 10 = 40`.

**2. What does the following program print?**

```cpp
#include <iostream>

int main() {
    char c = 'C';
    c = c + 3;
    std::cout << c << std::endl;
    return 0;
}
```

It prints:

```
F
```

`'C'` has ASCII value 67.
Adding 3 gives 70, which is the ASCII value of `'F'`.

**3. What is wrong with the following code?**

```cpp
int data[3] = {10, 20, 30};
std::cout << data[3] << std::endl;
```

The array `data` has 3 elements with valid indices 0, 1, and 2.
`data[3]` is an out-of-bounds access, which is undefined behavior.
The last valid element is `data[2]`.

**4. Consider the following declarations:**

```cpp
int x = 42;
const int *p1 = &x;
int *const p2 = &x;
```

**Which one prevents you from changing the value being pointed to?**
`const int *p1` prevents you from changing the value being pointed to.
You cannot write `*p1 = 42`.

**Which one prevents you from changing where the pointer points?**
`int *const p2` prevents you from changing where the pointer points.
You cannot write `p2 = &other_variable`.
Note that `p2` must be initialized when declared because it is a `const` pointer --- it can never be reassigned.

**5. What does the following program print?**

```cpp
#include <iostream>

struct Punto {
    int x;
    int y;
};

int main() {
    Punto a = {3, 7};
    Punto b = a;
    b.x = 10;
    std::cout << a.x << " " << b.x << std::endl;
    return 0;
}
```

It prints:

```
3 10
```

When `b = a` is executed, all members of `a` are copied into `b`.
Modifying `b.x` does not affect `a.x` because `b` has its own copy of the data.

**6. Why is it important to initialize variables before using them? What could happen if you read from an uninitialized `int`?**

An uninitialized variable contains whatever garbage data was previously in that memory location.
Reading from an uninitialized `int` is undefined behavior.
The value could be anything --- zero, a large number, a negative number --- and it may be different each time you run the program.
This makes bugs extremely hard to track down because the program may appear to work sometimes and fail other times.

**7. If `short` is 2 bytes, what is the maximum value an `unsigned short` can hold? How does this differ from a signed `short`?**

An `unsigned short` with 2 bytes (16 bits) can hold values from 0 to 65,535 (2^16 - 1).
A signed `short` with 2 bytes can hold values from -32,768 to 32,767 (-2^15 to 2^15 - 1).
The signed version uses one bit for the sign, which halves the positive range but allows negative values.

**8. Write a program that declares a structure to hold information about a car (make, model, year) and creates an array of 3 cars. Print out each car's information.**

```cpp
#include <iostream>
#include <string>

struct Car {
    std::string make;
    std::string model;
    int year;
};

int main() {
    Car cars[3] = {
        {"Honda", "Civic", 1995},
        {"Toyota", "Corolla", 1998},
        {"Ford", "Mustang", 1994}
    };

    int count = sizeof(cars) / sizeof(cars[0]);

    for (int i = 0; i < count; i++) {
        std::cout << cars[i].year << " " << cars[i].make
                  << " " << cars[i].model << std::endl;
    }

    return 0;
}
```

**9. What does this expression return? Is `std::numeric_limits<double>::min()` a large negative number?**

```cpp
std::numeric_limits<std::uint8_t>::max()
```

`std::numeric_limits<std::uint8_t>::max()` returns `255` --- the largest value an 8-bit unsigned integer can hold.

`std::numeric_limits<double>::min()` is *not* a large negative number.
It returns the smallest *positive* normalized `double` value (approximately 2.2e-308).
To get the most negative `double`, use `std::numeric_limits<double>::lowest()`.

**10. What does this print?**

```cpp
#include <iostream>

int main() {
    auto a = 42;
    auto b = 42.0;
    auto c = 42 / 5;
    auto d = 42.0 / 5;
    std::cout << a << " " << b << " " << c << " " << d << "\n";
    return 0;
}
```

**What is the deduced type of each variable?**

It prints `42 42 8 8.4`.

- `auto a = 42;` deduces `int` (the literal `42` is `int`).
- `auto b = 42.0;` deduces `double` (the literal `42.0` is `double`).
- `auto c = 42 / 5;` deduces `int`.
  Both operands are `int`, so this is integer division: 42 / 5 == 8.
- `auto d = 42.0 / 5;` deduces `double`.
  One operand is `double`, so the other is converted and the division is floating point: 42.0 / 5 == 8.4.

`auto` is convenient, but you have to know the rules of the right-hand side to predict the type.

**11. Calculation: Given this declaration, what is the value at `grid[1][2]`?**

```cpp
int grid[3][4] = {
    {0, 1, 2, 3},
    {4, 5, 6, 7},
    {8, 9, 10, 11},
};
```

**What is `sizeof(grid)` on a system where `int` is 4 bytes?**
**How many `int` elements does `grid` hold in total?**

- `grid[1][2]` is `6`. `grid[1]` is the second row `{4, 5, 6, 7}`, and index `2` of that row is `6`.
- `sizeof(grid)` is `48` bytes. The grid has 3 * 4 == 12 `int` elements, and `int` is 4 bytes, so 12 * 4 == 48.
- The grid holds 12 `int` elements total.

**12. What does this print?**

```cpp
#include <iostream>

int main() {
    unsigned char x = 250;
    x = x + 10;
    std::cout << static_cast<int>(x) << "\n";
    return 0;
}
```

**Why does `unsigned char` produce that result instead of `260`?**

It prints `4`.

`x` is an 8-bit `unsigned char`, so it can hold values from 0 to 255.
The arithmetic `x + 10` actually happens in `int` (both operands are promoted first), so it computes 260 exactly --- but 260 does not fit in 8 bits.
Storing it back into the `unsigned char` is where the **wraparound** happens: the value is reduced modulo 256, so 260 becomes 260 - 256 = 4.
This is well-defined behavior for unsigned types --- the standard guarantees the result is taken modulo 2^N.
(Signed integer overflow is **undefined** behavior, which you will learn more about in Chapter 7.)

The `static_cast<int>(x)` is just so `std::cout` prints `x` as a number instead of as a character; without it, `x` would be printed as the unprintable character with code 4.

**13. What does this print? Use the ASCII table to figure it out without running the code.**

```cpp
#include <iostream>

int main() {
    char a = 'a';
    char b = a + 4;
    std::cout << b << " " << static_cast<int>(b) << std::endl;
    return 0;
}
```

It prints `e 101`.

From the ASCII table, `'a'` is 97.
`a + 4` is 101, which the ASCII table maps to `'e'`.
When `b` is sent to `std::cout` as a `char`, it is displayed as the glyph `e`.
When `static_cast<int>(b)` is sent, it is displayed as the number `101`.

Same byte, two different displays --- the type controls which one you see.

**14. Why might you use `std::int32_t` instead of `int` when reading bytes from a file? What does each of these declarations cost you in safety: `int x = 3.7;`, `int x(3.7);`, `int x{3.7};`?**

`int` is only required to be at least 16 bits wide; on most desktop platforms it happens to be 32 bits, but the standard does not promise that.
When you read raw bytes from a file --- where the file format says "this field is exactly 4 bytes" --- you want a type that is *guaranteed* to be 32 bits everywhere your code runs.
`std::int32_t` from `<cstdint>` is exactly that.

For the three initializations of `int x` from `3.7`:

- `int x = 3.7;` --- compiles. `3.7` is implicitly converted to `int` and truncated to `3`. The compiler may warn, but the conversion is allowed.
- `int x(3.7);` --- compiles. Same truncation; same warning behavior.
- `int x{3.7};` --- ERROR. Brace initialization rejects the narrowing conversion at compile time, which catches the data loss before it can hide a bug.

**15. Given this struct, write the equivalent designated-initializer form for the brace initialization shown:**

```cpp
struct Album {
    std::string artist;
    std::string title;
    int year;
    int tracks;
};

Album smash = {"Hanson", "Middle of Nowhere", 1997, 13};
```

**What would `Album partial = {.artist = "Hanson"};` leave the other members holding?**

```cpp
Album smash = {
    .artist = "Hanson",
    .title  = "Middle of Nowhere",
    .year   = 1997,
    .tracks = 13,
};
```

For `Album partial = {.artist = "Hanson"};`, the omitted members are value-initialized --- `title` becomes the empty string `""`, and `year` and `tracks` become `0`.

**16. Why does `sizeof` return `std::size_t` instead of `int`? Name the two guarantees `std::size_t` gives you that no single named integer type (like `int` or `long`) can promise on every platform.**

`sizeof` must be able to report the size of *any* object the platform can create, and no named integer type fits that job everywhere: `int` is 4 bytes on most modern systems and caps out around 2.1 billion, which is smaller than objects a 64-bit machine can hold, and `long` changes width between platforms (8 bytes on 64-bit Linux, 4 bytes on 64-bit Windows).

The two guarantees:

1. `std::size_t` is unsigned, matching the fact that a size can never be negative.
2. It is defined by each platform to be big enough to hold the size of the largest object that platform supports --- 8 bytes on a typical 64-bit system, 4 bytes on a 32-bit system.

# Chapter 3: Strings

**1. What is the difference between `std::cin >> str` and `std::getline(std::cin, str)`? When would you use each one?**

`std::cin >> str` reads one word at a time, stopping at the first whitespace character (space, tab, or newline).
`std::getline(std::cin, str)` reads an entire line of input, including spaces, until it hits a newline.

Use `std::cin >>` when you want to read a single word or token.
Use `std::getline()` when you need to read input that may contain spaces, such as a full name or a sentence.

**2. What does the following code print?**

```cpp
std::string a = "Ice";
std::string b = a + " " + a + " Baby";
std::cout << b << std::endl;
std::cout << b.size() << std::endl;
```

It prints:

```
Ice Ice Baby
12
```

The string `b` is built by concatenating `"Ice"`, `" "`, `"Ice"`, and `" Baby"`, producing `"Ice Ice Baby"` which has 12 characters.

**3. What is `std::string("Hola").at(4)`? What about `std::string("Hola")[4]`?**

`std::string("Hola").at(4)` throws a `std::out_of_range` exception.
The string `"Hola"` has indices 0 through 3, so index 4 is out of bounds and `.at()` detects this and throws.

`std::string("Hola")[4]` accesses the null terminator character `'\0'`.
The `[]` operator does not perform bounds checking, and `std::string` stores a null terminator at position `size()`, so `[4]` returns `'\0'`.

**4. What is the value of `pos` after this code runs?**

```cpp
std::string s = "MMMBop ba duba dop";
std::size_t pos = s.find("dop");
```

`pos` is 15.
The substring `"dop"` starts at index 15 in the string `"MMMBop ba duba dop"`.

**5. Where is the bug in this code?**

```cpp
std::string greeting = "Hello, " + "world!";
std::cout << greeting << std::endl;
```

You cannot concatenate two string literals with `+`.
Both `"Hello, "` and `"world!"` are C-style string literals (character arrays), not `std::string` objects.
At least one side of `+` must be a `std::string`.
Fix it by making one side a `std::string`:

```cpp
std::string greeting = std::string("Hello, ") + "world!";
```

**6. Where is the bug in this program?**

```cpp
#include <iostream>
#include <string>

int main() {
    int count;
    std::string name;
    std::cout << "how many? ";
    std::cin >> count;
    std::cout << "your name? ";
    std::getline(std::cin, name);
    std::cout << name << ": " << count << std::endl;
    return 0;
}
```

After `std::cin >> count` reads the integer, the newline character from pressing Enter is left in the input buffer.
The subsequent `std::getline()` sees that leftover newline and immediately returns an empty string without waiting for user input.
Fix it by adding `std::cin.ignore()` between the `>>` and `getline()` calls:

```cpp
std::cin >> count;
std::cin.ignore();
std::getline(std::cin, name);
```

**7. What does this code print?**

```cpp
std::string s = "Bailamos";
for (char c : s) {
    if (c == 'a') {
        std::cout << '@';
    } else {
        std::cout << c;
    }
}
std::cout << std::endl;
```

It prints:

```
B@il@mos
```

The loop replaces every lowercase `'a'` with `'@'`.
The `'B'` is uppercase and not affected.

**8. If `std::stoi("42abc")` returns `42`, what do you think `std::stoi("abc42")` does?**

`std::stoi("abc42")` throws a `std::invalid_argument` exception.
`std::stoi` starts parsing from the beginning of the string.
`"42abc"` starts with valid digits so it parses `42` and stops at `'a'`.
`"abc42"` starts with non-digit characters so there is nothing valid to parse, and it throws an exception.

**9. Write a program that asks the user for their full name using `std::getline()`, then prints:**

- **the number of characters in their name**
- **their name in reverse (print each character from last to first)**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string name;

    std::cout << "Enter your full name: ";
    std::getline(std::cin, name);

    std::cout << "Your name has " << name.size() << " characters." << std::endl;

    std::cout << "Reversed: ";
    for (int i = static_cast<int>(name.size()) - 1; i >= 0; i--) {
        std::cout << name[i];
    }
    std::cout << std::endl;

    return 0;
}
```

**10. What does this print?**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string lyric = "Mmm bop, ba duba dop";
    lyric.replace(0, 3, "Pop");
    std::cout << lyric << "\n";
    return 0;
}
```

It prints:

```
Pop bop, ba duba dop
```

`replace(pos, len, str)` removes `len` characters starting at index `pos` and inserts `str` in their place.
Here it removes the 3 characters `"Mmm"` starting at index 0 and inserts `"Pop"`, leaving the rest of the string unchanged.
Note that the inserted string does not have to be the same length as the removed range.

**11. What does this print?**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string title = "Wannabe";
    std::cout << title.substr(0, 4) << "\n";
    std::cout << title.substr(3) << "\n";
    std::cout << title.substr(3, 100) << "\n";
    return 0;
}
```

**The third call passes a length that runs off the end of the string.**
**Does it crash, throw, or do something else?**

It prints:

```
Wann
nabe
nabe
```

- `title.substr(0, 4)` extracts 4 characters starting at index 0: `"Wann"`.
- `title.substr(3)` (no length argument) extracts everything from index 3 to the end of the string: `"nabe"`.
- `title.substr(3, 100)` asks for 100 characters starting at index 3, but there are only 4 characters left in the string.
  `substr` does not crash or throw --- it silently clamps the requested length to whatever is available, so you get `"nabe"` again.

(If the *starting* index were past the end of the string, `substr` would throw `std::out_of_range`. Only an over-long *length* is silently clamped.)

**12. Think about it: What does this print?**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string a = "Wonderwall";
    std::string b = "wonderwall";
    std::cout << (a == b) << "\n";
    std::cout << (a < b) << "\n";
    return 0;
}
```

**String comparison is case-sensitive.**
**Why is `a < b` true even though the words are spelled the same?**
**What would you change to make the two strings compare equal regardless of case?**

It prints:

```
0
1
```

`std::string` comparison compares characters by their numeric (ASCII) values.
`'W'` is ASCII 87 and `'w'` is ASCII 119, so the very first character of `a` is *less than* the first character of `b`, which makes the entire string `a` less than `b`.
Equality (`==`) returns `0` (false) because the first characters differ; ordering (`<`) returns `1` (true) because uppercase letters come before lowercase ones in ASCII.

To compare case-insensitively you have to normalize the case yourself first --- for example, copy both strings, convert each character with `std::tolower` from `<cctype>`, then compare:

```cpp
#include <cctype>

std::string lower(std::string s) {
    for (char &c : s) c = static_cast<char>(std::tolower(static_cast<unsigned char>(c)));
    return s;
}

bool equal_ignore_case(const std::string &x, const std::string &y) {
    return lower(x) == lower(y);
}
```

`std::string` has no built-in case-insensitive compare; you build it yourself like this.

**13. What does this print?**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string s = "café";
    std::cout << s << " " << s.size() << "\n";
    return 0;
}
```

**`c`, `a`, and `f` are ASCII, but `é` is U+00E9, which UTF-8 encodes as 2 bytes.**
**What does `s.size()` report, and why is it not 4?**

It prints:

```
café 5
```

The string has 4 visible characters but takes 5 bytes in UTF-8.
`c`, `a`, and `f` are ASCII and take one byte each (3 bytes).
`é` is Unicode code point U+00E9, which UTF-8 encodes as the two bytes `0xC3 0xA9` (2 bytes).
3 + 2 = 5.

`std::string::size()` always reports bytes, not characters.
For a pure-ASCII string the two would be the same, but as soon as a non-ASCII character shows up, the byte count exceeds the human "character" count.

**14. Where is the bug? One of these two lines compiles and one does not. Which one fails, why, and what type does the other one produce?**

```cpp
#include <string>
using namespace std::string_literals;

auto a = "Genie "  + "in a bottle";
auto b = "Genie "s + "in a bottle";
```

Line `a` does not compile: both operands are plain string literals (character arrays that decay to `const char*`), and there is no `operator+` for two raw character pointers.
You cannot concatenate two C-style strings with `+`.

Line `b` compiles.
The `s` suffix turns `"Genie "` into a `std::string`, and `std::string` *does* overload `operator+` to accept a `const char*` on the right.
The result is a `std::string` containing `"Genie in a bottle"`.

**15. What does this print?**

```cpp
#include <iostream>
#include <string>
using namespace std::string_literals;

int main() {
    auto greeting = "Bonjour";
    auto farewell = "Adieu"s;
    std::cout << greeting << " is "
              << sizeof(greeting) << " bytes\n";
    std::cout << farewell << " has "
              << farewell.size() << " characters\n";
}
```

**Why is `sizeof(greeting)` not the number of characters in `"Bonjour"`?**

The program prints something like:

```
Bonjour is 8 bytes
Adieu has 5 characters
```

`auto greeting = "Bonjour";` deduces `const char*` --- a *pointer*, not a string.
`sizeof(greeting)` therefore reports the size of a pointer (8 bytes on a 64-bit system, 4 bytes on a 32-bit system) regardless of how long the actual text is.
To get the character count of a string literal at compile time you would need an array (`auto greeting = "Bonjour";` is a pointer; `const char greeting[] = "Bonjour";` is an 8-byte array including the null terminator) or, easier, the `s` suffix.

`auto farewell = "Adieu"s;` deduces `std::string`, so `farewell.size()` returns the actual number of characters: `5`.

# Chapter 4: Expressions

**1. What is the difference between `7 / 2` and `7.0 / 2` in C++? Why does it matter?**

`7 / 2` performs integer division and produces `3`.
The fractional part is discarded because both operands are integers.

`7.0 / 2` performs floating-point division and produces `3.5`.
Because at least one operand is a floating-point type (`7.0` is a `double`), the other operand is converted to `double` before the division.

This matters because integer division silently drops the decimal part, which can lead to incorrect results if you expect a fractional answer.

**2. What does the following code print?**

```cpp
int a = 10;
int b = a++;
int c = ++a;
std::cout << a << " " << b << " " << c << std::endl;
```

It prints:

```
12 10 12
```

- `b = a++`: postfix returns the current value of `a` (10) and then increments `a` to 11. So `b` is 10, `a` is 11.
- `c = ++a`: prefix increments `a` to 12 first, then returns the new value. So `c` is 12, `a` is 12.

**3. What is the value of each expression?**

- `17 % 5` = **2** (17 = 3 * 5 + 2)
- `20 % 4` = **0** (20 = 5 * 4 + 0)
- `3 % 7` = **3** (3 = 0 * 7 + 3, since 3 is less than 7)
- `-17 % 5` = **-2** (the result takes the sign of the left operand: -17 / 5 truncates to -3, and -17 - (-3 * 5) = -2)

**4. What does this expression evaluate to?**

```cpp
int x = 0;
bool result = (x != 0) && (100 / x > 5);
```

**Why does it not crash even though `x` is `0`?**

`result` is `false`.

It does not crash because of short-circuit evaluation.
The left side `(x != 0)` evaluates to `false`.
Since `&&` requires both sides to be true and the left side is already `false`, the right side `(100 / x > 5)` is never evaluated.
The division by zero never happens.

**5. Where is the bug?**

```cpp
int x = 5;
if (x = 10) {
    std::cout << "x is 10" << std::endl;
}
```

The condition uses `=` (assignment) instead of `==` (comparison).
`x = 10` assigns 10 to `x` and then the expression evaluates to 10, which is non-zero and therefore `true`.
The `if` block always executes regardless of `x`'s original value.
The fix is to use `==`:

```cpp
if (x == 10) {
```

**6. Where is the bug?**

```cpp
int flags = 10;
if (flags & 2 == 2) {
    std::cout << "bit is set" << std::endl;
}
```

The `==` operator has higher precedence than `&`.
So the expression is parsed as `flags & (2 == 2)`, which evaluates to `flags & 1`, not `(flags & 2) == 2`.
The fix is to add parentheses:

```cpp
if ((flags & 2) == 2) {
```

**7. What does this code print?**

```cpp
int score = 85;
std::string grade = (score >= 90) ? "A"
                  : (score >= 80) ? "B"
                  : (score >= 70) ? "C"
                  : "F";
std::cout << grade << std::endl;
```

It prints:

```
B
```

`score` is 85.
The first condition `score >= 90` is false, so it moves to the next.
The second condition `score >= 80` is true, so `grade` is set to `"B"`.

**8. Write a short program that asks the user for an integer and prints whether it is even or odd, positive or negative (or zero), using the modulo and comparison operators.**

```cpp
#include <iostream>

int main() {
    int n;

    std::cout << "Enter an integer: ";
    std::cin >> n;

    if (n % 2 == 0) {
        std::cout << n << " is even" << std::endl;
    } else {
        std::cout << n << " is odd" << std::endl;
    }

    if (n > 0) {
        std::cout << n << " is positive" << std::endl;
    } else if (n < 0) {
        std::cout << n << " is negative" << std::endl;
    } else {
        std::cout << n << " is zero" << std::endl;
    }

    return 0;
}
```

**9. What does this print?**

```cpp
#include <iostream>

int main() {
    int x = 10;
    x += 5;
    x *= 2;
    x -= 3;
    x /= 4;
    x %= 5;
    std::cout << x << "\n";
    return 0;
}
```

**Walk through each line and show the value of `x` after that line runs.**

It prints `1`.

| Line       | New value of `x` |
|:-----------|:----------------:|
| `x = 10`   | 10               |
| `x += 5`   | 15               |
| `x *= 2`   | 30               |
| `x -= 3`   | 27               |
| `x /= 4`   | 6 (integer div)  |
| `x %= 5`   | 1                |

Integer division drops the remainder, so `27 / 4` is `6` rather than `6.75`.
`6 % 5` is then `1`.

**10. Think about it: Without using parentheses, what does C++ make of the following expression?**

```cpp
bool result = a < b && c == d || !e;
```

**List the operators in the order C++ evaluates them, then rewrite the expression with parentheses that make the precedence explicit.**
**Why is the second form preferable even though both produce the same result?**

Operator precedence in this expression, from highest to lowest:

1. `!e` (unary NOT) is evaluated first.
2. `a < b` and `c == d` (relational and equality) are evaluated next.
3. `a < b && c == d` (logical AND) binds more tightly than `||`.
4. `... || !e` (logical OR) is evaluated last.

So C++ reads it as `((a < b) && (c == d)) || (!e)`.

The explicit version is preferable because it costs nothing to read (no precedence rules to recall) and it removes any temptation to "fix" it later by reordering operators.
You may remember the precedence rules today; the next reader of the code (including future-you) might not.
The Tip in this chapter recommends parentheses whenever you mix logical operators for exactly this reason.

**11. What does this print?**

```cpp
#include <iostream>

int main() {
    char a = 'A';
    char b = 'B';
    auto sum = a + b;
    std::cout << sum << " " << sizeof(sum) << "\n";
    return 0;
}
```

**What is the deduced type of `sum`?**
**Why is `sizeof(sum)` not `1`?**

It prints `131 4` on a typical system.

`a` is `'A'` (65) and `b` is `'B'` (66).
Before `+` runs, both operands are widened to `int` by **integer promotion** --- arithmetic on anything narrower than `int` always promotes first.
The result is therefore `int`, with value `65 + 66 = 131`.
That is why `auto sum` deduces `int` and `sizeof(sum)` is `4` (or whatever an `int` is on your system), not `1`.

If you actually wanted a `char` back, you would have to write `char sum = a + b;` and accept the truncation --- on most systems `char` is signed with a maximum of 127, so storing `131` wraps it to `-125`.

**12. Where is the bug?**

```cpp
#include <iostream>

int main() {
    int          temperature = -5;
    unsigned int threshold   =  0;
    if (temperature < threshold) {
        std::cout << "cold\n";
    } else {
        std::cout << "warm\n";
    }
    return 0;
}
```

**Which branch runs, and why?**
**How would you fix the program so that `-5 < 0` evaluates the way the reader expects?**

It prints `warm`, which is the wrong branch.

`temperature` is `int` and `threshold` is `unsigned int`.
The two operands have the same width but different signedness, so the **usual arithmetic conversions** convert `temperature` to `unsigned int`.
`-5` reinterpreted as a 32-bit unsigned value is `4'294'967'291`, which is *not* less than `0`, so the `else` branch runs.

Two fixes:

- Make both operands signed: declare `threshold` as `int`, or
- Convert explicitly so the reader sees the conversion: `if (temperature < static_cast<int>(threshold))`.

The deeper lesson is to avoid mixing signed and unsigned arithmetic.
Modern compilers will warn (`-Wsign-compare`); listen to that warning.

# Chapter 5: Control Flow

**1. Think about it: When would you choose a `do-while` loop over a `while` loop? Describe a scenario where `do-while` is clearly the better choice and explain why.**

You would choose a `do-while` loop when the loop body must execute at least once before the condition is tested.
A classic example is an input validation loop where you want to ask the user for input and then check if it is valid.
With a `while` loop you would have to duplicate the prompt before the loop to set up the first test, but a `do-while` handles this naturally.
Another example is a menu system: you always want to display the menu at least once before checking if the user chose to quit.

**2. What does this print?**

```cpp
for (int i = 0; i < 5; i++) {
    if (i == 3)
        continue;
    std::cout << i << " ";
}
std::cout << "\n";
```

It prints:

```
0 1 2 4
```

The loop iterates from 0 to 4.
When `i` is 3, `continue` skips the rest of the loop body (the `std::cout`), so 3 is not printed.

**3. What does this print?**

```cpp
int x = 2;
switch (x) {
case 1:
    std::cout << "uno ";
case 2:
    std::cout << "dos ";
case 3:
    std::cout << "tres ";
    break;
default:
    std::cout << "other ";
}
std::cout << "\n";
```

It prints:

```
dos tres
```

`x` is 2, so execution jumps to `case 2`.
There is no `break` after `case 2`, so execution falls through into `case 3`, printing `"tres "`.
The `break` in `case 3` stops the fall-through.

**4. Where is the bug?**

```cpp
int i;
int total = 0;
for (i = 0; i < 10; i++);
{
    total += i;
}
std::cout << "Total: " << total << "\n";
```

There is a stray semicolon at the end of the `for` line: `for (i = 0; i < 10; i++);`.
The semicolon makes the `for` loop's body an empty statement, so the loop runs 10 times doing nothing.
The block `{ total += i; }` is a separate block that runs once after the loop finishes, when `i` is 10.
The program prints `Total: 10` instead of the intended `Total: 45`.
The fix is to remove the semicolon after the `for` statement.

**5. Calculation: How many times does the body of this loop execute?**

```cpp
int count = 0;
int i = 10;
do {
    count++;
    i--;
} while (i > 10);
```

The body executes **1 time**.
A `do-while` loop always executes the body at least once before testing the condition.
After the first iteration, `i` is 9, and the condition `i > 10` is false, so the loop stops.
`count` is 1.

**6. What does this print?**

```cpp
for (int i = 1; i <= 20; i++) {
    if (i % 3 == 0 && i % 5 == 0) {
        std::cout << "both ";
    } else if (i % 3 == 0) {
        std::cout << "tres ";
    } else if (i % 5 == 0) {
        std::cout << "cinco ";
    }
}
std::cout << "\n";
```

It prints:

```
tres cinco tres tres cinco tres both tres cinco
```

The numbers from 1 to 20 that are divisible by 3 or 5:

- 3: tres
- 5: cinco
- 6: tres
- 9: tres
- 10: cinco
- 12: tres
- 15: both (divisible by both 3 and 5)
- 18: tres
- 20: cinco

Numbers not divisible by 3 or 5 produce no output.

**7. Where is the bug?**

```cpp
int n = 0;
while (n != 10) {
    std::cout << n << " ";
    n += 3;
}
```

`n` starts at 0 and increases by 3 each iteration: 0, 3, 6, 9, 12, 15, ...
The value 10 is never reached, so the condition `n != 10` is always true and the loop runs forever.
The fix is to use `<` instead of `!=`:

```cpp
while (n < 10) {
```

This makes the loop safe even if `n` skips over the exact target.

**8. Write a program that asks the user for a number between 1 and 7 and prints the day of the week using a `switch` statement. If the number is out of range, print an error message. Use a `do-while` loop to keep asking until the user enters `0` to quit.**

```cpp
#include <iostream>

int main() {
    int choice;

    do {
        std::cout << "Enter a day (1-7, 0 to quit): ";
        std::cin >> choice;

        switch (choice) {
        case 1:
            std::cout << "Monday" << std::endl;
            break;
        case 2:
            std::cout << "Tuesday" << std::endl;
            break;
        case 3:
            std::cout << "Wednesday" << std::endl;
            break;
        case 4:
            std::cout << "Thursday" << std::endl;
            break;
        case 5:
            std::cout << "Friday" << std::endl;
            break;
        case 6:
            std::cout << "Saturday" << std::endl;
            break;
        case 7:
            std::cout << "Sunday" << std::endl;
            break;
        case 0:
            std::cout << "Adios!" << std::endl;
            break;
        default:
            std::cout << "Invalid number. Try 1-7 or 0 to quit." << std::endl;
            break;
        }
    } while (choice != 0);

    return 0;
}
```

**9. What does this print?**

```cpp
#include <iostream>

int main() {
    for (int row = 1; row <= 3; ++row) {
        for (int col = 1; col <= row; ++col) {
            std::cout << "*";
        }
        std::cout << "\n";
    }
    return 0;
}
```

**Then change the inner loop to `for (int col = 1; col <= 4 - row; ++col)` and predict the new output.**

The first version prints

```
*
**
***
```

The outer loop runs `row` from 1 to 3 and the inner loop prints `row` stars on each line.

Replacing the inner loop with `for (int col = 1; col <= 4 - row; ++col)` flips the pattern, because now each row prints `4 - row` stars: 3 on the first row, 2 on the second, 1 on the third.

```
***
**
*
```

**10. What does this print?**

```cpp
#include <iostream>
#include <vector>
#include <string>

int main() {
    std::vector<std::string> tracks = {"Wonderwall", "Creep",
                                       "Linger"};
    for (const std::string &track : tracks) {
        std::cout << "- " << track << "\n";
    }
    return 0;
}
```

**Why does the loop variable use `const std::string &` instead of just `std::string`?**
**(`std::vector` is the topic of Chapter 8 and references are introduced in Chapter 6 --- come back to this exercise after those chapters if the syntax is unfamiliar.)**

It prints:

```
- Wonderwall
- Creep
- Linger
```

Using `const std::string &` instead of plain `std::string` avoids copying each string for every iteration --- the loop binds the reference directly to the element in the vector.
The `const` makes it clear that the loop body will not modify the elements (and lets the compiler help enforce that).
For a tiny type like `int` the copy is free and you can just write `int x : numbers`, but for `std::string`, large structs, or anything that owns memory, prefer `const &`.

**11. Write a program that uses `break` to find the first negative number in an array. Use the array `int values[] = {3, 7, 2, -5, 4, -1};`. Print the index and value of the first negative number you find. If no negative number is found, print `"none"`.**

```cpp
#include <iostream>

int main() {
    int values[] = {3, 7, 2, -5, 4, -1};
    int size = sizeof(values) / sizeof(values[0]);

    int found_index = -1;
    for (int i = 0; i < size; ++i) {
        if (values[i] < 0) {
            found_index = i;
            break;
        }
    }

    if (found_index >= 0) {
        std::cout << "first negative is " << values[found_index]
                  << " at index " << found_index << "\n";
    } else {
        std::cout << "none\n";
    }

    return 0;
}
```

`break` exits the `for` loop the moment we find a negative element, so we do not waste time scanning the rest of the array.
The sentinel `found_index = -1` lets us tell "found nothing" apart from "found something at index 0" after the loop.

**12. Think about it: When would you intentionally let a `switch` case fall through into the next case, and how do you tell the compiler the fall-through is intentional rather than an accidental missing `break`?**

Fall-through is useful when several cases should run the same code.
A common example is grouping characters that should be treated identically:

```cpp
switch (c) {
case 'a':
case 'e':
case 'i':
case 'o':
case 'u':
    std::cout << "vowel\n";
    break;
default:
    std::cout << "consonant\n";
    break;
}
```

Each empty `case` falls through into the next one, so any vowel ends up running the same body.
This pattern is so idiomatic that no annotation is needed; the empty cases make the intent obvious.

When the fall-through is between *non-empty* cases, the C++17 attribute `[[fallthrough]]` tells both the compiler and human readers that the missing `break` is intentional:

```cpp
switch (mode) {
case 1:
    setup();
    [[fallthrough]];
case 2:
    run();
    break;
}
```

Without `[[fallthrough]]`, modern compilers warn about the missing `break` because that is almost always a bug.

**13. What does this print? And what is the scope of `pos`?**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string lyric = "Mr. Jones and me, "
                        "tell each other fairy tales";
    if (auto pos = lyric.find("Jones");
        pos != std::string::npos) {
        std::cout << "found at " << pos << "\n";
    }
    // could you write `std::cout << pos;` here?
    return 0;
}
```

**Rewrite the `if` without using the initializer form.**
**Why is the original better?**

It prints `found at 4`.

`lyric.find("Jones")` searches the string for `"Jones"` and returns the index where it starts --- in `"Mr. Jones and me, tell each other fairy tales"`, that is position `4`.
The condition `pos != std::string::npos` is true, so the body runs.

`pos` is in scope only inside the `if` (and its `else`, if there were one).
Writing `std::cout << pos;` after the `if` is a compile error --- the name no longer exists.

The version without the initializer would be:

```cpp
auto pos = lyric.find("Jones");
if (pos != std::string::npos) {
    std::cout << "found at " << pos << "\n";
}
```

The original is better because it makes the intent visible: `pos` is only meaningful inside the `if`.
The non-initializer version leaves `pos` lying around in the surrounding scope, where a later reader might accidentally read it (and get `npos` from a missing find) or reuse the name for something else.

**14. What does this print? The first `latefees` program, the one with no check after the loop, is run like this:**

```
echo 2 4 six 8 | ./latefees
```

**What does it print, and what happens to the `8`?**

```
You owe Blockbuster $6
```

The loop reads `2` and `4` and adds them up.
The third read finds `six`, which is not an `int`, so the read fails and the loop ends.
The `8` is never read.
This version has no check after the loop, so it prints the total of the two fees it did read, as if the list had been complete.

**15. Calculation: How many times does the body of this loop run when the input is `1 2 3 4.5 6`, and what does the program print?**

```cpp
#include <iostream>

int main() {
    int n;
    int count = 0;
    int total = 0;

    while (std::cin >> n) {
        count++;
        total += n;
    }

    std::cout << count << " " << total << "\n";
    return 0;
}
```

The body runs 4 times, and the program prints `4 10`.

The first three reads take `1`, `2`, and `3`.
The fourth read starts at `4.5`.
An `int` cannot contain a `.`, so `>>` takes the `4` and stops there, and that read succeeds.
The fifth read starts at `.5`, which is not the start of an `int`, so it fails and the loop ends.
The `6` is never read.
After the loop `std::cin.eof()` is false, because the loop was stopped by bad input and not by the end of the input.

**16. Where is the bug? This program is supposed to print the total, or complain when the input has something in it that is not a fee. It prints `That is not a fee` even when the input is `3 3 5`.**

```cpp
#include <iostream>

int main() {
    int total = 0;
    int fee;

    while (std::cin >> fee) {
        total += fee;
    }

    if (std::cin) {
        std::cout << "You owe Blockbuster $" << total << "\n";
    } else {
        std::cout << "That is not a fee\n";
    }
    return 0;
}
```

The loop ends only when a read fails, so `std::cin` is always false once the loop is over.
The `if (std::cin)` after the loop can never be true, whatever the input was.

The question to ask after the loop is *why* the read failed, and that is what `eof()` answers:

```cpp
if (std::cin.eof()) {
    std::cout << "You owe Blockbuster $" << total << "\n";
} else {
    std::cout << "That is not a fee\n";
}
```

**17. Think about it: A loop that reads `int` values with `while (std::cin >> n)` can stop before the end of the input. Can a loop that reads `std::string` values with `while (std::cin >> word)` do the same? Why or why not?**

No.
A read into an `int` fails when the next thing in the input is not a number, so bad input can stop that loop early.
A read into a `std::string` takes any run of characters up to the next whitespace, so no input is invalid for it.
The only thing that makes that read fail is running out of input, so the loop always reaches the end.

**18. Write a program that reads words until the input ends, then prints how many words it read and how many of them were `da`. Test it three ways: by typing the words and ending the input from the keyboard, with a pipe, and with `<` and a file you create. With the pipe, `echo da ba dee da ba daa | ./dabadee` should print `6 words, 2 of them da`.**

```cpp
#include <iostream>
#include <string>

int main() {
    std::string word;
    int words = 0;
    int das = 0;

    while (std::cin >> word) {
        words++;
        if (word == "da") {
            das++;
        }
    }

    std::cout << words << " words, " << das << " of them da\n";
    return 0;
}
```

From the keyboard, type the words, press Enter, and then press Ctrl+D on Linux or macOS, or Ctrl+Z and then Enter on Windows:

```
./dabadee
da ba dee da ba daa
6 words, 2 of them da
```

With a pipe:

```
echo da ba dee da ba daa | ./dabadee
6 words, 2 of them da
```

With a file called `blue.txt` that holds the same line:

```
./dabadee < blue.txt
6 words, 2 of them da
```

The program needs no check after the loop.
A read into a `std::string` cannot fail on bad input, so when the loop ends, the input has ended.

# Chapter 6: Functions

**1. Think about it: Why does C++ pass arguments by value by default instead of by reference? What advantage does this give you in terms of reasoning about your code?**

Pass-by-value gives you a guarantee that the function cannot modify the caller's variable.
When you pass by value, the function gets its own copy, so you can reason about your code locally --- you know that calling a function will not change your variables unexpectedly.
This makes code easier to understand and debug because you do not need to look inside a function to know whether it modifies its arguments.

**2. What does this print?**

```cpp
void mystery(int a, int &b) {
    a = a + 10;
    b = b + 10;
}

int main() {
    int x = 5, y = 5;
    mystery(x, y);
    std::cout << x << " " << y << "\n";
    return 0;
}
```

It prints:

```
5 15
```

`a` is passed by value, so modifying it inside `mystery` does not affect `x`.
`b` is passed by reference, so adding 10 to `b` modifies `y` directly.

**3. Calculation: What does `factorial(6)` return, using the recursive factorial function shown in this chapter?**

`factorial(6)` returns **720**.

6! = 6 * 5 * 4 * 3 * 2 * 1 = 720.

**4. Where is the bug?**

```cpp
int countdown(int n) {
    return n + countdown(n - 1);
}
```

There is no base case.
The function calls itself forever (with decreasing values of `n` passing through 0 and into negative numbers) until the stack overflows and the program crashes.
The fix is to add a base case:

```cpp
int countdown(int n) {
    if (n <= 0) {
        return 0;
    }
    return n + countdown(n - 1);
}
```

**5. What does this print?**

```cpp
void greet(const std::string &name) {
    std::cout << "Hola, " << name << "\n";
}

void greet(const std::string &name, int times) {
    for (int i = 0; i < times; i++) {
        std::cout << "Hola, " << name << "! ";
    }
    std::cout << "\n";
}

int main() {
    greet("Mack");
    greet("Mack", 3);
    return 0;
}
```

It prints:

```
Hola, Mack
Hola, Mack! Hola, Mack! Hola, Mack!
```

The first call matches the one-parameter overload.
The second call matches the two-parameter overload, which prints the greeting 3 times on one line.

**6. Where is the bug?**

```cpp
void set_volume(int volume = 5, const std::string &song) {
    std::cout << song << " at " << volume << "\n";
}
```

Default parameters must appear at the end of the parameter list.
Here, `volume` has a default value but `song` (which comes after it) does not.
This is a compilation error.
The fix is to reorder the parameters:

```cpp
void set_volume(const std::string &song, int volume = 5) {
    std::cout << song << " at " << volume << "\n";
}
```

**7. What does this print?**

```cpp
int apply(int (*func)(int, int), int a, int b) {
    return func(a, b);
}

int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

int main() {
    std::cout << apply(add, 3, 4) << "\n";
    std::cout << apply(mul, 3, 4) << "\n";
    return 0;
}
```

It prints:

```
7
12
```

`apply(add, 3, 4)` calls `add(3, 4)` which returns 3 + 4 = 7.
`apply(mul, 3, 4)` calls `mul(3, 4)` which returns 3 * 4 = 12.

**8. What does this print?**

```cpp
struct Volume {
    int level;
};

Volume operator+(const Volume &a, const Volume &b) {
    return Volume{a.level + b.level};
}

bool operator>(const Volume &a, const Volume &b) {
    return a.level > b.level;
}

int main() {
    Volume a{5};
    Volume b{6};
    Volume c = a + b;
    std::cout << c.level << std::endl;
    std::cout << (a > b) << std::endl;
    return 0;
}
```

It prints:

```
11
0
```

`a + b` calls `operator+`, which adds the levels: 5 + 6 = 11.
`a > b` calls `operator>`, which compares 5 > 6, which is false (0).

**9. Think about it: Why should you not overload `&&` and `||`? What behavior do the built-in versions have that overloaded versions lose?**

The built-in `&&` and `||` use **short-circuit evaluation**: the right operand is only evaluated if the left operand does not already determine the result.
For example, `ptr != nullptr && ptr->valid()` is safe because if `ptr` is null, the right side is never evaluated.

When you overload `&&` or `||`, both operands are always evaluated before the operator function is called, because function arguments are evaluated before the function runs.
This means `ptr != nullptr && ptr->valid()` would crash if `ptr` is null, because `ptr->valid()` would be evaluated regardless.

**10. Write a program that defines a function `is_even` that returns `true` if a number is even and `false` otherwise. Write a second function `count_if` that takes an array of integers, its size, and a function pointer to a predicate (a function that takes an `int` and returns `bool`). `count_if` should return how many elements satisfy the predicate. Test it by counting the even numbers in an array.**

```cpp
#include <iostream>

bool is_even(int n) {
    return n % 2 == 0;
}

int count_if(const int arr[], int size, bool (*predicate)(int)) {
    int count = 0;
    for (int i = 0; i < size; i++) {
        if (predicate(arr[i])) {
            count++;
        }
    }
    return count;
}

int main() {
    int numbers[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    int size = sizeof(numbers) / sizeof(numbers[0]);

    int evens = count_if(numbers, size, is_even);
    std::cout << "Even numbers: " << evens << std::endl;

    return 0;
}
```

This prints `Even numbers: 5` because there are 5 even numbers (2, 4, 6, 8, 10) in the array.

**11. Where is the bug? A coworker has a `helpers.h` header file with the following function definition. Two `.cpp` files both `#include "helpers.h"`. The program compiles, but the linker reports a "multiple definition" error. What is the fix?**

```cpp
// helpers.h
int double_it(int n) {
    return n * 2;
}
```

The function `double_it` is defined (not just declared) in the header file.
If two `.cpp` files both `#include "helpers.h"`, the linker sees two definitions of `double_it` and reports a "multiple definition" error, violating the one-definition rule.

Fix it by adding the `inline` keyword:

```cpp
inline int double_it(int n) {
    return n * 2;
}
```

**12. What does the compiler do with the following code?**

```cpp
[[nodiscard]] int compute(int a, int b) {
    return a * b;
}

int main() {
    compute(6, 7);
    return 0;
}
```

The compiler produces a warning because `compute` is marked `[[nodiscard]]` and the return value of `compute(6, 7)` is discarded.
The program still compiles, but the warning tells you that ignoring the result is almost certainly a bug.

**13. Which lines compile? Determine which of the following lines compile and which do not. For each error, explain why.**

```cpp
int a = 5;
int &ref = a;            // (A)
int &ref2 = 10;          // (B)
const int &cref = 10;    // (C)
int &&rref = 10;         // (D)
int &&rref2 = a;         // (E)
int &&rref3 = a + 1;     // (F)
```

- **(A)** compiles: a plain lvalue reference binds to an lvalue.
- **(B)** does not compile: a non-const lvalue reference cannot bind to an rvalue (the literal `10`).
- **(C)** compiles: a `const` reference can bind to both lvalues and rvalues.
- **(D)** compiles: an rvalue reference binds to an rvalue.
- **(E)** does not compile: an rvalue reference cannot bind to an lvalue (`a` has a name and a persistent address).
- **(F)** compiles: `a + 1` is a temporary (rvalue), and the rvalue reference binds to it.

**14. Think about it: Inside a function that takes `std::string &&s`, why do you need to write `std::move(s)` to pass `s` to another function that also takes `std::string &&`? Is `s` an lvalue or an rvalue inside the function body?**

Inside the function body, the parameter `s` is an **lvalue** --- it has a name and an address in memory.
Even though `s` was *bound* to an rvalue by the caller, once it has a name, the language treats it as an lvalue.
This is a safety feature: it prevents you from accidentally moving from a variable that might be used again later in the function.

If you want to pass `s` to another function as an rvalue (to move from it), you must explicitly write `std::move(s)` to cast it back to an rvalue reference.
Without `std::move(s)`, the other function would receive an lvalue reference and copy instead of move.

**15. Think about it / where is the bug? Two functions take the same `Album` struct, which has a `std::string title`, a `std::string artist`, and an `int year`. Both functions only need to *read* the album.**

```cpp
void print_album(Album a) {
    std::cout << a.title << " by " << a.artist << "\n";
}

void print_album_ref(const Album &a) {
    std::cout << a.title << " by " << a.artist << "\n";
}
```

**Both compile and produce the same output.**
**Why is the second version preferred for a struct like `Album`?**
**Would the same answer apply to a function that takes a single `int`?**
**Why or why not?**

Both versions compile and print the same thing, but `print_album_ref(const Album &a)` is preferred for a struct like `Album`.

The reason is *copying*.
`print_album(Album a)` makes a complete copy of the `Album` struct every time it is called: a copy of the `int year`, plus full copies of the two `std::string` members (which each allocate and copy their character data).
`print_album_ref(const Album &a)` does none of that --- it just makes the parameter a reference to the existing `Album`, with no copy at all.
The `const` is what makes it safe and self-documenting: the function promises not to modify the caller's `Album`, and the compiler enforces that promise.

For a function that takes a single `int` the answer is the *opposite*: just pass it by value.
An `int` is the size of a CPU register; copying it is essentially free, and using a reference (`const int &`) actually adds a level of indirection that the function then has to follow.
The rule of thumb is "pass cheap-to-copy types by value, pass everything else by `const &`."
That cutoff varies by platform, but for this book the practical guidance is: built-in scalar types (`int`, `double`, `bool`, `char`, pointers) by value, and `std::string`, `std::vector`, structs, and other "owns memory" types by `const &`.

**16. What does this print?**

```cpp
int base = 10;
auto boost = [base](int v) {
    return base + v;
};
base = 100;
std::cout << boost(1) << "\n";
```

```
11
```

The capture `[base]` copies `base` at the moment the lambda is *created*, when `base` is `10`.
The later assignment `base = 100` changes the original variable, not the lambda's private copy.
So `boost(1)` returns `10 + 1`.
To print `101` instead, capture by reference with `[&base]`.

# Chapter 7: Numbers

**1. Convert the decimal number `200` to binary, hexadecimal, and octal by hand. Verify your answers by writing a C++ program that prints `200` in each base using `std::println`.**

- Binary: 200 = 128 + 64 + 8 = 2^7^ + 2^6^ + 2^3^ = `11001000`
- Hex: 200 = 12 * 16 + 8 = `C8`
- Octal: 200 = 3 * 64 + 1 * 8 + 0 = `310`

```cpp
#include <print>

int main() {
    int n = 200;
    std::println("Binary: {:b}", n);   // 11001000
    std::println("Hex:    {:x}", n);   // c8
    std::println("Octal:  {:o}", n);   // 310
}
```

**2. What does this print?**

```cpp
int x = 0b1100;
int y = 052;
std::println("{}", x + y);
```

`x` is binary `1100` = 12, and `y` is octal `52` = 5*8 + 2 = 42.
The program prints `54`.

**3. Think about it: In an 8-bit two's complement system, the most negative value is `-128` but the most positive value is only `127`. Why isn't the range symmetric?**

With 8 bits there are 2^8^ = 256 distinct bit patterns to share between positive and negative values.
Zero takes one of those slots and counts as a non-negative value, leaving 127 patterns for the strictly positive numbers (1 to 127) and 128 patterns for the negative numbers (-128 to -1).
The asymmetry is the price you pay for having exactly one representation of zero.

**4. Where is the bug? This loop is supposed to count down from 10 to 0, but it never terminates. Why?**

```cpp
unsigned int count = 10;
while (count >= 0) {
    std::println("{}", count);
    --count;
}
```

`count` is unsigned, so it can never be negative.
When `count` reaches `0` and you decrement, it underflows and wraps around to `UINT_MAX` (about 4.3 billion), which is still `>= 0`, so the loop continues forever.
For an unsigned variable, the condition `count >= 0` is always true.
Fix it by using a signed type (`int`).
(Beware quick hacks like `while (count-- > 0)`: that changes the output --- it prints 9 down to 0, dropping the 10.)

**5. Using two's complement with 8 bits, compute `100 - 75` by hand. Show the binary representation of `100`, the two's complement of `75`, and the binary addition.**

```
 100 = 0110 0100
  75 = 0100 1011

Two's complement of 75:
       0100 1011
       1011 0100   (flip bits)
     + 0000 0001   (add 1)
       ---------
 -75 = 1011 0101

Add 100 + (-75):
       0110 0100   (100)
     + 1011 0101   (-75)
     -----------
     1 0001 1001
     ^
     overflow bit (discarded in 8 bits)
```

The result is `0001 1001` = 25, which is the correct answer for 100 - 75.

**6. What values do `a`, `b`, and `c` hold after these statements execute?**

```cpp
int a = 1 << 10;
int b = 100 >> 3;
int c = (1 << 4) - 1;
```

- `a` = `1 << 10` = 2^10^ = `1024`
- `b` = `100 >> 3` = 100 / 8 = `12` (integer division discards the remainder)
- `c` = `(1 << 4) - 1` = 16 - 1 = `15` (a common idiom for "n low bits all set")

**7. Where is the bug? A programmer wrote this code and expected it to print `700`. What value does it actually print, and why?**

```cpp
int permissions = 0700;
std::println("Permissions: {}", permissions);
```

The leading `0` makes `0700` an **octal** literal, not decimal.
`0700` in octal equals 7 * 64 + 0 * 8 + 0 = `448` in decimal, so the program prints `Permissions: 448`.
To get decimal 700, drop the leading zero: `int permissions = 700;`.

**8. What does this print? What is wrong with this code?**

```cpp
int big = 2'000'000'000;
int doubled = big * 2;
std::println("{} * 2 = {}", big, doubled);
```

`big` fits in `int` (max is about 2.1 billion), but `big * 2` is 4 billion, which does **not** fit.
This is **signed integer overflow** --- undefined behavior.
In practice many compilers will wrap to a negative value (you might see something like `-294967296`), but the standard does not require any particular result, and the compiler is free to do something else entirely.
Use `long long` (or `int64_t`) for values that might exceed `int` range.

**9. Write a program that reads a hexadecimal color code (like `"FF8000"`) from the user, converts it to its red, green, and blue components (each 0--255), and prints each component in decimal and binary. Use `std::stoi` with the base parameter and `substr` to extract each pair of hex digits.**

```cpp
#include <iostream>
#include <print>
#include <string>

int main() {
    std::print("Enter a hex color (e.g., FF8000): ");
    std::string color;
    std::cin >> color;

    int r = std::stoi(color.substr(0, 2), nullptr, 16);
    int g = std::stoi(color.substr(2, 2), nullptr, 16);
    int b = std::stoi(color.substr(4, 2), nullptr, 16);

    std::println("Red:   {:>3} ({:08b})", r, r);
    std::println("Green: {:>3} ({:08b})", g, g);
    std::println("Blue:  {:>3} ({:08b})", b, b);
}
```

**10. What does this print?**

```cpp
uint8_t a = 250;
uint8_t b = 20;
uint8_t sum = a + b;
std::println("{} + {} = {}", a, b, sum);
```

It prints `250 + 20 = 14`.

Numerically, `a + b` is 270, but `sum` is `uint8_t` (8 bits, max 255), so the result wraps: 270 - 256 = `14`.

`std::format` (and therefore `std::println`) treats `unsigned char` and `signed char` with the default `{}` specifier as integers, just like the wider integer types.
It is the older *stream* interface that treats them as characters: `std::cout << sum` prints the byte with code 14, which usually shows up as garbage in a terminal.
When printing a `uint8_t` through a stream, cast to `int` to force numeric output:

```cpp
std::cout << static_cast<int>(sum) << "\n";   // prints 14, not a control byte
```

**11. Write a program to implement a function `bool is_set(int num, int bit)` that returns true if bit number `bit` of `num` is set. For example, `is_set(13, 1)` is `false` but `is_set(13, 2)` is `true`.**

Bit numbering follows the convention in the question: bit `0` is the least-significant bit, bit `1` is the next, and so on.
To test bit `bit` of `num`, build a mask with that bit set (`1 << bit`) and AND it with `num`.
If the result is non-zero, the bit was set.

```cpp
#include <print>

bool is_set(int num, int bit) {
    return (num & (1 << bit)) != 0;
}

int main() {
    // 13 is 0b1101, so bits 0, 2, 3 are set; bit 1 is clear
    std::println("is_set(13, 0) = {}", is_set(13, 0));   // true
    std::println("is_set(13, 1) = {}", is_set(13, 1));   // false
    std::println("is_set(13, 2) = {}", is_set(13, 2));   // true
    std::println("is_set(13, 3) = {}", is_set(13, 3));   // true
}
```

The `!= 0` makes the conversion to `bool` explicit; without it the function would still work because non-zero `int` converts to `true`, but the comparison reads more clearly.

For values wider than `int`, widen the literal too: `1ULL << bit` if `num` is `unsigned long long`, otherwise the shift happens in `int` and overflows for `bit >= 32`.

**12. What does this print?**

```cpp
int a = 1'000'000;
int b = 0xFF'00'FF;
int c = 0b1111'0000'1111'0000;
std::println("{} {} {}", a, b, c);
```

**Are the digit separators part of the value?**
**What does the program output?**

It prints `1000000 16711935 61680`.

Digit separators (`'`) are *not* part of the stored value --- they exist purely to make literals easier to read in the source code.
The compiler ignores them entirely, so `1'000'000` is exactly the same value as `1000000`, `0xFF'00'FF` is exactly the same as `0xFF00FF`, and so on.
You can place them anywhere between digits and group however you like.

**13. What does this print?**

```cpp
std::string input = "42 100 255";
std::size_t pos = 0;

int a = std::stoi(input, &pos);
int b = std::stoi(input.substr(pos), &pos);
int c = std::stoi(input.substr(pos));

std::println("{} {} {}", a, b, c);
```

**Walk through each call and explain what `pos` ends up as after each one.**

It prints `42 100 0` --- not the `42 100 255` you might expect.

| Call                                           | Returns | `pos` after the call            |
|:-----------------------------------------------|:-------:|:--------------------------------|
| `std::stoi(input, &pos)` on `"42 100 255"`     | `42`    | `2` --- index of the space after `42` |
| `std::stoi(input.substr(pos), &pos)` on `" 100 255"` | `100`   | `4` --- 1 leading space + `100` is 4 chars |
| `std::stoi(input.substr(pos))` on `input.substr(4)` = `"00 255"` | `0`     | (not requested)                 |

The trap is that `pos` is always an index into the string you handed `std::stoi`, not into the original `input`.
After the second call, `pos == 4` is relative to `" 100 255"`, but the third call applies it to `input`, so it parses `input.substr(4)` = `"00 255"` and stops at the space: `0`.
To chain parses correctly you must accumulate the offsets yourself (e.g. take the third substring from the *previous* substring, or track a running start index).

**14. Calculation: Without running a program, compute each of these in 8-bit binary, then give the result in decimal:**

```cpp
0b1010'1100 & 0b1111'0000
0b1010'1100 | 0b0000'1111
0b1010'1100 ^ 0b1111'1111
```

**What does XORing with all-ones do?**

```
0b1010'1100 & 0b1111'0000 = 0b1010'0000 = 160
0b1010'1100 | 0b0000'1111 = 0b1010'1111 = 175
0b1010'1100 ^ 0b1111'1111 = 0b0101'0011 =  83
```

XOR with all-ones flips every bit --- it is the same as the bitwise complement (`~`) for that width.
The result is the *one's complement* of the original value.

**15. Calculation: On a typical 64-bit Linux system, what is the value of each of these?**

```cpp
sizeof(char)
sizeof(short)
sizeof(int)
sizeof(long)
sizeof(long long)
```

**For each type, what is the largest value an *unsigned* version of that type can hold?**
**(You may answer in terms of `2^N - 1` instead of writing the full decimal number.)**

| Type        | `sizeof` | Largest unsigned value |
|:------------|:--------:|:-----------------------|
| `char`      | 1        | 2^8 - 1 = 255          |
| `short`     | 2        | 2^16 - 1 = 65,535      |
| `int`       | 4        | 2^32 - 1 (~4.3 billion) |
| `long`      | 8        | 2^64 - 1 (~1.8 * 10^19) |
| `long long` | 8        | 2^64 - 1 (~1.8 * 10^19) |

Note that on Linux/macOS `long` is 8 bytes but on 64-bit Windows `long` is still 4 bytes.
This is exactly why `long` should be avoided when you need a specific width --- use a fixed-width type like `int64_t` from `<cstdint>` instead.

**16. Write a program that asks the user for an integer and prints it in decimal, hex, octal, binary, and again as a `std::string` produced by `std::to_string`. Use `std::println` (or `std::format`) for the formatted output.**

```cpp
#include <print>
#include <iostream>
#include <string>

int main() {
    std::print("Enter an integer: ");
    int n{};
    std::cin >> n;

    std::println("decimal: {}",   n);
    std::println("hex:     {:#x}", n);
    std::println("octal:   {:#o}", n);
    std::println("binary:  {:#b}", n);

    std::string s = std::to_string(n);
    std::println("string:  \"{}\" (length {})", s, s.size());

    return 0;
}
```

The `#` flag adds the `0x`, `0`, and `0b` prefixes so the bases are obvious.
`std::to_string` always produces the *decimal* string form of the number; if you want a hex string, use `std::format("{:x}", n)` instead.

**17. Where is the bug? The programmer wants the number of milliseconds in a (non-leap) year, but the value comes out wrong on most systems. What is the fix?**

```cpp
long long ms_per_year = 365 * 24 * 60 * 60 * 1000;
std::println("{}", ms_per_year);
```

Every literal on the right side is an `int`, so the entire multiplication is done in `int` arithmetic.
The true value (31,536,000,000) does not fit in 32 bits, so the multiplication overflows --- it produces `1,471,228,928` instead (g++ warns with `-Woverflow` here because the operands are all constants; with runtime values the overflow is silent).
Assigning the result to a `long long` afterwards cannot undo the overflow that has already happened.

The fix is to make at least the *first* operand wide enough to force the whole expression into `long long` arithmetic:

```cpp
long long ms_per_year = 365LL * 24 * 60 * 60 * 1000;
```

Once the leftmost operand is `long long`, the usual arithmetic conversions promote each subsequent `int` to `long long` before multiplying, and the answer fits.

**18. What is the type of each variable?**

```cpp
auto a = 1;
auto b = 1U;
auto c = 1L;
auto d = 1ULL;
auto e = 1.0;
auto f = 1.0f;
auto g = 1.0L;
```

```cpp
auto a = 1;       // int
auto b = 1U;      // unsigned int
auto c = 1L;      // long
auto d = 1ULL;    // unsigned long long
auto e = 1.0;     // double
auto f = 1.0f;    // float
auto g = 1.0L;    // long double
```

Without a suffix, integer literals are `int` and floating-point literals are `double`.
Each suffix selects a different type at compile time --- the value `1` is the same in every case, but the storage size and value range that the variable can later hold are different.

**19. Calculation: The 32-bit value `0x0A0B0C0D` is stored starting at address 200. Which byte sits at each of the addresses 200, 201, 202, and 203 on a big-endian machine? On a little-endian machine?**

Two hex digits make one byte, so the value splits into the bytes `0A`, `0B`, `0C`, and `0D`, with `0A` the most significant and `0D` the least significant.

| Address | Big endian | Little endian |
|:-------:|:----------:|:-------------:|
| 200     | `0A`       | `0D`          |
| 201     | `0B`       | `0C`          |
| 202     | `0C`       | `0B`          |
| 203     | `0D`       | `0A`          |

Big endian puts the big end (`0A`) at the lowest address, so the bytes appear in the order you write them.
Little endian puts the little end (`0D`) at the lowest address, so they appear reversed.

**20. What does this print?**

```cpp
std::uint16_t port = 0x1F90;
std::println("{:#x}", port >> 8);
std::println("{:#x}", std::byteswap(port));
```

**Does the output depend on whether the machine is big endian or little endian?**

```
0x1f
0x901f
```

`port >> 8` shifts the low byte (`90`) off the little end and leaves the high byte, `0x1f`.
`std::byteswap(port)` exchanges the two bytes of the 16-bit value, turning `0x1F90` into `0x901F`.

The output is the same on every machine.
Shifts and `std::byteswap` work on the *value* of `port`, not on the way its bytes are laid out in memory, so byte order never enters into it.

**21. Where is the bug? A music file stores the length of a track in seconds as a 4-byte big-endian number, so a 258-second track should be written as the bytes `00 00 01 02`. On a typical laptop this code prints `02 01 00 00` instead. Why, and how would you fix it?**

```cpp
std::uint32_t length = 258;
unsigned char *bytes =
    reinterpret_cast<unsigned char *>(&length);
std::println("{:02x} {:02x} {:02x} {:02x}",
             bytes[0], bytes[1], bytes[2], bytes[3]);
```

The pointer cast shows the bytes of `length` in *memory* order, without asking what order the file format wants.
The value 258 is `0x00000102`, and a typical laptop is little endian, so it stores the little end (`02`) at the lowest address and the bytes come out as `02 01 00 00`.
On a big-endian machine the same code would happen to print the right answer, which is exactly what makes this kind of bug hard to spot.

The most portable fix is to pick the bytes out by value with shifts and masks, which start at the big end on every machine:

```cpp
std::uint32_t length = 258;
std::println("{:02x} {:02x} {:02x} {:02x}",
             (length >> 24) & 0xFF, (length >> 16) & 0xFF,
             (length >> 8) & 0xFF, length & 0xFF);
```

Another fix is to keep the pointer cast and swap the bytes first, but only when the machine's byte order differs from the file's:

```cpp
std::uint32_t length = 258;
if (std::endian::native == std::endian::little) {
    length = std::byteswap(length);
}
unsigned char *bytes =
    reinterpret_cast<unsigned char *>(&length);
std::println("{:02x} {:02x} {:02x} {:02x}",
             bytes[0], bytes[1], bytes[2], bytes[3]);
```

**22. Think about it: A text file can be copied from a big-endian machine to a little-endian machine and read back with no conversion, but a file holding the raw bytes of `int` values cannot. Why does text get a free pass?**

Byte order is a disagreement about how to arrange the bytes of a value that needs *more than one* byte.
The characters in a string like `"258"` are each one byte, and the file stores them in the order they appear in the string, so there is nothing to arrange differently --- every machine reads `'2'`, then `'5'`, then `'8'`.
The program then turns those characters into a number with something like `std::stoi`, which works on values and gives 258 everywhere.

An `int` is four bytes that only mean something *together*, and the two kinds of machine disagree about which of those bytes is the big end.
Copy the raw bytes across and the receiving machine assembles them in the opposite order.
That is why so many file formats and protocols are plain text: it costs more space and more parsing, but it reads the same everywhere.

**23. Write a program that stores the value `1` in a `std::uint32_t`, uses a pointer cast to look at its first byte in memory, and uses that byte to report whether your machine is big endian or little endian. Check your answer against `std::endian::native`.**

```cpp
#include <bit>
#include <cstdint>
#include <print>

int main() {
    std::uint32_t one = 1;   // 0x00000001

    unsigned char *bytes = reinterpret_cast<unsigned char *>(&one);

    // the little end is 01; the other three bytes are 00
    bool little = (bytes[0] == 1);
    if (little) {
        std::println("little endian: the little end came first");
    } else {
        std::println("big endian: the big end came first");
    }

    bool expected = (std::endian::native == std::endian::little);
    std::println("std::endian agrees: {}", little == expected);
}
```

The value `1` is `0x00000001`, so its least significant byte is `01` and its other three bytes are `00`.
If the first byte in memory is `01`, the little end is stored first and the machine is little endian; if it is `00`, the big end is stored first and the machine is big endian.
On a typical laptop this prints `little endian: the little end came first` followed by `std::endian agrees: true`.

**24. Calculation: What decimal number is the binary number `110.011`? Then go the other way: write the decimal number 9.25 in binary, and again in the form `1.xxx * 2^e`. If 9.25 is stored in a `float`, what are the sign bit, the eight bits of the exponent field, and the first five bits of the mantissa field?**

The places to the left of the point are worth 4, 2, and 1, and the places to the right are worth a half, a quarter, and an eighth:

```
110.011  =  4 + 2 + 0 + 0 + 0.25 + 0.125  =  6.375
```

Going the other way, 9 is `1001` and 0.25 is one quarter, the second place after the point:

```
9.25  =  1001.01  =  1.00101 * 2^3
```

The point moved three places to the left, so the exponent is 3.

- The sign bit is `0`, because 9.25 is positive.
- The exponent field holds 3 + 127 = 130, which is `10000010`.
- The mantissa field starts with `00101`, the bits after the point, and the other 18 bits are zeros.
  The leading `1` is not stored.

**25. Calculation: Use the perfect multiple of SiN rule to decide which of these numbers a `double` can store exactly. Give X, N, and 5^N^ for each one. Three of them are straight out of the 90s: a quarter (`0.25` dollars) for the arcade, Windows `3.1`, and a `28.8` modem.**

```
0.25   3.1   28.8   0.625   0.35   0.025   12.50   19.95
```

| Number | X | N | 5^N^ | Is X a multiple of 5^N^? | Stored exactly? |
|:---|:---:|:---:|:---:|:---|:---:|
| `0.25` | 25 | 2 | 25 | yes, 1 * 25 | yes |
| `3.1` | 1 | 1 | 5 | no | no |
| `28.8` | 8 | 1 | 5 | no | no |
| `0.625` | 625 | 3 | 125 | yes, 5 * 125 | yes |
| `0.35` | 35 | 2 | 25 | no | no |
| `0.025` | 25 | 3 | 125 | no | no |
| `12.50` | 5 | 1 | 5 | yes, 1 * 5 | yes |
| `19.95` | 95 | 2 | 25 | no | no |

Only `0.25`, `0.625`, and `12.50` can be stored exactly.
For `3.1` and `28.8`, X is a single digit that is not a multiple of 5, so they fail right away.
The other three failures all end in 5, so you have to check them against 5^N^ to rule them out.
Watch the zeros: the trailing zero in `12.50` is dropped, so N is 1, but the zero at the front of `0.025` counts, so N is 3 and 25 is not a multiple of 125.

**26. What does this print?**

```cpp
double a = 0.5 + 0.25;
double b = 0.1 + 0.2;
double z = 0.0 * -1;
std::println("{}", a == 0.75);
std::println("{}", b == 0.3);
std::println("{} {}", z, z == 0.0);
```

```
true
false
-0 true
```

A half, a quarter, and three quarters can all be stored exactly, so `0.5 + 0.25` is exactly `0.75`.
None of 0.1, 0.2, and 0.3 can be stored exactly, and the sum of the two stored values is slightly larger than the stored 0.3, so the second comparison is `false`.
Zero times a negative number is negative zero, which prints as `-0` but still compares equal to `0.0`.

**27. Where is the bug? This loop is supposed to fade a song out by lowering the volume from 1.0 to 0.1 in ten steps, but it never stops. Why? Rewrite it so that it runs exactly ten times.**

```cpp
for (double volume = 1.0; volume != 0.0; volume -= 0.1) {
    std::println("volume: {}", volume);
}
```

The number 0.1 cannot be stored exactly, so each `-=` takes away a slightly wrong amount and the errors pile up.
After ten subtractions `volume` is not 0.0 but a tiny leftover, about 0.00000000000000014, so `volume != 0.0` is still true.
The loop steps right over zero and keeps going into negative numbers forever.

Count the steps with an integer, and calculate the volume from the counter:

```cpp
for (int step = 10; step > 0; --step) {
    double volume = step / 10.0;
    std::println("volume: {}", volume);
}
```

This runs exactly ten times and prints 1, 0.9, 0.8, and so on down to 0.1.

**28. Think about it: An `int` and a `float` are both 32 bits, yet the largest `int` is about 2.1 billion while the largest `float` is about `3.4e38`. Both have exactly the same number of bit patterns to work with, so what did `float` give up to reach that far? (Hint: can a `float` hold 16,777,217?)**

It gave up precision.
Thirty-two bits make 2^32^ different patterns no matter what they mean, so a `float` cannot name more values than an `int` can --- it can only spread them out differently.
An `int` spaces its values evenly, one apart, from about -2.1 billion to about 2.1 billion.
A `float` packs its values tightly near zero and spreads them farther and farther apart as the numbers get bigger.

With 24 bits of precision, a `float` can hold every whole number up to 2^24^, which is 16,777,216.
The next one, 16,777,217, needs 25 bits, so it is rounded to a neighbor.
Above that point the values a `float` can hold are 2 apart, then 4 apart, and the gaps keep doubling all the way up to `3.4e38`.
An `int` can hold 16,777,217 exactly, but it cannot hold 0.5 or anything past about 2.1 billion.

**29. Write a program that takes apart a `double` the way the Try It takes apart a `float`. Use `std::bit_cast<std::uint64_t>` to get the 64 bits, and work out the shifts and masks from the field sizes in the table: 1 sign bit, 11 exponent bits, and 52 mantissa bits. Print the three fields for `5.75`, `-5.75`, and `1.2`.**

```cpp
#include <bit>
#include <cstdint>
#include <print>

void take_apart(double value) {
    std::uint64_t bits = std::bit_cast<std::uint64_t>(value);

    std::uint64_t sign     = bits >> 63;
    std::uint64_t exponent = (bits >> 52) & 0x7FF;
    std::uint64_t mantissa = bits & 0xF'FFFF'FFFF'FFFF;

    std::println("{:>5}: {} {:011b} {:052b}",
                 value, sign, exponent, mantissa);
}

int main() {
    take_apart(5.75);
    take_apart(-5.75);
    take_apart(1.2);
}
```

```
 5.75: 0 10000000001 0111000000000000000000000000000000000000000000000000
-5.75: 1 10000000001 0111000000000000000000000000000000000000000000000000
  1.2: 0 01111111111 0011001100110011001100110011001100110011001100110011
```

The sign is the top bit of 64, so it takes a shift of 63.
The exponent sits above the 52 mantissa bits, so it takes a shift of 52, and the mask `0x7FF` is 11 one bits.
The mantissa mask is 52 one bits, which is 13 hex digits of `F`.

The number 5.75 is `1.0111 * 2^2`, and a `double` adds 1023 to the exponent, so the exponent field holds 1025, which is `10000000001`.
The mantissa bits are the same `0111` as in the `float`, with more zeros after them.
In 1.2 the pattern `0011` repeats thirteen times before the mantissa runs out of room.

# Chapter 8: Containers

**1. Think about it: Why does `std::array` require the size as part of its type (e.g., `std::array<int, 5>`) while `std::vector` does not? What trade-off does this create?**

`std::array` stores its elements directly inside the object (no separate heap allocation), so the compiler needs to know the size at compile time to allocate the right amount of space.
The size is part of the type, which means `std::array<int, 5>` and `std::array<int, 10>` are different types and cannot be assigned to each other.

`std::vector` stores its elements on the heap, and the size can change at runtime with `push_back` and `pop_back`.
It does not need the size in its type.

The trade-off is that `std::array` is faster (no heap allocation) and has zero overhead, but it is inflexible --- you must know the size at compile time.
`std::vector` is more flexible but has a small overhead from heap allocation and potential reallocations.

**2. What does this print?**

```cpp
std::vector<int> v = {10, 20, 30};
v.push_back(40);
v.pop_back();
v.pop_back();
std::cout << v.size() << " " << v.back() << "\n";
```

It prints:

```
2 20
```

Starting with `{10, 20, 30}`, `push_back(40)` makes it `{10, 20, 30, 40}`.
The first `pop_back()` removes 40: `{10, 20, 30}`.
The second `pop_back()` removes 30: `{10, 20}`.
The size is 2 and `back()` returns the last element, which is 20.

**3. Calculation: If a `std::vector<int>` has a capacity of 8 and a size of 5, how many more elements can you `push_back` before it needs to reallocate memory?**

3 more elements.
The vector has room for 8 elements (capacity) and currently holds 5 (size), so it can accept 8 - 5 = 3 more elements before it needs to grow.

**4. Where is the bug?**

```cpp
std::vector<int> scores;
scores.push_back(95);
scores.push_back(87);
scores.push_back(91);

for (int i = 0; i <= scores.size(); i++) {
    std::cout << scores[i] << "\n";
}
```

The loop condition uses `<=` instead of `<`.
`scores.size()` is 3, so valid indices are 0, 1, and 2.
When `i` is 3, `scores[3]` is an out-of-bounds access (undefined behavior).
The fix is to use `<`:

```cpp
for (std::size_t i = 0; i < scores.size(); i++) {
```

(Switching `i` to `std::size_t` also avoids the signed/unsigned comparison warning that `-Wall` gives for `int i < scores.size()`.)

**5. What does this print?**

```cpp
std::array<int, 4> a = {5, 10, 15, 20};
for (auto it = a.begin(); it != a.end(); ++it) {
    std::cout << *it << " ";
}
std::cout << "\n";
```

It prints:

```
5 10 15 20
```

The iterator loop visits each element from `begin()` to `end()`, printing each one.

**6. Think about it: The range-based for loop `for (auto x : vec)` (without `&`) works, but why is it generally a bad idea for vectors of strings? When would it be acceptable?**

Without `&`, each element is copied into `x` on every iteration.
For `std::string`, this means allocating memory and copying the string data for each element, which is wasteful and slow.

It would be acceptable for small, cheap-to-copy types like `int`, `char`, or `double`, where copying is trivially fast.
It could also be acceptable if you intentionally need a copy to modify independently of the original.

**7. Where is the bug?**

```cpp
std::vector<std::string> playlist = {"Wannabe",
                                     "A Little Respect"};
std::cout << playlist.at(2) << "\n";
```

The vector has 2 elements at indices 0 and 1.
`playlist.at(2)` is out of bounds and will throw a `std::out_of_range` exception, crashing the program.
The last valid index is 1.

**8. Calculation: A `std::vector<double>` contains 3 elements and has a capacity of 4. You call `push_back` 5 times. After all 5 calls, what is the size? Assuming the capacity doubles when exceeded, what is the capacity?**

After 5 `push_back` calls, the size is 3 + 5 = **8**.

For capacity, starting at 4:

- Push 1 (size 4, capacity 4): fits
- Push 2 (size 5, capacity 4): exceeds capacity, doubles to 8
- Push 3 (size 6, capacity 8): fits
- Push 4 (size 7, capacity 8): fits
- Push 5 (size 8, capacity 8): fits

The final capacity is **8**.

**9. What does this print?**

```cpp
std::vector<int> v = {1, 2, 3};
v.clear();
std::cout << v.size() << " " << v.empty() << "\n";
```

It prints:

```
0 1
```

`v.clear()` removes all elements, making the size 0.
`v.empty()` returns `true`, which prints as `1`.

**10. Write a program that asks the user to enter numbers one at a time (enter -1 to stop), stores them in a `std::vector<int>`, and then prints them in reverse order using iterators or indexing.**

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers;
    int n;

    std::cout << "Enter numbers (-1 to stop):" << std::endl;

    while (std::cin >> n && n != -1) {
        numbers.push_back(n);
    }

    std::cout << "In reverse:" << std::endl;
    for (int i = static_cast<int>(numbers.size()) - 1; i >= 0; i--) {
        std::cout << numbers[i] << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

**11. What does this print?**

```cpp
std::vector<int> v = {10, 20, 30, 40, 50};
v.insert(v.begin() + 2, 25);
v.erase(v.begin());
for (const auto& n : v) {
    std::cout << n << " ";
}
std::cout << "\n";
```

The vector starts as `{10, 20, 30, 40, 50}`.
After `insert(v.begin() + 2, 25)`, it becomes `{10, 20, 25, 30, 40, 50}`.
After `erase(v.begin())`, it becomes `{20, 25, 30, 40, 50}`.

It prints: `20 25 30 40 50`

**12. Calculation: What is the size and capacity after calling `reserve(100)` on an empty `std::vector<int>`, then calling `push_back` 3 times?**

The size is 3 (three elements were added).
The capacity is at least 100 (the `reserve` call preallocated room for 100 elements, and adding 3 elements does not exceed that, so no reallocation occurs).

**13. Where is the bug?**

```cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v = {1, 2, 3, 4, 5};
    for (auto it = v.begin(); it != v.end(); ++it) {
        if (*it == 3) {
            v.push_back(99);
        }
    }
    for (int n : v) std::cout << n << " ";
    std::cout << "\n";
    return 0;
}
```

**The program may crash, may print garbage, or may even appear to work depending on the compiler.**
**What is going on, and how would you fix it?**

The bug is **iterator invalidation**.
When `push_back` runs out of capacity, the vector reallocates its storage to a new (larger) buffer and copies the elements over.
After that happens, every iterator, pointer, and reference into the old storage --- including the loop variable `it` --- is dangling.
The next `++it` and `*it` then access freed memory, which is undefined behavior.

You may "get away with it" sometimes if the vector happens to have spare capacity at the moment you call `push_back`, but the moment it has to grow, the loop blows up.

Two safe ways to fix it:

```cpp
// 1. Collect the work first, then apply it after the loop ends.
std::vector<int> to_add;
for (int x : v) {
    if (x == 3) to_add.push_back(99);
}
for (int x : to_add) v.push_back(x);
```

```cpp
// 2. Use indices, and re-read v.size() each iteration. Indices are
//    not invalidated by reallocation the way iterators are.
for (std::size_t i = 0; i < v.size(); ++i) {
    if (v[i] == 3) v.push_back(99);
}
```

The general rule: do not modify a container's structure while iterating over it.
If you need to add or remove elements based on what you find, build a list of changes first and apply them afterward.

**14. Think about it: A function takes three coordinates as a `std::array<double, 3>`:**

```cpp
double length(const std::array<double, 3> &v);
```

**Why does the size `3` appear in the parameter type, and what would happen if a caller passed a `std::array<double, 4>` instead?**
**Compare this to a function that takes `const std::vector<double> &v` --- which one is more flexible, and which one gives stronger compile-time guarantees?**

The size `3` is part of the *type* of `std::array`.
A function that takes `const std::array<double, 3> &` will only accept a 3-element array; passing a `std::array<double, 4>` is a compile error, because `std::array<double, 3>` and `std::array<double, 4>` are completely different types.
That is exactly the point: the compiler statically guarantees that the function will receive 3 doubles, no more, no less.

`const std::vector<double> &` is more flexible --- it accepts any size --- but the cost is that the function has to check `v.size()` at run time and decide what to do if it is not 3.
There is no compile-time guarantee that the input is the right shape.

Use `std::array<T, N>` when the size is known and fixed at compile time and you want the compiler to enforce it.
Use `std::vector<T>` when the size is determined at run time or might change.

**15. Calculation: Start with an empty `std::vector<int>` and call `reserve(8)`. Then call `push_back` 12 times. What are `size()` and `capacity()` after each of those 12 calls? (Assume the implementation doubles the capacity when it has to grow.) On which `push_back` calls (if any) are existing iterators into the vector invalidated?**

After `reserve(8)`: `size() == 0`, `capacity() == 8`.

| `push_back` # | size | capacity | reallocated? |
|:-------------:|:----:|:--------:|:------------:|
| 1             | 1    | 8        | no           |
| 2             | 2    | 8        | no           |
| 3             | 3    | 8        | no           |
| 4             | 4    | 8        | no           |
| 5             | 5    | 8        | no           |
| 6             | 6    | 8        | no           |
| 7             | 7    | 8        | no           |
| 8             | 8    | 8        | no           |
| 9             | 9    | 16       | **yes**      |
| 10            | 10   | 16       | no           |
| 11            | 11   | 16       | no           |
| 12            | 12   | 16       | no           |

The 9th `push_back` is the only one that reallocates: capacity was full at 8, and the doubling rule grows it to 16.
That is also the only call where iterators, pointers, and references to *existing* elements are invalidated (every `push_back` invalidates the past-the-end iterator).
The 1st through 8th calls only write into already-reserved storage, and the 10th through 12th only fill in the freshly-allocated space, so iterators obtained *after* the reallocation are still valid.

**16. What does this print?**

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v = {5, 1, 4, 1, 5, 9, 2, 6};
    std::sort(v.begin(), v.end());
    auto fives = std::count(v.begin(), v.end(), 5);
    std::cout << v.front() << " " << v.back() << " "
              << fives << "\n";
    return 0;
}
```

It prints `1 9 2`.

After `std::sort`, `v` becomes `{1, 1, 2, 4, 5, 5, 6, 9}`.
`v.front()` is `1`, `v.back()` is `9`.
`std::count(v.begin(), v.end(), 5)` returns the number of elements equal to `5`, which is `2`.

**17. Where is the bug?**

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v = {1, 2, 3};
    auto it = std::find(v.begin(), v.end(), 99);
    std::cout << *it << "\n";
    return 0;
}
```

**Why is dereferencing `it` unsafe here, and what should the program check first?**

`std::find(v.begin(), v.end(), 99)` searches for `99`.
There is no `99` in `v`, so `find` returns `v.end()` --- the iterator one *past* the last element, which does not point to a valid element.
Dereferencing it with `*it` is undefined behavior.

The fix is to compare against `end()` first:

```cpp
auto it = std::find(v.begin(), v.end(), 99);
if (it != v.end()) {
    std::cout << *it << "\n";
} else {
    std::cout << "not found\n";
}
```

Every search algorithm in `<algorithm>` follows the same convention --- the "not found" result is the sentinel `end()` iterator.

**18. Write a program that reads numbers from `std::cin` until end-of-file, stores them in a `std::vector<int>`, and then prints the smallest, largest, and average using `std::min_element`, `std::max_element`, and `std::accumulate` (from `<numeric>`).**

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> nums;
    int x;
    while (std::cin >> x) {
        nums.push_back(x);
    }
    if (nums.empty()) {
        std::cout << "no input\n";
        return 0;
    }
    auto lo = *std::min_element(nums.begin(), nums.end());
    auto hi = *std::max_element(nums.begin(), nums.end());
    auto sum = std::accumulate(nums.begin(), nums.end(), 0);
    double avg = static_cast<double>(sum) / nums.size();
    std::cout << "min: " << lo << "\n";
    std::cout << "max: " << hi << "\n";
    std::cout << "avg: " << avg << "\n";
    return 0;
}
```

`std::accumulate` (from `<numeric>`) takes a starting value (`0` here) and folds `+` over the range.
The cast to `double` is what turns `sum / nums.size()` into a floating-point division instead of integer division.
`std::min_element` and `std::max_element` return *iterators*, so they need a `*` to extract the value.

# Chapter 9: I/O Streams

**1. What does the following program print?**

```cpp
#include <iostream>
#include <sstream>

int main() {
    std::ostringstream oss;
    oss << 10 << " + " << 20 << " = " << 10 + 20;
    std::cout << oss.str() << std::endl;
    return 0;
}
```

It prints:

```
10 + 20 = 30
```

The `ostringstream` builds the string piece by piece.
The expression `10 + 20` is evaluated to 30 before being streamed.

**2. What does this program print?**

```cpp
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::istringstream iss("100 hola 3.14");
    int n;
    std::string s;
    double d;

    iss >> n >> s >> d;
    std::cout << d << " " << n << " " << s << std::endl;
    return 0;
}
```

It prints:

```
3.14 100 hola
```

The `>>` operator extracts values in order from the string: `n` gets 100, `s` gets "hola", `d` gets 3.14.
The `cout` statement prints them in a different order: `d`, `n`, `s`.

**3. What is wrong with this code?**

```cpp
#include <fstream>
#include <iostream>
#include <string>

int main() {
    std::ifstream infile("data.txt");
    std::string line;

    while (std::getline(infile, line)) {
        std::cout << line << std::endl;
    }

    return 0;
}
```

The code does not check whether the file opened successfully before reading from it.
If `data.txt` does not exist, `infile` will be in a failed state, `std::getline` will immediately return false, and the program will silently produce no output with no error message.
The fix is to check the stream after opening:

```cpp
std::ifstream infile("data.txt");
if (!infile) {
    std::cerr << "Could not open data.txt" << std::endl;
    return 1;
}
```

**4. What is wrong with this file-writing code?**

```cpp
#include <fstream>

int main() {
    std::ofstream out;
    out << "Yo me la paso bien" << std::endl;
    out.close();
    return 0;
}
```

The `std::ofstream` is declared but never given a filename.
The stream is not connected to any file, so writing to it does nothing.
The fix is to pass a filename to the constructor:

```cpp
std::ofstream out("output.txt");
```

**5. Why is it useful that string streams, file streams, and `std::cout`/`std::cin` all share the same `<<` and `>>` interface?**

Because they share the same interface, code written to work with one type of stream can work with any type of stream.
For example, a function that writes data using `<<` on an `std::ostream&` reference can write to the screen (`std::cout`), to a file (`std::ofstream`), or to a string (`std::ostringstream`) without any changes.
This makes code more flexible and reusable.

**6. Write a program that reads three song names from the user using `std::getline`, builds a single string containing all three songs separated by ` / ` using an `std::ostringstream`, writes that string to a file called `favorites.txt`, then reads the file back and prints its contents.**

```cpp
#include <fstream>
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::ostringstream oss;

    for (int i = 0; i < 3; i++) {
        std::string song;
        std::cout << "Song name: ";
        std::getline(std::cin, song);
        if (i > 0) {
            oss << " / ";
        }
        oss << song;
    }

    std::ofstream outfile("favorites.txt");
    if (!outfile) {
        std::cerr << "Could not open favorites.txt" << std::endl;
        return 1;
    }
    outfile << oss.str() << std::endl;
    outfile.close();

    std::ifstream infile("favorites.txt");
    if (!infile) {
        std::cerr << "Could not read favorites.txt" << std::endl;
        return 1;
    }

    std::string line;
    while (std::getline(infile, line)) {
        std::cout << line << std::endl;
    }
    infile.close();

    return 0;
}
```

**7. What does this program print?**

```cpp
#include <iomanip>
#include <iostream>

int main() {
    std::cout << std::boolalpha << (5 > 3) << std::endl;
    std::cout << std::fixed << std::setprecision(1);
    std::cout << 3.14159 << std::endl;
    return 0;
}
```

It prints:

```
true
3.1
```

`std::boolalpha` makes the `bool` value `true` print as `true` instead of `1`.
`std::fixed` combined with `std::setprecision(1)` formats the `double` with exactly 1 digit after the decimal point.

**8. What happens if you open an `std::ofstream` with `std::ios::app` and write to it? How does this differ from the default behavior?**

With `std::ios::app`, new data is appended to the end of the file.
The existing content is preserved.

By default, `std::ofstream` opens with `std::ios::out | std::ios::trunc`, which truncates (erases) the file before writing.
Any existing content is lost.

**9. Given the input string `"Closing Time 1998 Smooth 1999"`, how many times will this loop iterate?**

```cpp
std::istringstream iss("Closing Time 1998 Smooth 1999");
std::string word;
int count = 0;
while (iss >> word) {
    count++;
}
```

**What is the final value of `count`?**

The loop iterates **5** times, and the final value of `count` is **5**.
`iss >> word` reads one whitespace-delimited token per iteration: "Closing", "Time", "1998", "Smooth", "1999".
The `>>` operator splits on whitespace, so each word and number is a separate token.

**10. What does this print?**

```cpp
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::stringstream ss;
    ss << "year " << 1999;
    std::string word;
    int year{};
    ss >> word >> year;
    std::cout << "[" << word << "] [" << year << "]\n";
    return 0;
}
```

**`std::stringstream` is bidirectional --- you can write into it with `<<` and then read out of it with `>>`.**
**Walk through what is in the stream after the `<<` line and what each `>>` extracts.**

It prints `[year] [1999]`.

After `ss << "year " << 1999;`, the stream contains the characters `year 1999` in its internal buffer.
The first `ss >> word` reads up to the next whitespace, so `word` becomes `"year"` and the stream's read position now sits on the space.
The second `ss >> year` skips the leading whitespace and parses `1999` into the `int year`.
A `std::stringstream` is just a `std::ios::in | std::ios::out` stream backed by a string, so the same object can both produce text (via `<<`) and consume text (via `>>`).

**11. Think about it: What does each of these `std::ios::openmode` combinations do when you open a file with it?**

```cpp
std::ios::out
std::ios::out | std::ios::app
std::ios::out | std::ios::trunc
std::ios::in  | std::ios::out | std::ios::binary
```

**Why do you OR the flags together with `|` instead of using `+` or `,`?**

Each flag is one bit in a `std::ios::openmode` bitmask, so combinations are made by OR'ing them together.
You use `|` because that is the bitwise OR operator (the same one introduced in Chapter 4) --- it sets all the bits that are on in either operand, which is exactly what "this mode AND that mode" means.
You cannot use `+` or `,` because those would either give the wrong numeric value or not produce a valid `openmode` at all.

| Expression                                            | What it asks for                                            |
|:------------------------------------------------------|:------------------------------------------------------------|
| `std::ios::out`                                       | open for writing (the default for `ofstream`)               |
| `std::ios::out \| std::ios::app`                      | open for writing in **append** mode (do not truncate)       |
| `std::ios::out \| std::ios::trunc`                    | open for writing and **truncate** the file to zero length   |
| `std::ios::in \| std::ios::out \| std::ios::binary`   | open for reading **and** writing in **binary** mode (no newline translation) |

**12. Write a program that opens a file called `oldies.txt`, reads each line into a `std::vector<std::string>`, and prints them. If the file cannot be opened, write a clear error message to `std::cerr` (not `std::cout`) and return a non-zero exit code. Why does sending the error to `std::cerr` matter even though both streams print to the same terminal by default?**

```cpp
#include <fstream>
#include <iostream>
#include <string>
#include <vector>

int main() {
    std::ifstream in("oldies.txt");
    if (!in) {
        std::cerr << "could not open oldies.txt for reading\n";
        return 1;
    }

    std::vector<std::string> lines;
    std::string line;
    while (std::getline(in, line)) {
        lines.push_back(line);
    }

    for (const std::string &l : lines) {
        std::cout << l << "\n";
    }
    return 0;
}
```

`std::cerr` matters even though it goes to the same terminal by default for two reasons.
First, `std::cerr` is **flushed after every output**, so error messages reach the user immediately even if the program is about to crash.
Second, on the command line `std::cout` and `std::cerr` are independently redirectable: a user running `./program > out.txt` only sends standard output to the file, so error messages still appear on the screen.
If the program had written errors to `std::cout` instead, they would have ended up silently in `out.txt`.
Sending data to `std::cout` and errors to `std::cerr` is the convention every Unix tool follows for exactly this reason.

**13. What does this print?**

```cpp
std::istringstream in("3 2 one");
int n, total = 0;
while (in >> n) {
    total += n;
}
std::cout << total << " " << in.eof() << " " << in.fail() << "\n";
```

```
5 0 1
```

The loop reads `3` and `2` (so `total` is `5`), then fails trying to parse `"one"` as an `int`.
That failure sets the fail flag but not the eof flag --- the stream stopped on bad input, not because it ran out.
So `eof()` prints `0` and `fail()` prints `1`.
If the input had been `"3 2"` instead, the output would be `5 1 1`: the final read attempt fails because the input ran out, which sets *both* the eof flag and the fail flag.

**14. What does this print?**

```cpp
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::istringstream in("3 strikes");
    int n;
    std::string word;

    in >> n >> word;
    std::cout << in.good() << in.eof() << in.fail()
              << (in ? " yes" : " no") << "\n";

    in >> word;
    std::cout << in.good() << in.eof() << in.fail()
              << (in ? " yes" : " no") << "\n";
    return 0;
}
```

```
010 yes
011 no
```

The first statement reads `3` and then `strikes`.
`strikes` is the last thing in the input, so `>>` reaches the end of the input while reading it.
That sets `eofbit`, which makes `good()` false and `eof()` true.
The read succeeded, so `fail()` is false and the stream still converts to `true`.

The second read finds nothing left, so it fails.
Now `fail()` is true as well, and the stream converts to `false`.

**15. Where is the bug? This program is supposed to print `total: 60`, but it prints `total: 90`. Why? What would it do if the input were `"10 20 x\n"`?**

```cpp
#include <iostream>
#include <sstream>

int main() {
    std::istringstream in("10 20 30\n");
    int n = 0;
    int total = 0;

    while (!in.eof()) {
        in >> n;
        total += n;
    }

    std::cout << "total: " << total << "\n";
    return 0;
}
```

`eof()` reports what earlier reads found.
It does not say whether the next read will succeed.
After the read of `30` the newline is still waiting in the stream, so the stream has not reached the end yet and `eof()` is false.
The loop runs a fourth time.
That read finds nothing but the newline, fails, and leaves `n` holding `30`, which is added to the total a second time.

The fix is to loop on the read itself:

```cpp
while (in >> n) {
    total += n;
}
```

With `"10 20 x\n"` the original loop never ends.
The read of `x` fails without reaching the end of the input, and from then on every read does nothing, so `eof()` never becomes true.

**16. Calculation: How many of the four reads succeed, and what does this program print?**

```cpp
#include <iostream>
#include <sstream>

int main() {
    std::istringstream in("1 2 x 4");
    int a = -1;
    int b = -1;
    int c = -1;
    int d = -1;

    in >> a >> b >> c >> d;
    std::cout << a << " " << b << " " << c << " " << d << "\n";
    return 0;
}
```

Two reads succeed, and the program prints `1 2 0 -1`.

The reads into `a` and `b` succeed.
The read into `c` finds `x`, which is not an `int`.
A read that fails on bad data stores `0`, so `c` is `0`.
The stream has now failed, so the read into `d` does nothing and `d` keeps its starting value of `-1`.
The `4` is never read.

**17. Think about it: Reaching the end of the input and failing to read are recorded in two separate flags. Describe a situation where `eofbit` is set and `failbit` is not. What would a program get wrong if a stream had only one flag for both?**

Reading the last value in the input sets `eofbit` without `failbit` when nothing follows that value.
In `std::istringstream in("42"); in >> n;` the read has to look past the `2` to find out that the number is finished.
It finds the end of the input, so `eofbit` is set, but `n` is `42` and the read succeeded.

With one flag for both, the program could not tell "I read the last value" from "I did not read a value".
A loop such as `while (in >> n)` would have to choose between discarding a last value that was read correctly and using a value that was never read.
After the loop, the program also could not tell input that ended normally from input that had bad data in it, because both would leave the same flag set.

**18. Write a program that reads values separated by whitespace from `std::cin` until the input ends, adds up the ones that are integers, and skips the ones that are not. Print the total and the number of values skipped. For example, `echo 7 11 eleven 42 | ./tally` should print `total: 60` and `skipped: 1`. Your loop needs a different response for each of the three state flags.**

```cpp
#include <iostream>
#include <string>

int main() {
    int total = 0;
    int skipped = 0;
    int n;

    while (true) {
        if (std::cin >> n) {
            total += n;
        } else if (std::cin.bad()) {
            std::cerr << "unrecoverable input error\n";
            return 1;
        } else if (std::cin.eof()) {
            break;
        } else {
            std::cin.clear();
            std::string junk;
            std::cin >> junk;
            skipped++;
        }
    }

    std::cout << "total: " << total << "\n";
    std::cout << "skipped: " << skipped << "\n";
    return 0;
}
```

```
echo 7 11 eleven 42 | ./tally
total: 60
skipped: 1
```

When a read fails, the loop asks the stream why, and each answer gets its own response.
`bad()` means the stream has an unrecoverable error, so the program stops.
`eof()` means the input is finished, so the loop ends and the program prints its results.
Anything else is bad data, so the program calls `clear()`, reads the bad value into a `std::string` to get past it, and keeps going.

`bad()` is checked first because a stream with an unrecoverable error can have the other flags set as well.

# Chapter 10: std::format and std::print

**1. What does `std::format("{:>8.2f}", 3.1)` produce? How many characters wide is the result?**

It produces `"    3.10"`.
The format specifier `>8.2f` means: right-align in a field 8 characters wide, with 2 decimal places.
`3.1` formatted with 2 decimal places becomes `3.10`, which is 4 characters.
Right-aligned in 8 characters, it is padded with 4 spaces on the left.
The result is **8 characters wide**.

**2. Why might you prefer `std::format` over chaining `<<` operators with `std::cout`? Give at least two reasons.**

1. **Readability:** A format string like `std::format("{} scored {} points", name, score)` is much easier to read than `std::cout << name << " scored " << score << " points"`. The format string shows the complete output pattern in one place.

2. **Formatting control:** Width, alignment, and precision are specified concisely inside `{}` placeholders (e.g., `{:>10.2f}`), rather than using verbose manipulators like `std::setw`, `std::setprecision`, and `std::setfill`.

**3. What is the difference between `std::print` and `std::println`?**

`std::print` prints formatted output without a trailing newline.
`std::println` prints formatted output followed by a newline.
They both use the same format string syntax as `std::format`.

**4. What does `std::format("{:*^20}", "Hola")` produce?**

It produces `"********Hola********"`.
The format specifier `*^20` means: center-align in a field 20 characters wide, filling with `*` characters.
"Hola" is 4 characters, so it gets 8 `*` characters on each side.

**5. What is wrong with this code?**

```cpp
std::string result = std::format("{} scored {1} points",
    name, score);
```

You cannot mix implicit (`{}`) and indexed (`{1}`) argument references in the same format string.
The fix is to use either all implicit or all indexed:

```cpp
std::string result = std::format("{} scored {} points", name, score);
// or
std::string result = std::format("{0} scored {1} points", name, score);
```

**6. Write a program that asks the user for three song names and three scores (as doubles), writes them to a file called `rankings.txt` (one song and score per line), then reads the file back and prints a formatted table with columns for song name and score, right-aligning the scores to one decimal place.**

```cpp
#include <fstream>
#include <format>
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::ofstream outfile("rankings.txt");
    if (!outfile) {
        std::cerr << "Could not open rankings.txt for writing" << std::endl;
        return 1;
    }

    for (int i = 0; i < 3; i++) {
        std::string song;
        double score;

        std::cout << "Song name: ";
        std::getline(std::cin, song);
        std::cout << "Score: ";
        std::cin >> score;
        std::cin.ignore();

        outfile << song << "|" << score << std::endl;
    }
    outfile.close();

    std::ifstream infile("rankings.txt");
    if (!infile) {
        std::cerr << "Could not open rankings.txt for reading" << std::endl;
        return 1;
    }

    std::cout << std::format("{:<25} {:>6}", "Song", "Score") << std::endl;
    std::cout << std::string(32, '-') << std::endl;

    std::string line;
    while (std::getline(infile, line)) {
        std::size_t sep = line.find('|');
        std::string song = line.substr(0, sep);
        double score = std::stod(line.substr(sep + 1));
        std::cout << std::format("{:<25} {:>6.1f}", song, score) << std::endl;
    }

    infile.close();
    return 0;
}
```

**7. What does this print?**

```cpp
std::println("{1} - {0} ({2})",
    "Backstreet Boys", "I Want It That Way", 1999);
```

**Now change every `{0}`/`{1}`/`{2}` to plain `{}` and predict the output.**
**What is the rule about mixing indexed and implicit placeholders in the same format string?**

The first call prints:

```
I Want It That Way - Backstreet Boys (1999)
```

The placeholders `{1} - {0} ({2})` reorder the arguments at format time: `{0}` is the first argument (`"Backstreet Boys"`), `{1}` is the second (`"I Want It That Way"`), `{2}` is the third (`1999`).

Replacing every placeholder with `{}` and using the original argument order prints:

```
Backstreet Boys - I Want It That Way (1999)
```

The rule is: in any single format string, all placeholders must be either *all implicit* (`{}`, `{}`, `{}`) or *all indexed* (`{0}`, `{1}`, `{2}`).
You cannot mix the two styles.
A format string like `"{} - {1} - {2}"` is rejected at compile time --- pick one style and stick with it.

**8. Calculation: What does each of these `std::format` calls produce?**

```cpp
std::format("{:+d}", 42)
std::format("{:+d}", -42)
std::format("{: d}", 42)
std::format("{:05d}", 42)
std::format("{:+06d}", -42)
```

**For each one, write down the exact characters in the resulting string, including any spaces or zeros.**

| Expression                  | Result    | Notes                                                       |
|:----------------------------|:----------|:------------------------------------------------------------|
| `std::format("{:+d}", 42)`  | `"+42"`   | `+` flag forces a sign on positive numbers                  |
| `std::format("{:+d}", -42)` | `"-42"`   | negatives still get a `-`                                   |
| `std::format("{: d}", 42)`  | `" 42"`   | space flag puts a space where `+` would go on positives     |
| `std::format("{:05d}", 42)` | `"00042"` | width 5, zero-padded; `42` becomes `00042`                  |
| `std::format("{:+06d}", -42)` | `"-00042"` | width 6, zero-padded, signed; the `-` counts toward the width |

The width includes the sign character, so `"{:+06d}"` on `-42` is `-` followed by 3 zeros and then `42`, totaling 6 characters.

**9. What does this print?**

```cpp
int n = 255;
std::println("{:#x}", n);
std::println("{:#o}", n);
std::println("{:#b}", n);
std::println("{:08b}", n);
```

**What does the `#` flag do, and what does the `08` in the last line do?**

It prints:

```
0xff
0377
0b11111111
11111111
```

- `#` is the **alternate form** flag.
  For `x` it prepends `0x`, for `o` it prepends `0`, and for `b` it prepends `0b`.
  Without `#` you would just see `ff`, `377`, and `11111111`.
- `08b` means width 8, zero-padded, base 2.
  `255` already takes 8 bits to write in binary, so the result is `11111111` with no padding needed.
  If the value were `5`, the same spec would produce `00000101`.

**10. What does this print?**

```cpp
std::string title = "Smells Like Teen Spirit";
std::println("[{:.5}]", title);
std::println("[{:<10.5}]", title);
std::println("[{:>10.5}]", title);
```

**For string arguments, what does the precision (`.5`) mean?**
**How is that different from precision on a `double`?**

It prints:

```
[Smell]
[Smell     ]
[     Smell]
```

For a string argument, precision (`.5`) is the **maximum number of characters to use from the string** --- it truncates anything longer.
That is the opposite of how precision works for floating-point numbers, where `.5` means "show 5 digits after the decimal point" with the `f` type (5 significant digits without it) --- which can make the result *longer*, not shorter.

Combined with width and alignment:

- `{:.5}` is just "at most 5 characters", with no width.
- `{:<10.5}` is "at most 5 characters, left-aligned in a field of width 10", padded with spaces on the right.
- `{:>10.5}` is the same thing right-aligned.

So the string is first truncated to `"Smell"` and then placed in a 10-wide field.

**11. Write a program that takes three integers, formats them into a single `std::string` using `std::format`, and prints each integer in three different ways:**

- **decimal in a 6-character field, right-aligned**
- **hexadecimal with the `0x` prefix and zero-padded to 8 hex digits**
- **binary with the `0b` prefix, zero-padded to 16 bits**

**Use a single `std::format` call per row so you practice combining width, fill, and base specifiers in the same format string.**

```cpp
#include <print>
#include <format>
#include <string>

void show(int n) {
    std::string row = std::format(
        "{:>6d}  {:#010x}  {:#018b}",
        n, n, n);
    std::println("{}", row);
}

int main() {
    show(42);
    show(255);
    show(65'535);
    return 0;
}
```

The format specs do all the work:

- `{:>6d}` --- decimal, right-aligned in a 6-character field.
- `{:#010x}` --- hex with the `0x` prefix (`#`), zero-padded (`0`) to a total field width of 10.
  Eight of those characters are the hex digits, the other two are `0x`.
- `{:#018b}` --- binary with the `0b` prefix, zero-padded to a total field width of 18 (16 bits + the 2-character `0b`).

Output:

```
    42  0x0000002a  0b0000000000101010
   255  0x000000ff  0b0000000011111111
 65535  0x0000ffff  0b1111111111111111
```

Notice how a single `std::format` call combines width, alignment, fill, the alternate-form flag, zero padding, and the base specifier all in the same string.

# Chapter 11: Classes

**1. What is the difference between a `struct` and a `class` in C++? Why would you choose one over the other?**

The main technical difference is the default access level.
Members of a `struct` are `public` by default, while members of a `class` are `private` by default.

By convention, `struct` is used for simple data holders with public members (plain old data).
`class` is used when you want to encapsulate data with behavior --- bundling private data with public member functions that control access.

**2. What does the following program print?**

```cpp
#include <iostream>
#include <string>

class Band {
private:
    std::string name;
    int formed;

public:
    Band(const std::string &n, int y) : name(n), formed(y) {
        std::cout << name << " arrives" << std::endl;
    }

    ~Band() {
        std::cout << name << " exits" << std::endl;
    }
};

int main() {
    Band a("Metallica", 1981);
    Band b("Soundgarden", 1984);
    std::cout << "show time" << std::endl;
    return 0;
}
```

It prints:

```
Metallica arrives
Soundgarden arrives
show time
Soundgarden exits
Metallica exits
```

Objects are constructed in order of declaration.
Destructors are called in reverse order when the objects go out of scope at the end of `main()`.
So `b` (Soundgarden) is destroyed before `a` (Metallica).

**3. What is wrong with the following class?**

```cpp
class Counter {
private:
    int count;

public:
    Counter() : count(0) {}

    void increment() const {
        count++;
    }

    int get_count() const { return count; }
};
```

The `increment()` function is marked `const`, but it modifies the member variable `count`.
A `const` member function promises not to modify the object, so `count++` inside a `const` function is a compilation error.
The fix is to remove `const` from `increment()`:

```cpp
void increment() {
    count++;
}
```

**4. Why should you prefer member initializer lists over assignment in the constructor body? Give an example of a situation where the initializer list is required.**

Member initializer lists initialize members directly, while assignment in the constructor body first default-constructs the members and then assigns new values.
For complex types like `std::string`, the initializer list avoids the wasted work of constructing a default value that is immediately overwritten.

An initializer list is *required* for `const` members and reference members because they cannot be assigned to after construction:

```cpp
class Example {
    const int id;
    int &ref;
public:
    // Must use initializer list --- cannot assign to const or ref in body
    Example(int i, int &r) : id(i), ref(r) {}
};
```

**5. If a class has three `int` members and a `std::string` member, how many bytes *minimum* does an object of that class occupy on a system where `int` is 32 bits and `std::string` is 32 bytes? (Ignore padding for this question.)**

Three `int` members at 4 bytes each = 12 bytes.
One `std::string` at 32 bytes.
Total minimum: 12 + 32 = **44 bytes** (ignoring padding).

**6. What does the following code output?**

```cpp
#include <iostream>
#include <string>

class Song {
private:
    std::string title;
public:
    Song(const std::string &t) : title(t) {}

    bool operator==(const Song &other) const {
        return title == other.title;
    }
};

int main() {
    Song a("All Star");
    Song b("All Star");
    Song c("Enter Sandman");

    std::cout << (a == b) << std::endl;
    std::cout << (a == c) << std::endl;
    return 0;
}
```

It prints:

```
1
0
```

`a == b` compares titles: `"All Star" == "All Star"` is true, which prints as 1.
`a == c` compares titles: `"All Star" == "Enter Sandman"` is false, which prints as 0.

**7. What is the bug in this code?**

```cpp
class Player {
private:
    std::string name;
    int score;

public:
    Player(const std::string &name, int score) {
        name = name;
        score = score;
    }
};
```

The constructor parameters have the same names as the member variables, so the parameters shadow the members.
The line `name = name` will not compile because the parameter `name` is `const std::string &` --- you cannot assign to a const reference.
Even if both parameters were non-const, the assignments would just assign each parameter to itself without ever setting the members.

The fix is to use `this->` or, better yet, a member initializer list:

```cpp
Player(const std::string &name, int score) : name(name), score(score) {}
```

**8. What does the following program print?**

```cpp
#include <iostream>
#include <string>

class Radio {
public:
    void play(const std::string &song) {
        std::cout << "Playing: " << song << std::endl;
    }

    void play(const std::string &song, int volume) {
        std::cout << "Playing: " << song
                  << " at volume " << volume << std::endl;
    }

    void play(int station) {
        std::cout << "Tuned to station " << station << std::endl;
    }
};

int main() {
    Radio r;
    r.play("Torn");
    r.play(98);
    r.play("Basket Case", 11);
    return 0;
}
```

It prints:

```
Playing: Torn
Tuned to station 98
Playing: Basket Case at volume 11
```

The compiler matches each call to the overload whose parameters match the arguments.
`r.play("Torn")` matches the `string` overload, `r.play(98)` matches the `int` overload, and `r.play("Basket Case", 11)` matches the `string, int` overload.

**9. What is wrong with the following code?**

```cpp
class Speaker {
public:
    void set_volume(int v) {
        volume = v;
    }

    void set_volume(int v, int max = 100) {
        volume = (v > max) ? max : v;
    }

private:
    int volume;
};
```

The call `set_volume(50)` is ambiguous.
It could match either `set_volume(int)` or `set_volume(int, int)` (using the default value of 100 for `max`).
The class definition itself compiles cleanly --- the error only appears when someone makes a one-argument call, which the compiler rejects as ambiguous.
The fix is to remove one of the overloads or change the default parameter design so the signatures do not overlap.

**10. Why must default parameters appear at the end of the parameter list? What happens if you try to put a default parameter before a non-default one?**

Default parameters must appear at the end because the compiler fills in defaults from right to left.
If a non-default parameter came after a default one, there would be no way to skip the default and supply the later argument.

A call like `f(5)` would be ambiguous --- is 5 the value for `a` or `b`?
The compiler does not even wait for a call: it rejects the declaration `void f(int a = 10, int b)` itself with "default argument missing for parameter 2".

**11. What is wrong with this code?**

```cpp
#include <iostream>

class TrackNumber {
public:
    int number;
    TrackNumber(int n) : number(n) {}
};

void play(TrackNumber t) {
    std::cout << "Track " << t.number << std::endl;
}

int main() {
    play(7);
    return 0;
}
```

The `TrackNumber` constructor takes a single `int` and is not marked `explicit`.
This means the compiler silently converts `7` to `TrackNumber(7)` when calling `play(7)`.
The code compiles and runs, but the implicit conversion is surprising --- the caller probably meant to pass an integer, not construct a `TrackNumber`.

Fix it by adding `explicit`:

```cpp
explicit TrackNumber(int n) : number(n) {}
```

Now `play(7)` will not compile, and the caller must write `play(TrackNumber(7))`.

**12. What does `explicit operator bool()` allow that a non-explicit `operator bool()` also allows? What does it prevent?**

Both versions allow the object to be used in boolean contexts like `if (obj)`, `while (obj)`, and `!obj`.
These are called "contextual conversions to `bool`" and work even with `explicit`.

The `explicit` version prevents the object from being used in arithmetic, comparisons with integers, or other contexts that would silently convert it to `bool` (and then to `int`).
For example, without `explicit`, `obj + 5` would compile --- `obj` converts to `bool` (`true` = `1`), and then `1 + 5` gives `6`.
With `explicit`, that expression is a compile error.

**13. Write a class called `Counter` with a private `int count` that starts at 0. Give it an `increment()` method, a `reset()` method, and a `const` method `value()` that returns the current count. Overload `operator==` to compare two counters by their count. Test it in `main()` by incrementing, printing, resetting, and comparing two counters.**

```cpp
#include <iostream>

class Counter {
private:
    int count;

public:
    Counter() : count(0) {}

    void increment() { count++; }
    void reset() { count = 0; }
    int value() const { return count; }

    bool operator==(const Counter &other) const {
        return count == other.count;
    }
};

int main() {
    Counter a, b;
    a.increment();
    a.increment();
    a.increment();
    std::cout << "a: " << a.value() << std::endl;  // 3

    b.increment();
    b.increment();
    b.increment();
    std::cout << "a == b: " << (a == b) << std::endl;  // 1 (true)

    a.reset();
    std::cout << "a after reset: " << a.value() << std::endl;  // 0
    std::cout << "a == b: " << (a == b) << std::endl;          // 0 (false)

    return 0;
}
```

**14. Where is the bug?**

```cpp
#include <iostream>
#include <string>
#include <vector>

class Playlist {
    std::vector<std::string> tracks;
public:
    int size() const { return tracks.size(); }
};

int main() {
    Playlist p;
    p.tracks.push_back("Wonderwall");
    std::cout << p.size() << "\n";
    return 0;
}
```

**What does the compiler say, and which design rule does it enforce?**
**What is the smallest change you can make to `Playlist` so the program compiles, and what is the *better* change?**

The compiler rejects the program with something like:

```
error: 'std::vector<...> Playlist::tracks' is private within this context
```

`tracks` is in the `private:` section of `Playlist` (the default for `class`), so code outside of `Playlist` cannot touch it.
This is exactly the design rule access specifiers exist to enforce: the only way to interact with a class's data is through its `public` members.

The smallest change that compiles is to make `tracks` public:

```cpp
class Playlist {
public:
    std::vector<std::string> tracks;
    int size() const { return tracks.size(); }
};
```

That works but throws away encapsulation --- `Playlist` no longer controls how its tracks are added or removed.
The *better* fix is to keep `tracks` private and add a real public method that mediates access:

```cpp
class Playlist {
    std::vector<std::string> tracks;
public:
    void add(const std::string &track) { tracks.push_back(track); }
    int  size() const { return tracks.size(); }
};
```

Now `Playlist` keeps full control over its internal vector and can later add validation, logging, or change the underlying storage without breaking any caller.

**15. Write a program that defines a class `Builder` whose `add(int)` method returns `*this` by reference so calls can be chained:**

```cpp
Builder b;
b.add(1).add(2).add(3).add(4);
```

**The class should keep a `std::vector<int>` internally and have a `print()` method that prints all of the values added so far.**
**Why does `add` return `*this` and not just a fresh `Builder`?**

```cpp
#include <iostream>
#include <vector>

class Builder {
    std::vector<int> values;
public:
    Builder &add(int v) {
        values.push_back(v);
        return *this;
    }

    void print() const {
        for (int v : values) {
            std::cout << v << " ";
        }
        std::cout << "\n";
    }
};

int main() {
    Builder b;
    b.add(1).add(2).add(3).add(4);
    b.print();   // 1 2 3 4
    return 0;
}
```

`add` returns `*this` **by reference** so each call hands the *same* `Builder` back to the next call in the chain.
If `add` returned `*this` by value, each call would build a fresh copy and the chain would be acting on temporary objects --- the original `b` would never get any of the values added past the first one.
Returning a reference is what makes the fluent interface actually fluent.

**16. Where is the bug?**

```cpp
class Album {
    std::string artist;
    int year;
public:
    Album(const std::string &a, int y) : artist(a), year(y) {}
    Album() : artist("Unknown"), Album("Unknown", 0) {}
};
```

**Why does the second constructor not compile, and how do you fix it?**

The default constructor `Album()` tries to mix a member initializer (`artist("Unknown")`) with a delegating call to another constructor (`Album("Unknown", 0)`).
That is not allowed: when one constructor delegates to another, the delegated-to call must be the *only* entry in the initializer list.
The other constructor handles all member initialization.

The fix is to keep just the delegation:

```cpp
class Album {
    std::string artist;
    int year;
public:
    Album(const std::string &a, int y) : artist(a), year(y) {}
    Album() : Album("Unknown", 0) {}     // only the delegation
};
```

The parameterized constructor runs first --- initializing both members --- and only then does the default constructor's body run (it is empty here).

**17. Think about it: A class has this conversion operator:**

```cpp
class Volume {
    int level;
public:
    explicit Volume(int v) : level(v) {}
    explicit operator bool() const { return level > 0; }
};
```

**Why is `operator bool` marked `explicit`?**
**Which of the following calls compile, and which do not?**

```cpp
Volume v(3);
if (v) { /* ... */ }                       // (a)
bool b = v;                                // (b)
bool b2 = static_cast<bool>(v);            // (c)
int  n  = v;                               // (d)
```

`operator bool` is marked `explicit` so the conversion only happens in places where the compiler is *expecting* a bool, not anywhere a `Volume` happens to be used in arithmetic or assignment.
That avoids the classic "safe bool" footgun where a bool conversion accidentally enables nonsensical comparisons like `volume + 1` or `volume == otherVolume`.

| Call                                          | Compiles? | Why                                                                             |
|:----------------------------------------------|:---------:|:--------------------------------------------------------------------------------|
| `(a) if (v) { ... }`                          | yes       | The condition of `if` is a "contextual" bool conversion, which `explicit` allows. |
| `(b) bool b = v;`                             | **no**    | Implicit copy-initialization to `bool` is not contextual, so `explicit` blocks it. |
| `(c) bool b2 = static_cast<bool>(v);`         | yes       | An explicit cast asks for the conversion by name, which is exactly what `explicit` permits. |
| `(d) int n = v;`                              | **no**    | An `explicit` conversion operator is never a candidate for an implicit conversion, so the compiler cannot get from `Volume` to `int` at all here. |

So `explicit operator bool()` lets you write `if (v)`, `while (v)`, `!v`, and so on, while preventing the conversion from sneaking in where you didn't ask for it.

# Chapter 12: Exceptions

**1. What does the following program print?**

```cpp
#include <iostream>
#include <stdexcept>

void step3() { throw std::runtime_error("oops"); }
void step2() { step3(); }
void step1() { step2(); }

int main() {
    try {
        step1();
        std::cout << "A" << std::endl;
    } catch (const std::runtime_error &e) {
        std::cout << "B: " << e.what() << std::endl;
    }
    std::cout << "C" << std::endl;
    return 0;
}
```

It prints:

```
B: oops
C
```

`step1()` calls `step2()`, which calls `step3()`, which throws.
The exception propagates back through `step2` and `step1` to the `catch` block in `main`.
`"A"` is never printed because the rest of the `try` block is skipped.
After the `catch` block handles the exception, execution continues normally and `"C"` is printed.

**2. What is wrong with this code?**

```cpp
try {
    int n = std::stoi(input);
} catch (const std::out_of_range &e) {
    std::cout << "out of range" << std::endl;
} catch (const std::exception &e) {
    std::cout << "error" << std::endl;
} catch (const std::invalid_argument &e) {
    std::cout << "bad input" << std::endl;
}
```

The `catch (const std::invalid_argument &e)` block will never execute.
`std::invalid_argument` derives from `std::exception`, and `catch` blocks are tried in order.
The `catch (const std::exception &e)` block matches any `std::exception` (including `std::invalid_argument`), so it catches the exception before the more specific handler gets a chance.
The fix is to put more specific `catch` blocks before more general ones --- move `std::invalid_argument` above `std::exception`.

**3. Why should you always catch exceptions by `const` reference rather than by value?**

Catching by value makes a copy of the exception object, which can **slice** it.
If the thrown exception is a derived type (like `std::out_of_range`) and you catch by value as `std::exception`, the copy loses the derived class's data --- you get only the base class portion.
Catching by `const` reference avoids the copy and preserves the full object, including any derived-class behavior.
The `const` part signals that you do not intend to modify the exception.

**4. What does the following program print?**

```cpp
#include <iostream>
#include <stdexcept>
#include <string>

struct Amp {
    std::string name;
    Amp(const std::string &n) : name(n) {
        std::cout << name << " on" << std::endl;
    }
    ~Amp() {
        std::cout << name << " off" << std::endl;
    }
};

void soundcheck() {
    Amp a("Marshall");
    Amp b("Fender");
    throw std::runtime_error("feedback!");
}

int main() {
    try {
        soundcheck();
    } catch (...) {
        std::cout << "handled" << std::endl;
    }
    return 0;
}
```

It prints:

```
Marshall on
Fender on
Fender off
Marshall off
handled
```

The two `Amp` objects are constructed in order.
When the exception is thrown, the stack unwinds and destroys them in reverse order --- `Fender` first, then `Marshall`.
After stack unwinding, the `catch (...)` block runs.

**5. Will this code compile? If so, what happens when `play()` is called?**

```cpp
#include <stdexcept>
#include <string>

void load(const std::string &file) {
    throw std::runtime_error("file not found: " + file);
}

void play() noexcept {
    load("track01.wav");
}
```

Yes, it compiles.
The compiler does not check whether a `noexcept` function actually avoids throwing --- `noexcept` is a promise, not a compile-time guarantee.
When `play()` is called, `load()` throws `std::runtime_error`.
Because `play()` is marked `noexcept`, the exception cannot escape it, so the program calls `std::terminate()` and crashes immediately --- no chance to catch the exception.

**6. What is the output of this program?**

```cpp
#include <expected>
#include <iostream>
#include <string>

std::expected<int, std::string> divide(int a, int b) {
    if (b == 0) {
        return std::unexpected("division by zero");
    }
    return a / b;
}

int main() {
    auto r1 = divide(10, 3);
    auto r2 = divide(10, 0);

    if (r1) std::cout << *r1 << std::endl;
    if (!r2) std::cout << r2.error() << std::endl;

    return 0;
}
```

It prints:

```
3
division by zero
```

`divide(10, 3)` returns the expected value `3` (integer division truncates).
`divide(10, 0)` returns an unexpected error `"division by zero"`.
The boolean check `if (r1)` is true because `r1` holds a value; `if (!r2)` is true because `r2` holds an error.

**7. When would you use `std::expected` instead of throwing an exception? Give an example scenario for each.**

Use `std::expected` when failure is a *normal, expected outcome* that the caller will handle immediately.
For example, parsing user input: if you ask the user for a number and they type "abc", that is not exceptional --- it is a routine case.
Returning `std::expected<int, std::string>` lets the caller inspect the error and try again.

Use exceptions when failure is *rare and should propagate* up several layers.
For example, opening a configuration file that the program requires: if the file is missing, the error should propagate up to a high-level handler that can report the problem and shut down gracefully.
Threading error codes through every intermediate function would be tedious and error-prone.

**8. How many destructors run before the `catch` block executes?**

```cpp
#include <iostream>
#include <stdexcept>
#include <string>

struct Song {
    std::string title;
    Song(const std::string &t) : title(t) {}
    ~Song() { std::cout << "destroyed: " << title << std::endl; }
};

void inner() {
    Song a("Torn");
    Song b("Vogue");
    throw std::runtime_error("oops");
}

void outer() {
    Song c("Iris");
    inner();
}

int main() {
    try {
        outer();
    } catch (...) {
        std::cout << "caught" << std::endl;
    }
    return 0;
}
```

Three destructors run before the `catch` block.
When `inner()` throws, stack unwinding destroys `b` ("Vogue") and then `a` ("Torn") in reverse order of construction.
Then `outer()`'s frame unwinds, destroying `c` ("Iris").
Only after all three destructors complete does the `catch` block execute and print "caught".

**9. Write a function with the following signature:**

```cpp
std::expected<double, std::string> safe_sqrt(double x);
```

**If `x` is negative, return an error message.**
**Otherwise, return the square root.**
**Test it in `main()` with both a positive and a negative value.**

```cpp
#include <cmath>
#include <expected>
#include <iostream>
#include <string>

std::expected<double, std::string> safe_sqrt(double x) {
    if (x < 0) {
        return std::unexpected("cannot take square root of negative number");
    }
    return std::sqrt(x);
}

int main() {
    auto r1 = safe_sqrt(25.0);
    if (r1) {
        std::cout << "sqrt(25) = " << *r1 << std::endl;
    }

    auto r2 = safe_sqrt(-4.0);
    if (!r2) {
        std::cout << "Error: " << r2.error() << std::endl;
    }

    return 0;
}
```

Output:

```
sqrt(25) = 5
Error: cannot take square root of negative number
```

**10. Where is the bug?**

```cpp
#include <iostream>
#include <stdexcept>

int main() {
    try {
        throw std::out_of_range("nope");
    }
    catch (const std::exception &e) {
        std::cout << "exception: " << e.what() << "\n";
    }
    catch (const std::out_of_range &e) {
        std::cout << "out_of_range: " << e.what() << "\n";
    }
    return 0;
}
```

**Catch handlers are tried in source order, top to bottom.**
**Why is the second `catch` block effectively dead code?**
**How would you reorder the handlers so that `out_of_range` is caught specifically and `std::exception` only acts as a safety net?**

The program prints `exception: nope`, and the `out_of_range` handler is never reached.

`catch` clauses are matched **in source order**, top to bottom.
`std::out_of_range` derives from `std::exception`, so the first handler matches every `out_of_range` before the more specific handler gets a chance --- the second `catch` is dead code.
g++ even warns about it: `exception of type 'std::out_of_range' will be caught by earlier handler [-Wexceptions]`.

The fix is to put the most specific handlers first and the most general ones last as a safety net:

```cpp
try {
    throw std::out_of_range("nope");
}
catch (const std::out_of_range &e) {
    std::cout << "out_of_range: " << e.what() << "\n";
}
catch (const std::exception &e) {       // any other std exception
    std::cout << "std::exception: " << e.what() << "\n";
}
catch (...) {                            // truly unknown
    std::cout << "unknown exception\n";
}
```

This is the standard layering: type-specific, then `std::exception` for everything from the standard library, then `catch(...)` to make sure no exception escapes the function.
With this ordering, the program now prints `out_of_range: nope`.

**11. Write a program that defines a function**

```cpp
int parse_age(const std::string &s);
```

**that converts `s` to an integer using `std::stoi` and then returns it.**
**Throw `std::invalid_argument("not a number")` if `std::stoi` itself throws `std::invalid_argument`, and throw `std::out_of_range("age must be 0..150")` if the parsed number is outside the range `[0, 150]`.**
**In `main`, call `parse_age` on three inputs --- `"42"`, `"abc"`, and `"-1"` --- inside `try`/`catch` blocks that catch each of the two exception types separately and print a different message for each one.**

```cpp
#include <iostream>
#include <stdexcept>
#include <string>

int parse_age(const std::string &s) {
    int n = 0;
    try {
        n = std::stoi(s);
    }
    catch (const std::invalid_argument &) {
        throw std::invalid_argument("not a number");
    }
    catch (const std::out_of_range &) {
        throw std::out_of_range("age must be 0..150");
    }

    if (n < 0 || n > 150) {
        throw std::out_of_range("age must be 0..150");
    }
    return n;
}

int main() {
    for (const std::string s : {"42", "abc", "-1"}) {
        try {
            int age = parse_age(s);
            std::cout << s << " -> " << age << "\n";
        }
        catch (const std::invalid_argument &e) {
            std::cout << s << " -> invalid: " << e.what() << "\n";
        }
        catch (const std::out_of_range &e) {
            std::cout << s << " -> range: " << e.what() << "\n";
        }
    }
    return 0;
}
```

Output:

```
42 -> 42
abc -> invalid: not a number
-1 -> range: age must be 0..150
```

The `parse_age` function catches `std::stoi`'s exceptions and re-throws them with our own messages, then does the `[0, 150]` range check itself.
The caller in `main` distinguishes the two error categories with separate `catch` clauses, so different error types get different messages without using a single generic `catch(...)`.

**12. What does this print?**

```cpp
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::istringstream in("3 Ozzfest");
    in.exceptions(std::ios::failbit | std::ios::badbit);

    try {
        int count;
        std::string show;
        int price;
        in >> count;
        std::cout << "A" << std::endl;
        in >> show;
        std::cout << "B" << std::endl;
        in >> price;
        std::cout << "C" << std::endl;
    } catch (const std::ios_base::failure &) {
        std::cout << "D" << std::endl;
    }
    std::cout << "E" << std::endl;
    return 0;
}
```

```
A
B
D
E
```

The input holds a count and a show but no price.
The first two reads succeed, so `A` and `B` print.
The third read finds nothing left to read and fails, and because `std::ios::failbit` is selected, the stream throws a `std::ios_base::failure`.
The rest of the `try` block is skipped, so `C` never prints, and the `catch` block prints `D`.
Execution then continues after the `catch` block and prints `E`.

**13. Where is the bug? This program is supposed to print `total: 60`, but it crashes with an uncaught `std::ios_base::failure` instead. Why? Give two ways to fix it.**

```cpp
#include <iostream>
#include <sstream>

int main() {
    std::istringstream in("10 20 30");
    in.exceptions(std::ios::failbit | std::ios::badbit);

    int total = 0;
    int n;
    while (in >> n) {
        total += n;
    }
    std::cout << "total: " << total << std::endl;
    return 0;
}
```

The loop is meant to end when `in >> n` fails at the end of the input.
With `std::ios::failbit` selected, that failed read throws instead of making the loop condition false.
Nothing catches the exception, so the program is terminated before it prints the total.

One fix is to stop selecting `failbit`, so the loop ends the way it did in Chapter 9.
Selecting only `std::ios::badbit` still throws if the stream itself breaks:

```cpp
#include <iostream>
#include <sstream>

int main() {
    std::istringstream in("10 20 30");
    in.exceptions(std::ios::badbit);

    int total = 0;
    int n;
    while (in >> n) {
        total += n;
    }
    std::cout << "total: " << total << std::endl;
    return 0;
}
```

The other fix is to keep `failbit` and catch the exception.
The `catch` block has to check `eof()`, because the same exception is thrown for bad data in the middle of the input:

```cpp
#include <iostream>
#include <sstream>

int main() {
    std::istringstream in("10 20 30");
    in.exceptions(std::ios::failbit | std::ios::badbit);

    int total = 0;
    int n;
    try {
        while (in >> n) {
            total += n;
        }
    } catch (const std::ios_base::failure &) {
        if (!in.eof()) {
            std::cout << "bad data in the input" << std::endl;
            return 1;
        }
    }
    std::cout << "total: " << total << std::endl;
    return 0;
}
```

The first fix is simpler, and it is the better choice here because running out of numbers is the normal way for this loop to finish.

**14. Think about it: The version of `print_total` that checks after every read can say exactly which value was wrong, and the version that uses `exceptions()` cannot. Describe one program where you would keep the checks and one where the single `catch` block is the better choice.**

Keep the checks when a person is typing the input and can fix a mistake.
A program that asks for a count, a show, and a price one at a time should say which answer was wrong and ask for that one again, and it needs a check after each read to do that.

Use `exceptions()` when the data comes from a file that another program wrote and every value has to be there.
If any read fails, the file is damaged and the program cannot continue, so one `catch` block that reports the damaged file is all the error handling the program needs.
The reading code is also shorter and easier to follow, because it contains only the reads.

**15. Write a program that reads a jersey number, a last name, and a points total from `std::cin` --- for example `23 Jordan 38` --- and prints a line like `Jordan (#23) scored 38 points`. Use `std::cin.exceptions()` and a single `catch` block that prints one message if the input ended too soon and a different message if it had bad data in it. Test it with good input, with a word where a number should be, and with input that stops after the name. (Chapter 5 showed how to end the input from the keyboard.)**

```cpp
#include <iostream>
#include <string>

int main() {
    std::cin.exceptions(std::ios::failbit | std::ios::badbit);

    try {
        int number;
        std::string name;
        int points;
        std::cin >> number >> name >> points;

        std::cout << name << " (#" << number << ") scored "
                  << points << " points" << std::endl;
    } catch (const std::ios_base::failure &) {
        if (std::cin.eof()) {
            std::cout << "the input ended too soon" << std::endl;
        } else {
            std::cout << "the input has bad data in it" << std::endl;
        }
        return 1;
    }

    return 0;
}
```

With the input `23 Jordan 38` the program prints `Jordan (#23) scored 38 points`.
With `twenty-three Jordan 38` the first read fails on bad data and the program prints `the input has bad data in it`.
With `23 Jordan` followed by the end of the input, the third read finds nothing to read and the program prints `the input ended too soon`.

Both failures throw the same `std::ios_base::failure`, so the `catch` block asks the stream which one happened: `std::cin.eof()` is true only when the input ran out.

# Chapter 13: Memory Management

**1. What is the difference between stack and heap memory? Give one situation where you would need to use the heap.**

Stack memory is automatically managed --- variables are created when declared and destroyed when they go out of scope.
Stack allocation is fast but limited in size and lifetime.

Heap memory is manually managed (or managed through smart pointers).
It persists until explicitly freed and can be much larger than the stack.

You would need the heap when you need memory to outlive the current scope (e.g., creating an object inside a function and returning a pointer to it), or when the size of the data is not known at compile time (e.g., reading an unknown number of records from a file).

**2. What does the following program print?**

```cpp
#include <iostream>
#include <memory>

int main() {
    auto p = std::make_shared<int>(99);
    auto q = p;
    auto r = p;

    std::cout << p.use_count() << std::endl;

    q.reset();
    std::cout << p.use_count() << std::endl;

    r.reset();
    std::cout << p.use_count() << std::endl;

    return 0;
}
```

It prints:

```
3
2
1
```

After creating `p`, `q`, and `r` all pointing to the same object, the reference count is 3.
`q.reset()` releases q's ownership, dropping the count to 2.
`r.reset()` releases r's ownership, dropping the count to 1.
Only `p` still owns the object.

**3. What is the bug in the following code?**

```cpp
void play() {
    int *volumes = new int[3];
    volumes[0] = 7;
    volumes[1] = 9;
    volumes[2] = 11;
    delete volumes;
}
```

The array was allocated with `new int[3]` (array `new`), but freed with `delete` (non-array `delete`).
When you allocate with `new[]`, you must free with `delete[]`.
Using plain `delete` on an array is undefined behavior.
The fix:

```cpp
delete[] volumes;
```

**4. Why can you not copy a `std::unique_ptr`? What should you do instead if you want to transfer ownership?**

A `std::unique_ptr` represents sole ownership of a resource.
If you could copy it, two `unique_ptr`s would own the same memory, and both would try to delete it when destroyed, causing a double-free bug.

To transfer ownership, use `std::move`:

```cpp
std::unique_ptr<int> a = std::make_unique<int>(42);
std::unique_ptr<int> b = std::move(a);  // ownership transferred to b
// a is now nullptr
```

**5. After `std::move(a)` is called, is it safe to use `a`? What state is `a` in?**

After `std::move(a)`, `a` is in a valid but unspecified state.
It is safe to assign a new value to `a` or to destroy it, but you should not read its value or call methods that depend on its contents.
For `std::string`, the moved-from string is typically empty.
For `std::unique_ptr`, the moved-from pointer is `nullptr`.

**6. What is wrong with the following code?**

```cpp
#include <memory>
#include <iostream>

int main() {
    int *raw = new int(42);
    std::unique_ptr<int> a(raw);
    std::unique_ptr<int> b(raw);

    std::cout << *a << std::endl;
    std::cout << *b << std::endl;
    return 0;
}
```

Both `a` and `b` are constructed from the same raw pointer, so they both think they own the same memory.
When they go out of scope, both will try to `delete` the same pointer, resulting in a double-free bug (undefined behavior).
This is why you should use `std::make_unique` instead of constructing `unique_ptr` from raw pointers, and never give the same raw pointer to two smart pointers.

**7. If a `std::shared_ptr` is copied 4 times (so there are 5 `shared_ptr`s total pointing to the same object), what is the reference count? How many of those `shared_ptr`s need to be destroyed before the object is freed?**

The reference count is **5**.
All 5 `shared_ptr`s must be destroyed (or reset) before the object is freed.
The object is deleted when the last `shared_ptr` owning it is destroyed, which brings the reference count from 1 to 0.

**8. Write a program that creates a `std::unique_ptr<std::string>` holding your favorite 90s song title. Move it to a second `unique_ptr`, then print from the second and verify the first is empty (check with `if (!ptr)`).**

```cpp
#include <iostream>
#include <memory>
#include <string>

int main() {
    std::unique_ptr<std::string> first = std::make_unique<std::string>("Wannabe");
    std::cout << "first: " << *first << std::endl;

    std::unique_ptr<std::string> second = std::move(first);
    std::cout << "second: " << *second << std::endl;

    if (!first) {
        std::cout << "first is empty (nullptr)" << std::endl;
    }

    return 0;
}
```

Output:

```
first: Wannabe
second: Wannabe
first is empty (nullptr)
```

**9. What does the following code print?**

```cpp
int x = 10;
int *p = &x;
*p = 20;
std::cout << x << std::endl;
```

It prints `20`.
`p` points to `x`, so `*p = 20` modifies `x` through the pointer.

**10. Given a `struct Song { std::string title; int year; };` and a pointer `Song *ptr`, write two equivalent expressions to access `title` --- one using `*` and `.`, the other using `->`.**

```cpp
(*ptr).title   // dereference first, then access member
ptr->title     // arrow operator --- same thing, cleaner
```

Both expressions access the `title` member of the `Song` that `ptr` points to.
`ptr->title` is the preferred form.

**11. Where is the bug?**

```cpp
void play(Song *song) {
    std::cout << song->title << " (" << song->year << ")\n";
}

int main() {
    Song *s = nullptr;
    play(s);
    return 0;
}
```

**Why is this dangerous, and what is the smallest change to `play` that makes it safe?**

`play` dereferences `song` (`song->title`) without checking that the pointer is non-null first.
Calling it with `nullptr` reads from address 0, which is undefined behavior --- on most systems it will crash with a segmentation fault.

The smallest safe change is to check the pointer at the top of the function and either return early or throw, so the program never dereferences a null pointer:

```cpp
void play(Song *song) {
    if (song == nullptr) {
        std::cout << "(no song)\n";
        return;
    }
    std::cout << song->title << " (" << song->year << ")\n";
}
```

The deeper fix is to use a reference (`Song &`) instead of a pointer when the function never wants to handle "no song", since references cannot be null and the caller is forced to provide a real `Song`.

**12. Think about it: Explain RAII in your own words. Why is `std::unique_ptr` an RAII wrapper around `new`/`delete`? Name two other RAII types you have already seen earlier in this book.**

RAII --- *Resource Acquisition Is Initialization* --- is the C++ idiom that ties the lifetime of a resource to the lifetime of an object on the stack.
The constructor of the object **acquires** the resource (memory, a file handle, a lock, etc.), and the destructor **releases** it.
Because C++ guarantees that destructors run when an object goes out of scope --- whether that happens normally, via an early `return`, or because an exception was thrown --- you cannot accidentally forget to release the resource.

`std::unique_ptr<T>` is the RAII wrapper around `new T(...)` / `delete` for heap memory.
Its constructor takes ownership of a freshly `new`-allocated pointer, and its destructor calls `delete` for you.
You never write the matching `delete` yourself, and you cannot leak the memory by taking an early `return`.

Two other RAII types you have already seen:

- **`std::vector<T>`** --- the vector's destructor frees the heap buffer that holds its elements.
- **`std::ofstream` / `std::ifstream`** --- the destructor closes the underlying file handle, so you do not have to call `.close()` yourself in normal code paths.

Both follow the same pattern: a stack object that owns something on the heap or in the OS, and tears it down automatically when its scope ends.

**13. Where is the bug?**

```cpp
void make_playlist(const std::string &title) {
    std::string *fav = new std::string(title);
    if (fav->size() > 100) {
        return;
    }
    std::cout << *fav << "\n";
    delete fav;
}
```

**The function looks fine in the common case but leaks memory in one specific path.**
**Identify the leak and rewrite the function so it cannot leak no matter which return path is taken (without sprinkling extra `delete` calls everywhere).**

The early-return path leaks:

```cpp
if (fav->size() > 100) {
    return;            // <-- fav is never deleted
}
```

If the string is longer than 100 characters, the function returns *without* running `delete fav`, and the heap object lives forever (until the process exits).
Adding another `delete` before the `return` would fix this one path, but the next time someone adds a new return statement they would have to remember to do the same thing.

The correct fix is to stop using raw `new` for owning the heap object and let RAII do the cleanup:

```cpp
#include <memory>

void make_playlist(const std::string &title) {
    auto fav = std::make_unique<std::string>(title);
    if (fav->size() > 100) {
        return;        // unique_ptr's destructor frees the string here
    }
    std::cout << *fav << "\n";
    // and here, when fav goes out of scope normally
}
```

Now there is no `delete` to forget, and *every* exit path --- the early `return`, the normal end of the function, even an exception thrown by `std::cout` --- frees the string automatically.
That is the whole point of RAII.

**14. Write a program that uses `std::unique_ptr<int>` to wrap a heap integer and then passes the underlying raw pointer to a small C-style function**

```cpp
void c_api(int *p) {
    *p += 1;
}
```

**Use `.get()` to obtain the raw pointer, call `c_api`, and then print the value.**
**Why is it important that the `unique_ptr` *keeps* ownership across the call to `c_api` --- in particular, why must `c_api` not call `delete` on its parameter?**

```cpp
#include <iostream>
#include <memory>

void c_api(int *p) {
    *p += 1;
}

int main() {
    auto value = std::make_unique<int>(41);

    c_api(value.get());          // hand the raw pointer to the C function

    std::cout << *value << "\n"; // prints 42
    return 0;
}
```

`.get()` returns the raw pointer that the `unique_ptr` is managing without giving up ownership.
The `unique_ptr` still owns the heap integer; `c_api` only borrows it for the duration of the call.

It is critical that `c_api` does **not** call `delete` on its parameter.
If it did, the `unique_ptr` would later run its own destructor and call `delete` *again* on the same address --- a classic **double-free** bug, and undefined behavior.
The rule for raw pointers obtained via `.get()` is "look but do not delete": treat them as observers, never as owners.
If a function genuinely needs to take ownership instead, hand it the `unique_ptr` itself with `std::move`, which transfers the ownership cleanly.

**15. Think about it: When a `std::string` is moved, no heap memory is allocated or freed. Explain what happens on the stack and on the heap during the move. Why is a move constant-time while a copy is proportional to the string's length?**

A `std::string` typically stores three values on the stack: a pointer to a heap-allocated character buffer, the string's length, and its capacity.
When you move a string, the move constructor copies those three stack values (the pointer, length, and capacity) from the source to the destination.
It then resets the source to an empty string --- with libstdc++ the source's pointer is aimed back at its own small-string buffer and its length set to 0 (not `nullptr`; `.data()` must never return null).

No heap memory is allocated or freed.
The destination now points to the same heap buffer the source used to own, and the source owns nothing.
This is three pointer-sized assignments regardless of how long the string is --- constant time.

A copy, by contrast, must allocate a new heap buffer of the same size and then copy every character from the source buffer into the new buffer.
The time is proportional to the string's length.
For a short string that is negligible, but for a string with millions of characters the difference between a pointer swap and a full memory copy is enormous.

**16. What is wrong with this function?**

```cpp
std::vector<int> make_data() {
    std::vector<int> v = {1, 2, 3, 4, 5};
    return std::move(v);
}
```

**The function compiles and runs, but it is slower than it should be.**
**What optimization does the explicit `std::move` defeat, and what should the return statement look like instead?**

The function compiles and returns the correct result, but the explicit `std::move` defeats **copy elision** (also called return value optimization, or RVO).

When a function returns a local variable, the compiler is allowed to construct the object directly in the caller's memory, skipping both the copy and the move entirely --- zero overhead.
But `return std::move(v)` does not return a local variable; it returns the result of a `std::move` call, which the compiler cannot elide.
The result is a guaranteed move instead of a potential elision.

The fix is simply:

```cpp
std::vector<int> make_data() {
    std::vector<int> v = {1, 2, 3, 4, 5};
    return v;
}
```

**17. What does this print?**

```cpp
#include <iostream>
#include <memory>
#include <string>

int main() {
    auto a = std::make_shared<std::string>("Killing Me Softly");
    std::cout << a.use_count() << std::endl;

    auto b = a;
    std::cout << a.use_count() << std::endl;

    auto c = std::move(a);
    std::cout << (a == nullptr) << std::endl;
    std::cout << b.use_count() << std::endl;

    return 0;
}
```

It prints:

```
1
2
1
2
```

- After creating `a`, the reference count is 1.
- After copying `a` to `b`, the reference count is 2.
- After moving `a` to `c`, `a` is now `nullptr` (prints `1` for the comparison). The move transferred `a`'s ownership to `c` without changing the reference count, so `b.use_count()` is still 2 (shared between `b` and `c`).

**18. What does this print?**

```cpp
#include <iostream>
#include <memory>
#include <string>

int main() {
    auto song = std::make_shared<std::string>("Doll Parts");
    std::weak_ptr<std::string> watcher = song;

    std::cout << "before: count=" << song.use_count()
              << " expired=" << watcher.expired() << "\n";

    if (auto live = watcher.lock()) {
        std::cout << "alive: " << *live << "\n";
    }

    song.reset();

    std::cout << "after:  count=" << watcher.use_count()
              << " expired=" << watcher.expired() << "\n";
    if (auto live = watcher.lock()) {
        std::cout << "alive: " << *live << "\n";
    } else {
        std::cout << "expired\n";
    }
    return 0;
}
```

**Why does the second `lock()` produce an empty `shared_ptr`?**
**What would happen if the program tried `*watcher` directly instead of using `lock()`?**

It prints:

```
before: count=1 expired=0
alive: Doll Parts
after:  count=0 expired=1
expired
```

Initially `song` owns the string and `watcher` is a weak observer.
The reference count is `1`; `watcher.expired()` is `false` (printed as `0`).
The first `lock()` succeeds and gives us a temporary `shared_ptr` we can dereference.

After `song.reset()` releases the only `shared_ptr`, the count drops to `0` and the string is destroyed.
`watcher.expired()` is now `true`, and `lock()` returns an empty `shared_ptr` --- so the second `if` falls into the `else` branch.

Trying to dereference `watcher` directly is not even an option: `weak_ptr` does not have `operator*` or `operator->`.
The library forces you through `.lock()` so the check-then-use pattern is unavoidable.
If you somehow had a raw pointer to the destroyed object, dereferencing it would be undefined behavior --- which is exactly the bug `weak_ptr` exists to prevent.

# Chapter 14: Special Members and Friends

**1. Explain the difference between the Rule of Five and the Rule of Zero. Which one should you prefer and why?**

The **Rule of Five** says that if your class defines any one of the five special member functions (destructor, copy constructor, copy assignment, move constructor, move assignment), you should define all five.
This is necessary when your class manages a resource directly (like raw heap memory with `new`/`delete`).

The **Rule of Zero** says that you should design your classes so that they do not need to define any special member functions.
Instead, use standard library types (`std::string`, `std::vector`, `std::unique_ptr`) that manage their own resources.
The compiler-generated defaults will then do the right thing.

You should prefer the **Rule of Zero** because it results in less code, fewer bugs, and classes that are easier to maintain.
Only fall back to the Rule of Five when you have no choice but to manage a resource manually.

**2. A coworker writes a class with a move constructor but `std::vector` keeps copying objects instead of moving them during reallocation. What is wrong with the move constructor?**

```cpp
class Track {
private:
    std::string title;
    std::vector<int> samples;

public:
    Track(const std::string &t) : title(t) {}

    Track(const Track &) = default;
    Track &operator=(const Track &) = default;

    Track(Track &&other)
        : title(std::move(other.title)),
          samples(std::move(other.samples)) {}
};
```

The move constructor is missing `noexcept`.
For a copyable class like this one, `std::vector` will only move elements during reallocation if the move constructor promises not to throw.
Without `noexcept`, the vector falls back to copying because a failed move mid-reallocation would leave the vector in a broken state --- some elements moved, others lost.
(If the class were move-only --- no copy operations at all --- the vector would have no choice but to move even without `noexcept`.)
The fix:

```cpp
Track(Track &&other) noexcept
    : title(std::move(other.title)),
      samples(std::move(other.samples)) {}
```

**3. What does `= default` do when applied to a special member function? Why would you write `Song() = default;` instead of just omitting the default constructor?**

`= default` tells the compiler to generate the default version of that special member function.

You need `Song() = default;` when you have already defined another constructor (like a parameterized one).
Defining any constructor suppresses the compiler's automatic generation of the default constructor.
Writing `= default` brings it back without you having to write the body yourself.

**4. What does the following code do, and why is it useful?**

```cpp
class Connection {
public:
    Connection(int fd) : fd_(fd) {}
    Connection(const Connection &) = delete;
    Connection &operator=(const Connection &) = delete;
private:
    int fd_;
};
```

The `= delete` on the copy constructor and copy assignment operator prevents `Connection` objects from being copied.
Any attempt to copy a `Connection` will produce a compile-time error.

This is useful because copying a `Connection` would result in two objects managing the same file descriptor.
When both are destroyed, the file descriptor would be closed twice, which is a bug.
Deleting the copy operations forces the caller to use move semantics or pass by reference.

**5. Why does `operator<<` for output have to be a free function (or a friend) rather than a member function of your class?**

For `std::cout << myObject` to work, `operator<<` needs `std::ostream` as its left operand.
If `operator<<` were a member function of your class, the syntax would be `myObject << std::cout`, which is backwards.
The left operand of a binary operator determines which class's member function is called, and you cannot add member functions to `std::ostream` (you do not own it).
So `operator<<` must be a free function, and if it needs access to private members, it must be declared as a `friend`.

**6. What does the following program print?**

```cpp
#include <iostream>
#include <string>

class Vault {
private:
    std::string secret;

public:
    Vault(const std::string &s) : secret(s) {}

    friend void peek(const Vault &v);
};

void peek(const Vault &v) {
    std::cout << v.secret << std::endl;
}

int main() {
    Vault v("Vogue");
    peek(v);
    return 0;
}
```

It prints:

```
Vogue
```

The free function `peek` is declared as a `friend` of `Vault`, so it can access the private member `secret` directly.

**7. If class `A` declares class `B` as a friend, and class `B` declares class `C` as a friend, can `C` access `A`'s private members? Why or why not?**

No.
Friendship is not transitive.
`B` being a friend of `A` means `B` can access `A`'s privates.
`C` being a friend of `B` means `C` can access `B`'s privates.
But that does not give `C` any access to `A`.
For `C` to access `A`'s private members, `A` would need to declare `C` as a friend directly.

**8. A class has a `std::string name`, a `std::vector<int> scores` with 3 elements, and an `int id`. How many of the five special member functions do you need to write if all members are standard library types or built-in types?**

Zero.
All members (`std::string`, `std::vector<int>`, and `int`) are types that manage themselves.
The compiler-generated destructor, copy constructor, copy assignment, move constructor, and move assignment all do the right thing.
This is the Rule of Zero in action.

**9. Write a class called `Album` with private members for `title` (string), `artist` (string), and `track_count` (int). Give it a parameterized constructor, a `const` member function that prints the album info, an overloaded `==` operator that compares all three fields, and a friend `operator<<` for output. Test it in `main()` by creating two albums, printing them with `<<`, and comparing them.**

```cpp
#include <iostream>
#include <string>

class Album {
private:
    std::string title;
    std::string artist;
    int track_count;

public:
    Album(const std::string &t, const std::string &a, int tc)
        : title(t), artist(a), track_count(tc) {}

    void print() const {
        std::cout << title << " by " << artist
                  << " (" << track_count << " tracks)" << std::endl;
    }

    bool operator==(const Album &other) const {
        return title == other.title && artist == other.artist
            && track_count == other.track_count;
    }

    friend std::ostream &operator<<(std::ostream &os, const Album &a);
};

std::ostream &operator<<(std::ostream &os, const Album &a) {
    os << a.title << " by " << a.artist
       << " (" << a.track_count << " tracks)";
    return os;
}

int main() {
    Album a("Vogue", "Madonna", 13);
    Album b("Torn", "Natalie Imbruglia", 12);
    Album c("Vogue", "Madonna", 13);

    std::cout << a << std::endl;
    std::cout << b << std::endl;

    std::cout << (a == b) << std::endl;  // 0 (false)
    std::cout << (a == c) << std::endl;  // 1 (true)

    return 0;
}
```

**10. Write a program that defines a class `Buffer` that owns a heap-allocated `char *` and a `std::size_t` length. Implement all five special member functions explicitly:**

- destructor
- copy constructor
- copy assignment operator
- move constructor (mark `noexcept`)
- move assignment operator (mark `noexcept`)

**Add a small helper that prints which special member is running ("copy ctor", "move ctor", and so on) so you can watch them fire.**
**In `main`, create one `Buffer`, copy it into another, move-construct a third, and let all of them go out of scope.**
**Trace the output by hand before you run it and confirm it matches.**

```cpp
#include <cstring>
#include <iostream>
#include <utility>

class Buffer {
    char *data;
    std::size_t len;
public:
    explicit Buffer(std::size_t n)
        : data(new char[n]), len(n) {
        std::cout << "ctor (size " << len << ")\n";
    }

    ~Buffer() {
        std::cout << "dtor (size " << len << ")\n";
        delete[] data;
    }

    Buffer(const Buffer &other)
        : data(new char[other.len]), len(other.len) {
        std::memcpy(data, other.data, len);
        std::cout << "copy ctor\n";
    }

    Buffer &operator=(const Buffer &other) {
        std::cout << "copy assign\n";
        if (this != &other) {
            delete[] data;
            len = other.len;
            data = new char[len];
            std::memcpy(data, other.data, len);
        }
        return *this;
    }

    Buffer(Buffer &&other) noexcept
        : data(other.data), len(other.len) {
        other.data = nullptr;
        other.len  = 0;
        std::cout << "move ctor\n";
    }

    Buffer &operator=(Buffer &&other) noexcept {
        std::cout << "move assign\n";
        if (this != &other) {
            delete[] data;
            data = other.data;
            len  = other.len;
            other.data = nullptr;
            other.len  = 0;
        }
        return *this;
    }
};

int main() {
    Buffer a(8);                  // ctor
    Buffer b = a;                 // copy ctor
    Buffer c = std::move(a);      // move ctor
    return 0;                     // dtors for c, b, a (a now owns nothing)
}
```

Expected output:

```
ctor (size 8)
copy ctor
move ctor
dtor (size 8)
dtor (size 8)
dtor (size 0)
```

Notes:

- Local objects are destroyed in reverse declaration order, so `c` (size 8) goes first, then `b` (size 8), and the moved-from `a` (size 0) last.
- The destructor still runs on the moved-from `a`, but its `len` is now `0` and `data` is `nullptr`, so the `delete[]` is a harmless no-op (`delete[] nullptr` is well-defined).
- Both move operations are marked `noexcept`. That is required if we want `std::vector<Buffer>` to use them during reallocation (see exercise 12).
- Both assignment operators check `this != &other` to handle the self-assignment case (see exercise 11).

**11. Where is the bug?**

```cpp
class Buffer {
    char *data;
    std::size_t len;
public:
    Buffer(std::size_t n) : data(new char[n]), len(n) {}
    ~Buffer() { delete[] data; }

    Buffer &operator=(const Buffer &other) {
        delete[] data;
        len = other.len;
        data = new char[len];
        for (std::size_t i = 0; i < len; ++i) {
            data[i] = other.data[i];
        }
        return *this;
    }
};

int main() {
    Buffer b(100);
    b = b;            // assign to itself
    return 0;
}
```

**Walk through what happens inside `operator=` when the right-hand side *is* the left-hand side.**
**Why do the buffer's contents end up destroyed, and what is the standard fix?**

When the right-hand side and the left-hand side are the same object, this `operator=` first runs `delete[] data`, destroying the only copy of the contents.
It then allocates a fresh buffer and assigns it to `data` --- but `other` *is* `*this`, so `other.data` now points at that same fresh, uninitialized buffer.
The loop dutifully copies each uninitialized byte onto itself: no crash, but the buffer's contents are gone, silently replaced with garbage (and reading those indeterminate bytes is not even well-defined).

The standard fix is to detect self-assignment and bail out before doing any destructive work:

```cpp
Buffer &operator=(const Buffer &other) {
    if (this == &other) {
        return *this;
    }
    delete[] data;
    len  = other.len;
    data = new char[len];
    for (std::size_t i = 0; i < len; ++i) {
        data[i] = other.data[i];
    }
    return *this;
}
```

A more robust pattern is **copy-and-swap**, which gets self-assignment safety and exception safety in one step:

```cpp
Buffer &operator=(Buffer other) {     // by value: makes a copy first
    using std::swap;
    swap(data, other.data);
    swap(len,  other.len);
    return *this;
}                                      // other's destructor frees the old buffer
```

(Note that copy-and-swap relies on a correct *deep* copy constructor --- the exercise's class does not define one, so the implicitly generated shallow copy would lead to a double free.
Write the copy constructor first.)

Either form makes `b = b;` a safe no-op instead of silent data loss.

**12. Think about it: Why does `std::vector` insist that the move constructor be marked `noexcept` before it will use it during reallocation? What does the vector do *instead* if your move constructor is not `noexcept`, and what is the performance cost?**

When `std::vector` runs out of capacity and has to grow, it allocates a new (larger) buffer and has to relocate every existing element from the old buffer into the new one.
Vector wants this relocation to be **strongly exception safe**: if anything goes wrong partway through, the vector should be left exactly as it was before the `push_back` --- the old buffer still intact, no elements lost, no half-moved state.

If the element type's move constructor is `noexcept`, the vector can move each element into the new buffer with confidence that the move cannot throw.
If the move *might* throw, vector cannot recover --- once you have moved 5 of 10 elements and the 6th move throws, the first 5 elements have been clobbered and there is no way to roll back.
So the standard requires that vector only move elements during reallocation when their move is `noexcept`.
Otherwise it falls back to **copying** them instead, which is exception-safe (if a copy throws, the originals are still untouched), but loses the entire performance benefit of move semantics.

The cost is exactly the cost of copying instead of moving.
For a vector of 10,000 `std::string`s, that is 10,000 heap allocations and 10,000 character-array copies on every reallocation.
For a vector of `noexcept`-movable strings, it is 10,000 pointer swaps.
This is why mature classes that own resources almost always mark their move operations `noexcept`.

**13. What does this print? Trace through the output, paying attention to which special member function is called for each line.**

```cpp
#include <iostream>
#include <string>
#include <utility>

class Track {
    std::string title;
public:
    Track(const std::string &t) : title(t) {
        std::cout << "ctor: " << title << "\n";
    }
    Track(const Track &other) : title(other.title) {
        std::cout << "copy: " << title << "\n";
    }
    Track(Track &&other) noexcept
        : title(std::move(other.title)) {
        std::cout << "move: " << title << "\n";
    }
};

int main() {
    Track a("Only Happy When It Rains");
    Track b = a;
    Track c = std::move(a);
    Track d = Track("Standing Outside a Broken Phone Booth");
    return 0;
}
```

**(Note: since C++17 the last move is *guaranteed* to be elided --- `d` is constructed in place.**
**Explain what the output is, and what it would have been if the temporary were materialized and moved.)**

The output is:

```
ctor: Only Happy When It Rains
copy: Only Happy When It Rains
move: Only Happy When It Rains
ctor: Standing Outside a Broken Phone Booth
```

- `Track a("Only Happy When It Rains")` calls the regular constructor.
- `Track b = a` calls the copy constructor because `a` is an lvalue.
- `Track c = std::move(a)` calls the move constructor because `std::move(a)` casts `a` to an rvalue.
- `Track d = Track("Standing Outside a Broken Phone Booth")` constructs `d` directly in place: since C++17, copy elision here is *guaranteed*, so there is no temporary and no move.

If the temporary were materialized and moved (as could happen before C++17), the last line would instead produce two lines of output:

```
ctor: Standing Outside a Broken Phone Booth
move: Standing Outside a Broken Phone Booth
```

**14. Think about it: Consider a function that accepts a `std::unique_ptr<Widget>` by value. Why does this force the caller to use `std::move`? What happens to the caller's `unique_ptr` after the call? Why is this a useful pattern for expressing "this function takes ownership"?**

`std::unique_ptr` has a deleted copy constructor --- it cannot be copied.
The only way to initialize the function parameter is by *moving* from the caller's `unique_ptr`.
Since the caller's variable is an lvalue, you must write `std::move(ptr)` to cast it to an rvalue, enabling the move constructor.

After the call, the caller's `unique_ptr` is `nullptr` --- it no longer owns the resource.
The function now has sole ownership, and the resource will be destroyed when the function's parameter goes out of scope (or when the function explicitly moves it elsewhere).

This pattern is useful because it makes ownership transfer **explicit and visible at the call site**.
When you see `take_widget(std::move(widget))`, both the reader and the compiler know that `widget` is being given away.
The caller cannot accidentally use `widget` after the call expecting it to still hold something --- it is obviously empty.
This is much clearer than passing a raw pointer, where it is ambiguous whether the function takes ownership or just borrows the pointer.

**15. Calculation: On a typical 64-bit Linux system where `std::string` is 32 bytes and `std::size_t` is 8 bytes, what is `sizeof(Buffer)` for the class in exercise 11 (`char *data; std::size_t len;`)? What is `sizeof(Track)` for the class in exercise 13 (a single `std::string title;` member)? Account for any padding the compiler is likely to insert.**

`Buffer` has a `char *data` (8 bytes on a 64-bit system) and a `std::size_t len` (8 bytes).
Both members are 8-byte aligned and the pointer comes first, so the layout is `data` followed immediately by `len` with no padding.
`sizeof(Buffer)` is **16 bytes**.

`Track` has a single `std::string title` member.
The libstdc++ `std::string` is 32 bytes on this platform, so `sizeof(Track)` is **32 bytes** --- the same as the `std::string` it contains, with no extra padding because there are no other members.

These results are platform- and library-dependent: libc++ historically uses a 24-byte `std::string`, MSVC's STL uses 32 bytes, and a 32-bit system would shrink the pointer and `std::size_t` in `Buffer` to 4 bytes each.
Use `sizeof` itself when you need a guaranteed answer on a particular target.

# Chapter 15: Odds and Ends

**1. What does the following program print if the file `data.txt` does not exist?**

```cpp
#include <cstdlib>
#include <fstream>
#include <iostream>

void read_file() {
    std::ifstream f("data.txt");
    if (!f) {
        std::cout << "A" << std::endl;
        exit(EXIT_FAILURE);
    }
    std::cout << "B" << std::endl;
}

int main() {
    read_file();
    std::cout << "C" << std::endl;
    return EXIT_SUCCESS;
}
```

It prints:

```
A
```

The file does not exist, so `!f` is true.
`"A"` is printed, then `exit(EXIT_FAILURE)` terminates the program immediately.
Neither `"B"` nor `"C"` is ever printed.

**2. What is name mangling, and why does C++ do it but C does not?**

Name mangling is the process by which the C++ compiler encodes a function's name along with its parameter types into a unique symbol in the compiled output.
For example, `void play(int)` might become `_Z4playi`.

C++ does this because it supports function overloading --- multiple functions can have the same name but different parameter types.
The mangled names ensure each overload has a unique symbol so the linker can tell them apart.

C does not mangle names because C does not support function overloading.
Each function name is unique, so the compiler stores it as-is.

**3. A coworker writes the following C++ code to call a C library function but gets a linker error about an undefined symbol. What is the fix?**

```cpp
// my_program.cpp
#include <iostream>

void c_library_init();

int main() {
    c_library_init();
    std::cout << "Ready" << std::endl;
    return 0;
}
```

The C++ compiler mangles the name `c_library_init` when looking for it, but the C library stored it without mangling.
The fix is to declare the function with `extern "C"`:

```cpp
extern "C" void c_library_init();
```

This tells the C++ compiler to use C-style (unmangled) naming for this function.

**4. What is the value of `x` after this code runs?**

```cpp
uint8_t x = 250;
x = x + 10;
```

`x` is **4**.

`uint8_t` can hold values from 0 to 255.
250 + 10 is computed in `int` (integer promotion), giving 260 --- which does not fit in 8 bits.
Storing it back into the `uint8_t` wraps it around: 260 % 256 = 4.

**5. What does the following program print?**

```cpp
#include <iostream>

int main() {
    char c = 48;
    std::cout << c << std::endl;
    std::cout << static_cast<int>(c) << std::endl;
    return 0;
}
```

It prints:

```
0
48
```

48 is the ASCII value of the character `'0'`.
When printed as a `char`, it displays the character `0`.
When cast to `int` and printed, it displays the numeric value `48`.

**6. Explain why this C-style cast is dangerous and what C++ cast you should use instead:**

```cpp
void* ptr = get_some_pointer();
int* ip = (int*)ptr;
```

The C-style cast `(int*)ptr` silently converts a `void*` to an `int*` with no type checking.
If `ptr` actually points to a `double`, a `std::string`, or something else entirely, you will get undefined behavior when you dereference `ip`.
The C-style cast gives no indication of how dangerous this operation is.

You should use `static_cast` if you are confident about the actual type:

```cpp
int* ip = static_cast<int*>(ptr);
```

`static_cast` is more restrictive and makes the intent clear.
If you need to reinterpret the bits of one pointer type as another, use `reinterpret_cast`, which explicitly signals the danger.

**7. Both of the following try to convert a `double` value of `3.14` to an `int`:**

```cpp
static_cast<int>(3.14)
reinterpret_cast<int>(3.14)
```

**What does each one do?**
**Will the second one even compile?**

`static_cast<int>(3.14)` performs a meaningful conversion: it converts the `double` value 3.14 to the `int` value 3 by truncating the decimal part.

`reinterpret_cast<int>(3.14)` will **not compile**.
`reinterpret_cast` works on pointers, references, and pointer-integer conversions --- not on arbitrary values.
It reinterprets the bit pattern of one type as another, but you cannot `reinterpret_cast` a floating-point value directly to an integer value.

**8. What does the `#ifdef __cplusplus` guard accomplish in a C/C++ shared header? When would the code inside the `#ifdef` be skipped?**

The `#ifdef __cplusplus` guard wraps `extern "C" { ... }` around function declarations.
When the header is compiled by a C++ compiler, `__cplusplus` is defined, so the `extern "C"` block is included, preventing name mangling.
When the header is compiled by a C compiler, `__cplusplus` is not defined, so the `extern "C"` block is skipped entirely (since C does not understand `extern "C"` syntax).

This allows the same header to work correctly in both C and C++ code.

**9. Write a program that takes an `int` and prints it as a `char`, and takes a `char` and prints its integer value. Use `static_cast` for both conversions. Test it with the value `65` and the character `'Z'`.**

```cpp
#include <iostream>

int main() {
    int value = 65;
    char letter = 'Z';

    std::cout << "int " << value << " as char: "
              << static_cast<char>(value) << std::endl;
    std::cout << "char '" << letter << "' as int: "
              << static_cast<int>(letter) << std::endl;

    return 0;
}
```

Output:

```
int 65 as char: A
char 'Z' as int: 90
```

**10. What does the following program print?**

```cpp
#include <chrono>
#include <iostream>

int main() {
    auto d = std::chrono::seconds(5)
           + std::chrono::milliseconds(750);
    auto s = std::chrono::duration_cast<std::chrono::seconds>(d);
    std::cout << s.count() << std::endl;

    return 0;
}
```

It prints:

```
5
```

`std::chrono::seconds(5) + std::chrono::milliseconds(750)` produces a duration of 5750 milliseconds.
`duration_cast` to seconds truncates toward zero, giving 5 seconds (not 6).
The fractional 750 milliseconds is discarded.

**11. The `<chrono>` library offers two general-purpose clocks:**

- `std::chrono::steady_clock`
- `std::chrono::system_clock`

**Why should you use the first to measure how long a piece of code takes to run?**

`steady_clock` is guaranteed to never be adjusted --- it always moves forward at a constant rate.
`system_clock` represents the system's wall clock, which can jump forward or backward when the clock is adjusted (e.g., NTP synchronization or manual adjustments; it tracks UTC, so daylight saving time does not affect it).
If `system_clock` jumps during your measurement, you could get a negative elapsed time or an incorrectly large one.
`steady_clock` avoids this problem entirely.

**12. What is wrong with this code for generating a random number between 1 and 100?**

```cpp
#include <cstdlib>
#include <iostream>

int main() {
    int r = rand() % 100 + 1;
    std::cout << r << std::endl;

    return 0;
}
```

There are two problems:

1. `srand()` is never called, so `rand()` uses the same default seed every time the program runs, producing the same "random" number.
2. Even with `srand()`, `rand() % 100` introduces bias --- if the number of possible values (`RAND_MAX + 1`) is not evenly divisible by 100, some results are slightly more likely than others.

The proper C++ approach is to use `<random>` with `std::mt19937` and `std::uniform_int_distribution<int>(1, 100)`.

**13. Write a program that uses `<random>` to simulate rolling two six-sided dice 10 times and prints each roll.**

```cpp
#include <iostream>
#include <random>

int main() {
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_int_distribution<int> die(1, 6);

    for (int i = 0; i < 10; ++i) {
        int d1 = die(gen);
        int d2 = die(gen);
        std::cout << "Roll " << (i + 1) << ": " << d1 << " + " << d2
                  << " = " << (d1 + d2) << std::endl;
    }

    return 0;
}
```

Sample output:

```
Roll 1: 3 + 5 = 8
Roll 2: 1 + 6 = 7
Roll 3: 4 + 4 = 8
Roll 4: 2 + 1 = 3
Roll 5: 6 + 3 = 9
Roll 6: 5 + 2 = 7
Roll 7: 1 + 4 = 5
Roll 8: 3 + 6 = 9
Roll 9: 2 + 2 = 4
Roll 10: 4 + 5 = 9
```

**14. Write a program that uses `std::normal_distribution<double>` to generate 10 random values with a mean of 100 and a standard deviation of 15. Print each value. Are most values close to 100?**

```cpp
#include <iostream>
#include <random>

int main() {
    std::random_device rd;
    std::mt19937 gen(rd());
    std::normal_distribution<double> dist(100.0, 15.0);

    for (int i = 0; i < 10; ++i) {
        std::cout << dist(gen) << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

Most values will be close to 100.
About 68% of values should fall between 85 and 115 (within one standard deviation of the mean), and about 95% should fall between 70 and 130 (within two standard deviations).

**15. What does this print?**

```cpp
#include <iostream>

struct Track { virtual ~Track() = default; };
struct AudioTrack : Track {
    void play() { std::cout << "audio\n"; }
};
struct VideoTrack : Track {
    void play() { std::cout << "video\n"; }
};

void play(Track *t) {
    if (auto *a = dynamic_cast<AudioTrack *>(t)) {
        a->play();
    } else if (auto *v = dynamic_cast<VideoTrack *>(t)) {
        v->play();
    } else {
        std::cout << "unknown\n";
    }
}

int main() {
    AudioTrack a;
    VideoTrack v;
    Track      t;
    play(&a);
    play(&v);
    play(&t);
    return 0;
}
```

**Why does the base class need a `virtual` destructor for `dynamic_cast` to work here?**

It prints:

```
audio
video
unknown
```

`dynamic_cast<Derived *>(base_ptr)` tries to safely down-cast a base pointer to a derived pointer.
If the object actually *is* a `Derived` (or a more-derived type), the cast returns the new pointer; otherwise it returns `nullptr`.
That is exactly what each `if` branch in `play` is checking.
For `&a` the first `dynamic_cast` succeeds and `play` calls `AudioTrack::play()`.
For `&v` the first `dynamic_cast` returns `nullptr` and the second one succeeds, so `VideoTrack::play()` runs.
For the plain `Track t`, neither cast succeeds and the function falls through to `"unknown"`.

`dynamic_cast` only works when the base class has at least one `virtual` function, because it needs run-time type information stored in the object's vtable.
Adding `virtual ~Track() = default;` to the base class is the minimum that gives `Track` a vtable; without it, the program would not compile (`source type is not polymorphic`).
A virtual destructor is also exactly what you want anyway --- without it, deleting a derived object through a `Track *` would only run `Track`'s destructor.

**16. Where is the bug?**

```cpp
#include <cctype>
#include <iostream>
#include <string>

void uppercase_first(const std::string &s) {
    char &first = const_cast<char &>(s[0]);
    first = static_cast<char>(std::toupper(first));
}

int main() {
    const std::string title = "wonderwall";
    uppercase_first(title);
    std::cout << title << "\n";
    return 0;
}
```

**The function compiles, but it is undefined behavior at runtime.**
**Explain what `const_cast` is doing here and why this particular use of it is broken.**

`const_cast` strips the `const` from a reference or pointer, allowing you to modify what was originally declared as `const`.
The compiler will let you do this --- but the behavior is **only** defined if the underlying object is not actually `const`.

In this program, `title` is declared `const std::string title = "wonderwall";`, so the underlying string really is constant.
When `uppercase_first` casts away the `const` and then writes through the resulting `char &`, it modifies a truly-`const` object, which is **undefined behavior**.
On many compilers nothing visible happens; on others the program crashes; on still others the modification appears to "work" in debug builds but not in release builds.
The fact that it "seems to work" today does not make it legal.

The right fix is not a bigger cast --- it is to remove the `const` from the *original* object, or to make `uppercase_first` take its argument by non-`const` reference and let the caller pass a real mutable string:

```cpp
void uppercase_first(std::string &s) {
    if (!s.empty()) {
        s[0] = static_cast<char>(std::toupper(static_cast<unsigned char>(s[0])));
    }
}

int main() {
    std::string title = "wonderwall";   // not const
    uppercase_first(title);
    std::cout << title << "\n";         // Wonderwall
    return 0;
}
```

The general rule for `const_cast`: only use it to remove `const` from something that was *not* originally declared `const`, typically when interfacing with an old C API that forgot to mark a pointer parameter `const`.
Anywhere else, prefer to fix the types so the cast is unnecessary.

**17. Calculation: Given the fixed-width types from `<cstdint>`, how many bytes does each of the following take, and what is the largest value it can hold?**

```cpp
int8_t   a;
uint8_t  b;
int16_t  c;
uint32_t d;
int64_t  e;
```

**Why prefer `int32_t` over `int` when you need exactly 32 bits, and why prefer `int` over `int32_t` for ordinary counters?**

| Type       | Bytes | Largest value                              |
|:-----------|:-----:|:-------------------------------------------|
| `int8_t`   | 1     | 127 (signed)                               |
| `uint8_t`  | 1     | 255 (unsigned)                             |
| `int16_t`  | 2     | 32,767 (signed)                            |
| `uint32_t` | 4     | 4,294,967,295 (unsigned, ~4.3 billion)     |
| `int64_t`  | 8     | 9,223,372,036,854,775,807 (signed)         |

Use `int32_t` (or `uint32_t`, `int64_t`, etc.) when you need a *specific* width --- for example, when laying out a binary file format, talking to hardware or a network protocol, or doing portable bit manipulation.
The plain `int`, `long`, `long long` types are allowed to vary in size between platforms, so a struct field of type `long` is 8 bytes on Linux/macOS and 4 bytes on Windows; that variation breaks anything that depends on a specific layout.

For ordinary counters, indices, and arithmetic, prefer plain `int`.
The compiler picks whatever the platform's "natural" word size is, which is usually the fastest type and avoids the noisy `int32_t`/`int64_t` spelling on every loop variable.
The rule of thumb is: `int` for everyday code, `int32_t` / `int64_t` (and friends) when the width is part of the contract.

**18. Think about it: What is the difference between calling `std::exit(0)` and writing `return 0;` from `main`? Specifically, which destructors run in each case? Sketch a small program with a class that prints from its destructor and predict what each version prints.**

`return 0;` from `main` performs a normal function return, which means C++ first runs the destructors of all local objects in `main` (and then any globals, in reverse order of construction).

`std::exit(0)` immediately terminates the program.
It does **not** unwind the stack.
That means the destructors of any local objects still alive in `main` (or in any function above it on the call stack) **do not run**.
Functions registered with `std::atexit` *do* run, and global / static destructors *do* run, but stack objects are skipped.

Sketch:

```cpp
#include <cstdlib>
#include <iostream>

struct Local {
    const char *name;
    ~Local() { std::cout << "dtor " << name << "\n"; }
};

int main() {
    Local a{"a"};
    Local b{"b"};

    if (false /* change to true to compare */) {
        std::exit(0);
    }
    return 0;
}
```

With `return 0;` the program prints:

```
dtor b
dtor a
```

(Locals are destroyed in reverse order of construction.)

With `std::exit(0)` the program prints **nothing** --- both `Local` destructors are skipped.
This is exactly why `std::exit` is a sledgehammer: anything an RAII object was holding open (a file, a database connection, a temporary directory) is left dangling.
Prefer `return` from `main` whenever possible, and reserve `std::exit` for cases where you want to abort early from deep inside a call chain *and* you have already cleaned up anything that needed cleaning up.

**19. Write a program that seeds a `std::mt19937` from `std::random_device`, then uses it with a `std::uniform_int_distribution<int>(1, 100)` to print 10 random integers in the range `[1, 100]`. Now run the program twice and compare: do you get the same numbers each time? Then change the program to use a fixed seed (`std::mt19937 rng(42);`) and run it twice again. What changed, and why?**

```cpp
#include <iostream>
#include <random>

int main() {
    std::random_device rd;
    std::mt19937 rng(rd());
    std::uniform_int_distribution<int> dist(1, 100);

    for (int i = 0; i < 10; ++i) {
        std::cout << dist(rng) << " ";
    }
    std::cout << "\n";
    return 0;
}
```

`std::random_device` is a hardware-backed source of entropy where available; on systems without one, `std::random_device` may fall back to a deterministic pseudo-random generator --- the chapter's caveat.
Either way, on a typical desktop system two runs of this program produce **different** sequences of numbers, because each run reads a fresh seed from `random_device` (recall the chapter's caveat that `random_device` may be deterministic on some platforms).

If you replace the seeding line with a fixed constant:

```cpp
std::mt19937 rng(42);
```

then the engine starts in exactly the same state every run, and **the two runs print exactly the same 10 numbers**.
That is a feature, not a bug: it makes randomized programs reproducible (useful for tests and for debugging a problem you only see "sometimes") at the cost of being predictable.
For anything where unpredictability matters (games, simulations, anything user-facing), seed from `random_device`; for tests and reproducible experiments, seed from a known constant.

**20. Calculation: Use `<cmath>` and `<numbers>` to compute the area and circumference of a circle with radius `r = 4.0`. Show the formulas you used and the values you computed. Why is `std::numbers::pi` preferable to typing `3.14159265` in your code?**

```cpp
#include <cmath>
#include <iostream>
#include <numbers>

int main() {
    double r = 4.0;
    double area = std::numbers::pi * std::pow(r, 2);
    double circ = 2.0 * std::numbers::pi * r;
    std::cout << "area: "          << area << "\n";
    std::cout << "circumference: " << circ << "\n";
    return 0;
}
```

Output:

```
area: 50.2655
circumference: 25.1327
```

`std::numbers::pi` is precise to the full width of `double` (the same digits the library would round its internal value to).
A hand-typed literal like `3.14159265` is harder to verify, easy to typo, and still less precise than the library constant.
On top of that, the named constant signals intent: a future reader sees "the value is pi" rather than having to mentally compare a row of digits to one they remember.

**21. What does this print?**

```cpp
#include <cmath>
#include <iostream>

int main() {
    std::cout << std::floor(-1.5) << " "
              << std::ceil(-1.5)  << " "
              << std::round(-1.5) << " "
              << std::fmod(7.5, 2.0) << "\n";
    return 0;
}
```

**Predict each value before you compile it.**

It prints `-2 -1 -2 1.5`.

- `std::floor(-1.5)` rounds toward negative infinity, so down to `-2`.
- `std::ceil(-1.5)` rounds toward positive infinity, so up to `-1`.
- `std::round(-1.5)` rounds to nearest, halves *away from zero*, so `-2` (not `-1`).
- `std::fmod(7.5, 2.0)` returns the floating-point remainder of `7.5 / 2.0`, which is `1.5` (since `7.5 = 3 * 2.0 + 1.5`).

The asymmetry between `floor` and `round` for negative halves is the most common surprise here.

**22. Think about it: A program reads `int x;` without initializing it and then runs `std::cout << x;`. The first time you run it, it prints `0`. The second time, it prints `32767`. The third time, it prints `0` again. Is the program correct? What is the rule that makes this undefined behavior, and what should you do to make the program reliably print `0`?**

The program is **not** correct.
Reading an uninitialized non-static local variable is undefined behavior.
The standard does not guarantee that `x` is `0`, `32767`, or anything else --- the value is whatever bits happened to be at that stack location, which depends on the OS, the compiler, optimization flags, what other code ran first, and even the time of day.
That is exactly why two consecutive runs gave different answers.

The fix is to initialize:

```cpp
int x{};        // value-initialized to 0
int x = 0;      // explicit
int x{0};       // explicit, narrowing-checked
```

The first form, brace-initialization with empty braces, is sometimes called "value initialization" --- it guarantees zero for built-in types and the default-constructed value for class types.
Get into the habit of doing this for every local variable: even if today's compiler appears to give you `0`, tomorrow's compiler is allowed to give you garbage.

**23. Write a debugger session (in pseudocode --- you do not have to actually run it). Given this buggy program:**

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v;
    for (int i = 0; i < 5; ++i) {
        v.push_back(i);
    }
    for (std::size_t i = 0; i <= v.size(); ++i) {   // bug
        std::cout << v[i] << "\n";
    }
    return 0;
}
```

**List the gdb (or lldb) commands you would issue to:**

- set a breakpoint inside the second loop,
- run the program,
- inspect `i` and `v.size()` at each iteration,
- identify the iteration on which the program reads past the end of `v`.

**What compile flags would you use to build this program for the debugger?**

Compile with debug info and no optimization:

```
g++ -std=c++23 -g -O0 -o off off.cpp
```

`-g` embeds line numbers and variable names; `-O0` keeps the program close to the source so single-stepping is meaningful.

A pseudo-gdb session:

```
$ gdb ./off
(gdb) break 10             # inside the second loop's body
(gdb) run
...stops at line 10...
(gdb) print v.size()
$1 = 5
(gdb) print i
$2 = 0
(gdb) next
(gdb) print v[i]
$3 = 0
(gdb) continue
...repeat until...
(gdb) print i
$N = 5
(gdb) print v[i]
$M = <garbage or zero or anything>
```

(On a hardened standard library --- for example g++ with `-D_GLIBCXX_ASSERTIONS` or recent distro defaults --- `v[5]` may instead abort with an assertion failure rather than returning garbage.)

When `i` reaches `5`, the loop body still runs because the condition is `i <= v.size()` instead of `<`.
At that point `v[5]` reads past the last valid element, which is undefined behavior.
The debugger session catches it because you can see `i == 5` while `v.size() == 5` --- the accesses `v[i]` for `i = 0..4` are valid, and the `i = 5` access is the off-by-one bug.
Fix is to write `i < v.size()` (or, better, switch the loop to `for (int n : v)`).

In lldb, the equivalent commands are `b 9`, `run`, `p v.size()`, `p i`, `n`, `c`.
