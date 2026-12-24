# Project Description

Gorgo Starting C++ book for programming just starting C++ entitled `Gorgo Starting C++`
No previous programming experience is assumed.

## Chapters

- These rules do not apply to chapter 0 or the author intro
- DO NOT MODIFY THE AUTHOR INTRO section
- each numbered element in `Content` represents a chapter
- each chapter starts with a brief overview
- each chapter ends with a brief highlight of key points
- each chapter has some exercises to test reader's comprehesion. there should be a mix of the following types of questions:
    - though provoking questions to make them think a little deeper about what they have read
    - what does this do type questions, where they get a snippet of code and predict what it will do
    - calculation questions to quickly and objectively test comprehension, like `what is the sizeof ilist for int ilist[4] on a system where int is 32-bit?`
    - where is the bug type questions, where you show some code and ask what the problem is
    - propose a short test program they should write to test their knowledge
- an answer key should be generated as a separate document from the main chapter content, containing each exercise question and its answer

## Examples

- For strings, use 90s references, lyrics from 90s songs, and Spanish occasionally. Keep it short.
- avoid repeating lyrics in examples even across chapters
- Validate examples to make sure syntax and result is correct
- Compile examples with `g++ -std=c++23 -Wall -Wextra -pedantic` to verify correctness
- Always include the headers needed by every example (e.g., `#include <string>` when using `std::string`)
- Create short example programs to illustrate the concepts covered
- Do not use `using namespace` in examples --- fully qualify `std::` names, adding intermediate variables if a qualified expression would exceed the line limit. The one exception is `using namespace std::string_literals;`, required for the `s` suffix

## Format and Style

- Use Pandoc markdown
- Use correct grammar and capitalizations
- All callouts use `::: {.tip}` as the div class --- `callout.lua` only handles `.tip`
- Differentiate callout types with a bold label on the first line inside the div:
    - `**Tip:**` for idioms and best practices
    - `**Trap:**` for common mistakes
    - `**Wut:**` for unexpected or counterintuitive rules
- Callouts are rendered as full-width `tcolorbox` boxes via `callout.lua` --- do not use `wrapfigure`
- Keep the tone professional but light
- Preserve emojis and text emojis (e.g., `:'(`) in the text --- do not remove them
- Refer to the reader as `you`
- do not wrap sentences in the markdown. every sentence gets its own line
- the first time a fuction or operator is mentioned show it's signature
    -if it is overloaded and the overloaded variants aren't mentioned later, mention at the end of the subsection concisely. show signatures but not examples
- GB means 2^30^ bytes in this book --- do not switch to GiB or powers of ten

## Citations and ASSERTIONS.md

- assertions of external fact, history, or named best practice carry pandoc citations: `[@key]` markers backed by `references.bib`, rendered via `ieee.csl`
- Core Guidelines citations use a rule locator: `[@CppCoreGuidelines, rule C.21]`
- `ASSERTIONS.md` catalogs assertion sentences (Chapter | Line | Type | Statement | Citation); cited rows say `added [source](link)`, uncited rows record why no citation is needed
- the Line column points into the chapter files: after any chapter edit that adds or removes lines, renumber that chapter's rows by the net delta (watch for adjacent-number cascades; verify rows with `sed -n NNNp chXX.md`)
- when a new claim gets a citation, add a matching row

## Build

