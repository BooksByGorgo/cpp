# Chapter 7 Study Guide: Functions

## Differences from C++

- Name four C++ function features that C does not have.
- Given those differences, what do C functions still do well?

## Declarations, definitions, and prototypes

- What is a *prototype*, and why should you always have one in scope before calling a function?
- Where do prototypes usually live, and where does the definition live?
- In C, what does `int foo()` mean, and why is it different from `int foo(void)`?
- Why should every parameterless function use `(void)`?

## No overloading

- Why can't C have two functions named `max`?
- How does the standard library provide "overloaded" versions of `abs` for different types, and what naming convention does it follow?

## No default arguments

- Show a C++ prototype with a default argument and rewrite it as valid C.

## No pass by reference (and pointers as a workaround)

- In C, how are *all* function arguments passed?
- If C has no references, how do you write a function that modifies the caller's variable?
- When `add_bonus(&score, 10)` is called, what exactly does `add_bonus` receive --- a copy of the address or the original?
- Why does modifying `*score` inside `add_bonus` affect the caller's `score`?
- What are the three mechanical changes that turn a C++ `int &x` parameter into a C pointer parameter?
- Which of those three is the dangerous one to forget, and why does the compiler not catch it?
- A C function can only `return` one value. How do you return two?

### Experiment: swap

- Write a `swap` function that takes two `int *` parameters and swaps the values they point to.
- Call it on two variables in `main`.
- Then write a broken version that takes `int` parameters and verify that it does *not* swap the caller's values.

## `const` parameters

- What promise does `const` on a pointer parameter make to callers?
- Name two specific benefits you get from adding `const` to a pointer parameter.
- Why are `printf`, `strlen`, and `strcmp` natural users of `const char *`?

## Passing structures

- When you pass a struct by value, what happens at the call site in terms of memory?
- Why does `const struct T *p` become preferable once the struct grows past a few bytes?
- When should you drop the `const` from a struct pointer parameter?

### Experiment: measure struct copy cost

- Define a struct containing an `int[1000]` and a single `int count`.
- Write one function that takes the struct by value and one that takes a pointer to a `const` struct.
- Print `sizeof` the struct inside each function and note how many bytes get copied on each call.

## Recursion

- How does C allocate the local variables of a recursive function?
- Why does the naive Fibonacci recursion become unusable for inputs around 50?
- What happens in C when a recursive function exhausts the stack, and why can't you catch it?

### Experiment: recursion vs iteration

- Write a recursive factorial and an iterative factorial.
- Test both on small values, then time them on the largest input that fits in a `long`.

## Function pointers

- In the declaration `int (*fp)(int, int);`, why are the parentheses around `*fp` critical?
- What does `int *fp(int, int)` declare instead?
- How do you assign a function to a function-pointer variable, and how do you call through it?

### Simplifying with typedef

- How does `typedef int (*binop_fn)(int, int);` change the way you write parameters and locals?

## Callbacks

- What does it mean to pass a function as a callback?
- How is this C's equivalent of a C++ lambda or functor?
- Which standard library function is the chapter's preview of callbacks in practice?

### Experiment: transform array with callback

- Write a function `void transform(int *arr, int n, int (*fn)(int));` that applies `fn` to each element in place.
- Pass in a "double" function and a "negate" function from `main` and confirm the array changes as expected.

### Experiment: swap, done right and done wrong

- Write a `swap` that takes `int *a, int *b` and correctly exchanges the values in the caller.
- Write a broken `swap(int a, int b)` and verify that the caller's values are unchanged after it returns.
- Explain the difference in terms of pass-by-value.

## Variadic functions

- What in a prototype tells you that a function is variadic, and which arguments must every call still supply?
- Which two families of variadic functions from the standard library have you already been calling?
- What does the compiler do for an ordinary parameter that it cannot do for a variable argument?
- A variadic function is not told how many arguments it received or what their types are. Name three conventions it can use to find out, and say which one `printf` uses.
- What happens when a call does not follow the function's convention?
- Why can gcc and clang warn about a mismatched `printf` call, and why does that depend on the format string being a string literal?
- How does `std::println` in C++ differ from `printf` in what the compiler knows about the arguments?
- What are the default argument promotions, and how do they explain why `%f` prints both a `float` and a `double`?
- Why does `scanf` need `%lf` for a `double` when `printf` does not?
- What does each of `va_list`, `va_start`, `va_arg`, and `va_end` do?
- Why are `va_arg(args, char)` and `va_arg(args, float)` always wrong?
- Which two simpler designs should you consider before writing a variadic function?
- Which references does the chapter recommend before you write one for real use?

### Experiment: break the convention

- Type in the `sum` function from the chapter and confirm that `sum(3, 10, 50, 200)` returns 260.
- Change the call to `sum(4, 10, 50, 200)`, then to `sum(2, 10.0, 50)`. Compile each with `-Wall -Wextra`, note whether the compiler warns, and run it.
- Compile `printf("%s\n", 88);` with `-Wall` and compare what the compiler tells you this time.