- Build with: `make` (or `make all` for both PDFs)
- Uses `pandoc` with `--lua-filter=../callout.lua` and `--pdf-engine=latexmk --pdf-engine-opt=-lualatex`
- `latexmk` handles the multi-pass build needed for the index; `-lualatex` routes it through lualatex so non-ASCII Unicode (CJK, polytonic Greek, emoji) renders correctly
- Requires `header-includes` for `\usepackage[most]{tcolorbox}` and `\usepackage{imakeidx}` + `\makeindex[intoc]` (already in frontmatter)
- the `Input index file input.idx not found` / makeindex usage lines during builds are harmless: imakeidx's automatic shell-escape run fails because pandoc invokes latexmk with `-outdir` in /tmp while the cwd stays here; latexmk's own makeindex rule builds the real index. The verified (but not yet applied) silencer is `\makeindex[intoc, noautomatic]`
- Font stack in `frontmatter.yaml`: `mainfont: TeX Gyre Pagella` (Palatino clone) for body text, `monofont: JetBrains Mono` for code with `-calt,-liga,-dlig` to disable code ligatures. luaotfload fallback chains in a raw `{=latex}` header block cover what the primary fonts do not: `main_fallback` adds `NotoSerifCJKJP` (CJK), `DejaVuSerif` (polytonic Greek), and `NotoColorEmoji:mode=harf` (color emoji); `mono_fallback` adds `NotoSansMonoCJKJP`, `DejaVuSansMono`, and `NotoColorEmoji`

## Table of Contents and Index

- TOC is generated automatically via `toc: true` and `toc-depth: 2` in the YAML frontmatter
- index uses LaTeX `makeidx` package with `\index{}` markers throughout the text
- place `\index{term}` at the primary introduction/definition of a term, not inside code blocks
- use `\index{parent!child}` for sub-entries (e.g., `\index{pointer!arithmetic}`)
- in `\index{}`, escape double quotes by doubling them (e.g., `\index{extern ""C""}`)
- `\printindex` goes at the end of `bibliography.md` (after the `#refs` div), so the index renders after the references at the very end of the book --- do not add it to chapter files

## 90s References

- PLAYLIST.md tracks all songs and references used in the text, organized by chapter
- do not repeat references already listed in PLAYLIST.md
- when adding or changing a reference in the text, update PLAYLIST.md to match
- avoid references to guns (including ammunition) and violence

# next 90s references

the next 90s songs to use

(all used --- add more here)

## Cross-References Between Chapters

- when a concept is introduced in one chapter and used in a later chapter, reference the earlier chapter rather than re-explaining it

## Content

DO NOT MODIFY THE AUTHOR INTRO section before chapter 0. it is written in lowercase to match the author's informal writing

0. How to use this book:
    - conventions explained
    - chapter layout
1. Introduction:
    - Lets look at the classic `Hello World!` program
    - `return` in `main`: return values, the implicit `return 0`, exit codes and how to display one
    - Explain how to compile and run it
    - Introduce the idea of namespaces
    - Intro to input and output using std::cin and std::cout
    - command-line arguments: `Hello ` argv[1] and USAGE messages
2. Variables
    - basic types: char, int, float, double, long double, ...
    - variables give a name to memory allocated to store the declared type
    - we can use [] to declare arrays of types
        - tricks to using multi dimensional arrays
        - the Pointers chapter will talk about the relationship between arrays and pointers
        - the "value" of an array is the address of the first element
    - const is used to mark a variable as unchanging.
        - const is a bit tricky to use with *, depending where the const is it prevents the pointer from changing or it prevents what the pointer is pointing to from being changed through the pointer
    - structures allow data to be grouped together
        - members accessed with . operator
        - assignment does a copy
3. Strings
    - std::string
    - Introduce common string operations
    - the `s` literal suffix (turns a string literal into a `std::string`)
4. Expressions
    - assignment operators
    - math operators
    - logical operators
    - bit operators
    - compound assignment operators
    - ternary operator
    - operator precedence
5. Control flow
    - if statements
    - while loop/do while
        - break/continue
    - for loops
    - reading until the input ends: `while (std::cin >> x)`, ending the input (Ctrl+D, Ctrl+Z, `<`, `|`), `eof()` after the loop, ways to test `std::cin`
    - switch statements
6. Functions
    - declarations vs definitions, forward declarations, void parameter lists
    - pass-by-value and pass-by-reference
    - const parameters. why they are important
    - structures can be problematic to pass by value
    - recursive functions
    - the call stack and stack frames (introduced with the recursion trace)
    - intro to lambdas: syntax, value and reference captures (details in the sequel)
    - function pointers (basics, typedef, callbacks); captureless lambdas as callbacks
7. Numbers
    - bases: decimal, binary, hex, octal
    - integer literals in other bases (`0b`, `0x`, `0`) and digit separators
    - numeric literal suffixes (`U`, `L`, `LL` for ints; `f`, `L` for floats) and what they prevent (the `s` suffix for `std::string` is in chapter 3)
    - printing in other bases with `std::format` / `std::println`
    - strings to/from numbers (`std::stoi`, `std::stod`, `std::to_string`)
    - two's complement
    - integer sizes, ranges, signed vs unsigned, overflow
    - binary addition and subtraction
    - shift operators (`<<`, `>>`)
    - byte order: big endian vs little endian, when it matters, `std::endian` and `std::byteswap`
    - floating point: sign, exponent, and mantissa; no unsigned floats; two zeros; decimals that cannot be stored exactly (the perfect multiple of SiN rule); why loop counters should not be floating point
8. Containers
    - std::array
    - std::vector
    - iterating through containers
9. I/O streams
    - string streams
    - file streams
    - error handling: the three state flags and why there are three, what a stream used as a condition tests, recovering with `clear()`
10. std::format and std::print
    - formatted I/O with std::format and std::print
    - Header: `#include <format>` or `#include <print>`
    - Implicit: `std::format("{},{}", 1, "hi")` -> `1,hi`
    - Indexed: `std::format("{1},{0}", 1, "hi")` -> `hi,1`
    - YOU CANNOT MIX IMPLICIT AND INDEXED!
        - `std::format("{},{1}", 1, "hi")` ->❌
    - `{arg-identifier:format-spec}`
    - `format-spec` after the `:` in a format string: `{:.2}` or `{1:.2}`
        - `[[fill]align][sign][#][0][width][.prec][type]`
        - `fill`: any character (default: space) except {}
        - `align`: `<` (left), `>` (right), `^` (center)
        - `sign`: `+` (on all #s), `-` (only neg), or space (for positive #s) 
        - `#`: alternate form (e.g., 0x for hex)
        - `0`: zero-padding (implies right align)
        - `width`: minimum field width
        - `prec`: fixed floats: # of digits after . else precision; strings: max len 
        - `type`: `d` (decimal), `x` (hex), `f` (fixed-point), `s` (string), `p` pointer, etc.
11. Classes
    - plain structs (usually called POD structs) vs classes
    - access specifiers
    - constructors/destructors: member initializer lists, delegating constructors, explicit
    - member methods, const member functions, the this pointer
    - splitting a class into header and source files
    - static members
    - operator overloading for classes, conversion operators
12. Exceptions
    - try/catch/throw
    - standard exception types (std::exception, std::runtime_error, std::logic_error)
    - throwing and catching exceptions
    - stack unwinding
    - noexcept
    - stream exceptions: `exceptions()` and `std::ios_base::failure` replace a check after every read with one catch block
    - std::expected (C++23) as an alternative to exceptions
    - when to use exceptions vs std::expected
13. Memory Management
    - scope, lifetime, storage duration
    - stack vs heap; pointer basics (&, *, ->, nullptr)
    - new/delete, new[]/delete[]
    - memory leaks, dangling pointers, double delete
    - a class that owns memory: new in the constructor, delete in the destructor (RAII)
    - the shallow copy problem with the compiler-generated copy operations; fix with a std::vector member (writing the special members is left to cc++)
    - smart pointers are left to cc++
    - move
14. Odds and Ends
    - explain exit() and when it might be more useful than return
    - explain using extern "C" to use c functions from c++
    - casting (static_cast, dynamic_cast, const_cast, reinterpret_cast)
    - time
    - random numbers
