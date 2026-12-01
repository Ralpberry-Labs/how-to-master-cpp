# How to Master C++: The Complete 2027 Roadmap

**How to master C++** in 2027, from your first program to modern C++20/23, templates, concurrency, performance and the new C++26 features: this free roadmap explains what to learn in each stage, how long it takes, the best free and paid C++ books and courses, the compilers and tools professionals use, projects to build, and answers to the questions people most often search for when learning C++.

> Last reviewed: December 2026. Language status: **C++23** is the current published standard; **C++26** (reflection, contracts, `std::execution`, a hardened standard library) was technically completed by the ISO committee in 2026 and is going through final ballots. GCC 16 (April 2026) ships experimental reflection and contracts behind flags. Check the [cppreference compiler support table](https://en.cppreference.com/w/cpp/compiler_support) for what your compiler supports today.

## Table of Contents

- [Who This Roadmap Is For](#who-this-roadmap-is-for)
- [C++ in 2027: What Changed](#c-in-2027-what-changed)
- [The Roadmap at a Glance](#the-roadmap-at-a-glance)
- [Stage 1: Setup and Fundamentals](#stage-1-setup-and-fundamentals)
- [Stage 2: Memory, Pointers and RAII](#stage-2-memory-pointers-and-raii)
- [Stage 3: Classes, Value Semantics and Move Semantics](#stage-3-classes-value-semantics-and-move-semantics)
- [Stage 4: The Standard Library](#stage-4-the-standard-library)
- [Stage 5: Templates, Concepts and Generic Programming](#stage-5-templates-concepts-and-generic-programming)
- [Stage 6: Build Systems, Tooling and Safety](#stage-6-build-systems-tooling-and-safety)
- [Stage 7: Concurrency](#stage-7-concurrency)
- [Stage 8: Performance and Mastery](#stage-8-performance-and-mastery)
- [Choosing a Compiler and IDE](#choosing-a-compiler-and-ide)
- [Best C++ Resources Compared](#best-c-resources-compared)
- [Books](#books)
- [Courses, Videos and Practice](#courses-videos-and-practice)
- [Tooling Cheat Sheet](#tooling-cheat-sheet)
- [Projects to Build, by Level](#projects-to-build-by-level)
- [Common Mistakes and How to Avoid Them](#common-mistakes-and-how-to-avoid-them)
- [How to Know You Have Mastered C++](#how-to-know-you-have-mastered-c)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)

## Who This Roadmap Is For

- **Beginners** who chose C++ for games, systems, embedded, finance, robotics or competitive programming.
- **Students** whose courses teach "C with classes" and who want to write modern C++.
- **C developers** moving to C++.
- **Experienced C++ developers** who learned C++98/03 and want to catch up on C++11 through C++26.

Time estimates assume about **8-10 focused hours per week**. C++ is a large language; "mastery" is a multi-year journey, but you can be productive within months.

## C++ in 2027: What Changed

Modern C++ is a very different language from the C++ many courses still teach.

| Standard | Headline features |
|---|---|
| C++11 | `auto`, range-`for`, lambdas, move semantics, `unique_ptr`/`shared_ptr`, `constexpr`, threads and atomics |
| C++14 | Generic lambdas, `make_unique`, relaxed `constexpr` |
| C++17 | `std::optional`, `std::variant`, `std::string_view`, structured bindings, `if constexpr`, parallel algorithms, `<filesystem>` |
| C++20 | **Concepts**, **ranges**, **coroutines**, **modules**, `std::span`, `std::format`, three-way comparison (`<=>`), `consteval` |
| C++23 | `std::expected`, `std::print`/`println`, `std::mdspan`, `std::generator`, deducing `this`, `import std;`, `std::flat_map` |
| C++26 | **Static reflection**, **contracts** (`pre`, `post`, `contract_assert`), **`std::execution`** (senders/receivers), hardened standard library, "erroneous behavior" for uninitialized reads, `std::simd`, `#embed` |

**Safety is the big theme.** Governments and companies have pushed for memory-safe languages, and the committee answered with a hardened library mode, erroneous behavior instead of undefined behavior for uninitialized variables, and contracts. Learning C++ in 2027 means learning to use these, plus sanitizers and static analysis, from day one.

**Practical takeaway:** learn C++20 as your baseline, use C++23 features your compiler supports (`std::print`, `std::expected`), and follow C++26 as it lands in GCC, Clang and MSVC.

## The Roadmap at a Glance

| Stage | Focus | Time | You can now... |
|---|---|---|---|
| 1 | Setup and fundamentals | 4-6 weeks | Write programs with functions, `std::vector`, `std::string` |
| 2 | Memory and RAII | 3-4 weeks | Explain object lifetimes, references, pointers, smart pointers |
| 3 | Classes and move semantics | 4-6 weeks | Write correct value types; apply the rule of zero/five |
| 4 | Standard library | 4-6 weeks | Use containers, algorithms, ranges, `optional`/`variant`/`expected` |
| 5 | Templates and concepts | 6-8 weeks | Write generic code with constraints and good error messages |
| 6 | Tooling and safety | 2-4 weeks | Use CMake, package managers, sanitizers, clang-tidy, tests |
| 7 | Concurrency | 4-6 weeks | Write correct multi-threaded code with atomics and the memory model |
| 8 | Performance and mastery | ongoing | Profile, optimize for caches, read assembly, design libraries |

From zero, expect about **12-18 months** to be a solid professional C++ developer, and several years for deep expertise.

## Stage 1: Setup and Fundamentals

**Time:** 4-6 weeks (2 weeks if you already program).

**Set up:** a compiler (GCC, Clang or MSVC), an editor with clangd or an IDE (see [Choosing a Compiler and IDE](#choosing-a-compiler-and-ide)), and [Compiler Explorer](https://godbolt.org/) for trying snippets online.

**Always compile with warnings:** `-Wall -Wextra -Wpedantic` (GCC/Clang) or `/W4` (MSVC), and `-std=c++23` (or the newest your compiler supports).

**Learn:**
- How compilation works: preprocessor, compiler, linker; headers vs source files
- Fundamental types, initialization (prefer brace `{}` initialization), `const`, `constexpr`
- `auto` and type deduction basics
- Control flow, functions, overloading, default arguments
- `std::string`, `std::vector`, `std::array`, range-based `for`
- Input/output with `std::print`/`std::println` (C++23) and iostreams
- References (`T&`, `const T&`) and passing arguments efficiently
- Enumerations (`enum class`), structs
- Basic debugging with gdb, lldb or your IDE debugger

```cpp
#include <print>
#include <string>
#include <vector>

int main() {
    std::vector<std::string> names{"Ada", "Bjarne", "Grace"};
    for (const auto& name : names)
        std::println("Hello, {}!", name);
}
```

**Best free resource:** [learncpp.com](https://www.learncpp.com/). It is free, kept up to date, teaches modern C++ from zero and is widely recommended by experienced C++ developers. Work through it in order and do the quizzes.

**Milestone:** you can write a program that reads a file, processes records into a `std::vector` of structs, and prints a report.

## Stage 2: Memory, Pointers and RAII

**Time:** 3-4 weeks. This is the heart of C++.

**Learn:**
- Stack vs heap, object lifetime, scope
- Pointers, `nullptr`, pointer arithmetic (and why you rarely need it)
- `new`/`delete` (to understand them, not to use them in everyday code)
- **RAII:** resources are owned by objects whose destructors release them
- **Smart pointers:** `std::unique_ptr` (default), `std::shared_ptr` (shared ownership), `std::weak_ptr` (break cycles)
- Dangling references, use-after-free, double free, buffer overflows, memory leaks
- **Undefined behavior:** what it is and why the optimizer assumes it never happens
- `std::span` and `std::string_view` as non-owning views (and their lifetime pitfalls)

**Rule of thumb:** owning raw pointers and manual `delete` are a code smell in modern C++. Use values, containers and `std::unique_ptr`.

**Resources:**
- learncpp.com chapters on pointers, references, dynamic allocation and smart pointers.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines): the "R: Resource management" and "ES: Expressions and statements" sections.

**Exercise:** write a small program with a deliberate use-after-free and a buffer overflow, then catch both with AddressSanitizer (`-fsanitize=address -g`).

**Milestone:** you can explain who owns every resource in your program.

## Stage 3: Classes, Value Semantics and Move Semantics

**Time:** 4-6 weeks.

**Learn:**
- Classes, constructors, member initializer lists, destructors
- Invariants and encapsulation
- Copy constructor and copy assignment; **move constructor and move assignment**
- **Rule of zero** (prefer it) and **rule of five**
- `std::move` and `std::forward`, value categories (lvalue, rvalue, xvalue)
- Operator overloading and `operator<=>` (defaulted comparisons)
- Inheritance, `virtual`, `override`, `final`, virtual destructors, abstract classes
- When to use runtime polymorphism vs `std::variant` vs templates
- `explicit` constructors, `noexcept`, `[[nodiscard]]`
- Exceptions and exception safety guarantees (basic, strong, nothrow); `std::expected` (C++23) for expected errors

```cpp
struct Point {
    int x{}, y{};
    auto operator<=>(const Point&) const = default; // ==, <, > ... for free
};

class Buffer {
    std::vector<std::byte> data_;   // rule of zero: vector handles copy/move/destroy
public:
    explicit Buffer(std::size_t n) : data_(n) {}
    [[nodiscard]] std::size_t size() const noexcept { return data_.size(); }
};
```

**Resources:**
- *A Tour of C++*, 3rd edition, by Bjarne Stroustrup (paid): a compact tour of modern C++ for programmers.
- [Hacking C++](https://hackingcpp.com/): free, visual cheat sheets and articles on modern C++.
- [CppCon "Back to Basics" talks](https://www.youtube.com/@CppCon): free; search the channel for "Back to Basics" on move semantics, RAII and classes.

**Milestone:** you can write a class that manages a resource and explain exactly which special member functions the compiler generates.

## Stage 4: The Standard Library

**Time:** 4-6 weeks.

**Learn:**
- **Containers:** `vector` (default), `array`, `deque`, `list`, `map`/`set`, `unordered_map`/`unordered_set`, `flat_map` (C++23); complexity and iterator invalidation
- **Algorithms:** `sort`, `find_if`, `transform`, `accumulate`, `partition`, `lower_bound`, and the `std::ranges::` versions
- **Ranges and views** (C++20/23): `views::filter`, `views::transform`, `views::zip`, `views::enumerate`, `ranges::to`
- **Vocabulary types:** `optional`, `variant` + `visit`, `any`, `expected`, `tuple`
- **Strings and text:** `string`, `string_view`, `std::format`, `<charconv>`
- `<chrono>` for time, `<filesystem>` for files, `<random>` for random numbers
- Iterators and iterator categories
- Lambdas in depth: captures, generic lambdas, `mutable`

```cpp
#include <algorithm>
#include <ranges>
#include <vector>

auto even_squares(const std::vector<int>& v) {
    return v | std::views::filter([](int x) { return x % 2 == 0; })
             | std::views::transform([](int x) { return x * x; })
             | std::ranges::to<std::vector>();   // C++23
}
```

**Resources:**
- [cppreference.com](https://en.cppreference.com/): the reference you will use daily.
- *The C++ Standard Library*, 2nd edition, Nicolai Josuttis (paid; covers C++11, still useful for containers and algorithms).
- Sean Parent's talk "C++ Seasoning" (search the GoingNative 2013 recordings): "no raw loops" thinking.

**Milestone:** you write algorithms and ranges instead of hand-written loops where it improves clarity, and you know the complexity of every container you use.

## Stage 5: Templates, Concepts and Generic Programming

**Time:** 6-8 weeks.

**Learn:**
- Function and class templates, template argument deduction, CTAD
- Specialization (full and partial), non-type template parameters
- Variadic templates and fold expressions
- **Concepts** and `requires` clauses (C++20): constrain templates and get readable errors
- `if constexpr`, `constexpr` and `consteval` functions, compile-time computation
- Type traits (`<type_traits>`), perfect forwarding, forwarding references
- SFINAE (to read older code; prefer concepts in new code)
- Deducing `this` (C++23)
- **Static reflection (C++26):** the `^^` operator, `std::meta` functions and splicing with `[: :]`. Try it on Compiler Explorer with GCC trunk/16 (`-std=c++26 -freflection`) or the Bloomberg Clang fork.

```cpp
#include <concepts>

template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;

template <Number T>
constexpr T clamp_to(T value, T lo, T hi) {
    return value < lo ? lo : (value > hi ? hi : value);
}
```

**Resources:**
- *C++ Templates: The Complete Guide*, 2nd edition, David Vandevoorde, Nicolai Josuttis and Douglas Gregor (paid): the definitive book.
- *C++20: The Complete Guide*, Nicolai Josuttis (paid): concepts, ranges, modules, coroutines.
- [cppreference: Constraints and concepts](https://en.cppreference.com/w/cpp/language/constraints).
- [C++ Insights](https://cppinsights.io/): see what the compiler generates for templates, lambdas and range-for.

**Milestone:** you can write a constrained generic container or algorithm and read template-heavy library code.

## Stage 6: Build Systems, Tooling and Safety

**Time:** 2-4 weeks, then continuously.

**Learn:**
- **[CMake](https://cmake.org/):** targets, `target_link_libraries`, `target_compile_features`, presets. Follow the [official CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) and [An Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/) (free).
- **Package managers:** [vcpkg](https://vcpkg.io/) or [Conan](https://conan.io/)
- **Testing:** [GoogleTest](https://github.com/google/googletest), [Catch2](https://github.com/catchorg/Catch2) or [doctest](https://github.com/doctest/doctest)
- **Sanitizers:** [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html), [UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html), [ThreadSanitizer](https://clang.llvm.org/docs/ThreadSanitizer.html), MemorySanitizer; run them in CI
- **Static analysis:** [clang-tidy](https://clang.llvm.org/extra/clang-tidy/), compiler warnings as errors, [cppcheck](https://cppcheck.sourceforge.io/)
- **Formatting:** [clang-format](https://clang.llvm.org/docs/ClangFormat.html)
- **Editor intelligence:** [clangd](https://clangd.llvm.org/) with `compile_commands.json`
- **Hardening:** standard library hardening ([libc++ hardening modes](https://libcxx.llvm.org/Hardening.html), `_GLIBCXX_ASSERTIONS` for libstdc++) and the [OpenSSF compiler hardening guide](https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.html)
- **Modules:** `import std;` and named modules are usable with recent CMake and compilers; know how they differ from headers

**Best pick:** CMake + vcpkg + GoogleTest or Catch2 + clang-tidy + ASan/UBSan in CI. That is the most common setup in open-source C++ today.

**Milestone:** a fresh clone of your project configures, builds, tests and runs sanitizers with a couple of commands.

## Stage 7: Concurrency

**Time:** 4-6 weeks.

**Learn:**
- `std::thread`, `std::jthread` (C++20, auto-join and stop tokens)
- Mutexes, `std::scoped_lock`, `std::unique_lock`, condition variables
- `std::atomic` and the **C++ memory model** (sequential consistency, acquire/release, relaxed)
- Data races are undefined behavior; ThreadSanitizer finds them
- `std::async` and futures (and their limits)
- Latches, barriers, semaphores (C++20)
- Coroutines (C++20) and `std::generator` (C++23)
- **`std::execution`** (C++26): senders and receivers for structured async code; try it today via [NVIDIA's stdexec](https://github.com/NVIDIA/stdexec) reference implementation
- Thread pools, lock-free basics, false sharing

**Resources:**
- *C++ Concurrency in Action*, 2nd edition, Anthony Williams (Manning, paid): the standard book.
- [cppreference: memory order](https://en.cppreference.com/w/cpp/atomic/memory_order).
- Herb Sutter's talk "atomic<> Weapons" (free on YouTube; search the title): the memory model explained.

**Milestone:** you can build a thread-safe queue and thread pool, and TSan reports no races under load.

## Stage 8: Performance and Mastery

**Time:** ongoing.

**Learn:**
- **Measure first:** [perf](https://perfwiki.github.io/main/), [Valgrind](https://valgrind.org/) (Callgrind, Cachegrind), Intel VTune, Apple Instruments, [Tracy](https://github.com/wolfpld/tracy) profiler
- **Benchmarking:** [Google Benchmark](https://github.com/google/benchmark); avoid the optimizer deleting your benchmark
- **CPU caches and data-oriented design:** contiguous memory, structure of arrays, branch prediction
- **Reading assembly** on [Compiler Explorer](https://godbolt.org/)
- Allocation strategies: `std::pmr`, arenas, small buffer optimization
- SIMD: intrinsics, auto-vectorization, `std::simd` (C++26)
- Link-time optimization and profile-guided optimization
- ABI stability, library design, `pimpl`
- **The standard itself:** the [working draft](https://eel.is/c++draft/) and [WG21 papers](https://open-std.org/jtc1/sc22/wg21/docs/papers/); trip reports on [Herb Sutter's blog](https://herbsutter.com/)

**Free deep resources:**
- [Agner Fog's optimization manuals](https://www.agner.org/optimize/): free, legendary.
- [Algorithms for Modern Hardware](https://en.algorithmica.org/hpc/) by Sergey Slotin: free online book on performance engineering.
- [What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) by Ulrich Drepper: free paper.

**Milestone:** you can make a hot loop measurably faster, explain why using the generated assembly and profiler data, and prove it with a benchmark.

## Choosing a Compiler and IDE

| Compiler | Platforms | Notes |
|---|---|---|
| [GCC](https://gcc.gnu.org/) | Linux, macOS, Windows (MinGW) | Fast to adopt new standards; GCC 16 has experimental C++26 reflection and contracts |
| [Clang/LLVM](https://clang.llvm.org/) | All major platforms | Excellent diagnostics and tooling (clangd, clang-tidy, sanitizers) |
| [MSVC](https://visualstudio.microsoft.com/vs/features/cplusplus/) | Windows | Standard on Windows and for many game studios |

| IDE / editor | Cost | Notes |
|---|---|---|
| [Visual Studio](https://visualstudio.microsoft.com/) | Free Community edition (license limits for organizations) | Best on Windows; great debugger |
| [CLion](https://www.jetbrains.com/clion/) | Paid; free for non-commercial use | Cross-platform, CMake-native |
| [VS Code](https://code.visualstudio.com/docs/languages/cpp) + clangd or the C/C++ extension | Free | Lightweight and flexible |
| Xcode | Free | macOS/iOS development |

**Best pick:** on Windows, Visual Studio Community. On macOS or Linux, VS Code with clangd plus Clang or GCC, or CLion if you prefer an all-in-one IDE.

## Best C++ Resources Compared

| Resource | Type | Cost | Level | Best for |
|---|---|---|---|---|
| [learncpp.com](https://www.learncpp.com/) | Tutorial | Free | Beginner to intermediate | The best free starting point |
| [cppreference.com](https://en.cppreference.com/) | Reference | Free | All | Precise documentation of the language and library |
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Guidelines | Free | Intermediate+ | How to write safe, modern C++ |
| [Hacking C++](https://hackingcpp.com/) | Cheat sheets + articles | Free | Beginner to intermediate | Visual summaries of the standard library |
| [Stanford CS106L](https://web.stanford.edu/class/cs106l/) | University course | Free materials | Intermediate | Modern C++ features with slides and assignments |
| [Modern C++ Tutorial](https://github.com/changkun/modern-cpp-tutorial) | Book (GitHub) | Free | Intermediate | Fast catch-up on C++11-20 for experienced devs |
| *A Tour of C++* (3rd ed.) | Book | Paid | Intermediate | Short overview of modern C++ by its creator |
| *Programming: Principles and Practice Using C++* (3rd ed.) | Book | Paid | Beginner | Textbook for first-time programmers |
| [CppCon](https://www.youtube.com/@CppCon) | Conference talks | Free | All | "Back to Basics" track and expert talks |
| [Exercism C++ track](https://exercism.org/tracks/cpp) | Exercises + mentoring | Free | Beginner to intermediate | Practice with feedback |

**Best pick:** learncpp.com (free) as your main path, cppreference as your reference, the Core Guidelines for style, then *A Tour of C++* and *Effective Modern C++* to deepen.

## Books

**Free (legally free online):**
- [learncpp.com](https://www.learncpp.com/): free online tutorial that reads like a book.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines), edited by Bjarne Stroustrup and Herb Sutter.
- [Modern C++ Tutorial: C++11/14/17/20 On the Fly](https://github.com/changkun/modern-cpp-tutorial) by Changkun Ou.
- [Algorithms for Modern Hardware](https://en.algorithmica.org/hpc/) by Sergey Slotin.
- [Agner Fog's optimization manuals](https://www.agner.org/optimize/).

**Paid (worth buying):**
- *Programming: Principles and Practice Using C++*, 3rd edition, Bjarne Stroustrup (Addison-Wesley, 2024): for beginners.
- *A Tour of C++*, 3rd edition, Bjarne Stroustrup (Addison-Wesley, 2022): for programmers new to modern C++.
- *Effective Modern C++*, Scott Meyers (O'Reilly, 2014): 42 items on C++11/14 that remain essential.
- *C++ Templates: The Complete Guide*, 2nd edition, Vandevoorde, Josuttis and Gregor (2017).
- *C++20: The Complete Guide* and *C++17: The Complete Guide*, Nicolai Josuttis.
- *C++ Concurrency in Action*, 2nd edition, Anthony Williams (Manning, 2019).
- *C++ Software Design*, Klaus Iglberger (O'Reilly, 2022): design patterns and architecture in modern C++.
- *Beautiful C++: 30 Core Guidelines for Writing Clean, Safe, and Fast Code*, J. Guy Davidson and Kate Gregory (Addison-Wesley, 2021).

## Courses, Videos and Practice

- [learncpp.com](https://www.learncpp.com/): free.
- [Stanford CS106L](https://web.stanford.edu/class/cs106l/): free course materials.
- [CppCon YouTube](https://www.youtube.com/@CppCon): free; start with the "Back to Basics" playlists.
- [C++ Weekly with Jason Turner](https://www.youtube.com/@cppweekly): free short weekly episodes.
- [isocpp.org Get Started](https://isocpp.org/get-started): the Standard C++ Foundation's starting page.
- [Exercism C++ track](https://exercism.org/tracks/cpp): free practice.
- [Codeforces](https://codeforces.com/) and [AtCoder](https://atcoder.jp/): competitive programming, where C++ is the dominant language.
- [Ray Tracing in One Weekend](https://raytracing.github.io/): free book series and a classic C++ project.

## Tooling Cheat Sheet

```bash
# Compile with warnings, debug info and sanitizers
g++ -std=c++23 -Wall -Wextra -Wpedantic -g -fsanitize=address,undefined main.cpp -o app
clang++ -std=c++23 -Wall -Wextra -g -fsanitize=thread main.cpp -o app   # data races

# Optimized build
g++ -std=c++23 -O2 -DNDEBUG main.cpp -o app

# CMake configure + build + test
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build -j
ctest --test-dir build --output-on-failure

# Static analysis and formatting
clang-tidy src/*.cpp -p build
clang-format -i src/*.cpp include/*.hpp

# Debugging and profiling
gdb ./app        # or lldb ./app
valgrind --tool=callgrind ./app
perf record -g ./app && perf report
```

## Projects to Build, by Level

**Beginner**
1. **Command-line calculator** with an expression parser.
2. **Student grade manager** reading and writing CSV files.
3. **Text-based game** (hangman, tic-tac-toe with a simple AI).

**Intermediate**
4. **Your own `vector<T>`** with correct copy/move semantics and exception safety; test it with sanitizers.
5. **JSON parser** returning `std::variant` values and `std::expected` errors.
6. **Ray tracer** following [Ray Tracing in One Weekend](https://raytracing.github.io/).
7. **HTTP server** with sockets (or Asio), a thread pool and a simple router.
8. **2D game** with [SFML](https://www.sfml-dev.org/) or [raylib](https://www.raylib.com/).

**Advanced**
9. **Memory allocator** (arena or pool) with benchmarks against `malloc`.
10. **Lock-free single-producer single-consumer queue**, verified with TSan and stress tests.
11. **Bytecode virtual machine** for a small language (see the C half of [Crafting Interpreters](https://craftinginterpreters.com/)).
12. **Key-value database** with an LSM tree or B-tree, persistence and crash recovery.
13. **Contribute** to an open-source C++ project (LLVM, a game engine, a library you use).

## Common Mistakes and How to Avoid Them

| Mistake | Fix |
|---|---|
| Learning "C with classes" from old tutorials | Use learncpp.com and C++17/20/23 resources |
| Raw `new`/`delete` everywhere | Use values, containers and `std::unique_ptr` |
| Ignoring compiler warnings | Turn on `-Wall -Wextra` (or `/W4`) and treat warnings as errors in CI |
| Never running sanitizers | Run ASan + UBSan on every test run; TSan for threaded code |
| Returning references or views to locals | Understand lifetimes; be careful with `string_view` and `span` |
| Uninitialized variables | Always initialize; use `{}` |
| Premature micro-optimization | Profile first; algorithms and data layout matter more |
| `using namespace std;` in headers | Never in headers; prefer explicit qualification |
| Overusing inheritance | Prefer composition, value types, `std::variant` or templates |
| Mixing signed and unsigned arithmetic | Use `std::ssize`, enable `-Wsign-conversion`, be deliberate |

## How to Know You Have Mastered C++

You can:
- [ ] Explain object lifetime, ownership and RAII, and avoid leaks without thinking
- [ ] Explain value categories and implement move semantics correctly
- [ ] Apply the rule of zero, and the rule of five when needed
- [ ] Choose containers and algorithms by complexity and memory layout
- [ ] Write constrained templates with concepts and read template-heavy code
- [ ] Explain undefined behavior and find it with sanitizers
- [ ] Explain the C++ memory model and write correct atomics code
- [ ] Set up CMake, a package manager, tests, sanitizers and clang-tidy for a new project
- [ ] Profile, read assembly, and justify optimizations with benchmarks
- [ ] Follow C++26 proposals and explain what reflection and contracts add

## FAQ

**How long does it take to learn C++?**
Basics take 2-3 months; being productive on a real codebase takes about a year of regular practice; deep expertise (templates, memory model, performance) takes several years. C++ rewards steady, long-term study.

**Is C++ still worth learning in 2027?**
Yes for games and game engines, high-performance computing, trading systems, embedded and automotive, browsers, databases, compilers, robotics and AI infrastructure (inference runtimes and GPU libraries). It is less common for web backends and general app development.

**C++ or Rust?**
Rust gives memory safety by default and is growing fast in new systems projects. C++ has a far larger existing codebase and job market, especially in games, finance and embedded. Many systems developers learn both; C++ knowledge makes Rust's rules easier to understand, and vice versa.

**Should I learn C before C++?**
No. Modern C++ teaching starts directly with C++ (strings, vectors, RAII), and learning C first can build habits you later unlearn. Learn C separately if you need it for embedded or kernel work.

**Which C++ standard should I learn?**
Learn C++20 as a baseline and use C++23 features your compiler supports. Most industry codebases are on C++17 or C++20.

**Is cppreference or cplusplus.com better?**
[cppreference.com](https://en.cppreference.com/) is more complete and up to date, and is what most experienced developers use.

**What is C++26 reflection?**
Compile-time introspection of your program: you can ask for a type's members, enumerators or function parameters, and generate code from them, with no runtime cost. It enables things like automatic serialization and enum-to-string without macros.

**Do I need to know assembly?**
Not to start. Being able to read the output of Compiler Explorer becomes valuable once you work on performance.

**Is C++ good for competitive programming?**
Yes. It is the most popular language on Codeforces and AtCoder because of its speed and the standard library's algorithms and containers.

**Is C++ being "banned" for memory safety?**
No. Some government agencies recommend memory-safe languages for new code and plans for improving the safety of existing C/C++ code. The C++ community's response includes hardened libraries, contracts, profiles proposals and better tooling. Writing modern, sanitizer-tested C++ is part of that answer.

## Where to Go Next

- **Game development:** [Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine), [raylib](https://www.raylib.com/), [SFML](https://www.sfml-dev.org/).
- **Graphics:** [LearnOpenGL](https://learnopengl.com/) and [vulkan-tutorial.com](https://vulkan-tutorial.com/).
- **Embedded:** C++ on microcontrollers with [Zephyr](https://docs.zephyrproject.org/) or Arduino-class boards.
- **Compilers and tools:** the [LLVM tutorial "Kaleidoscope"](https://llvm.org/docs/tutorial/).
- **GPU and AI infrastructure:** CUDA C++, [llama.cpp](https://github.com/ggml-org/llama.cpp) as a real-world codebase to read.
- **Stay current:** [isocpp.org](https://isocpp.org/) news, [Herb Sutter's trip reports](https://herbsutter.com/), CppCon and C++Now talks.

## Contributing

Found a broken link, an outdated recommendation or a great free C++ resource that is missing? Open an issue or a pull request. Please keep additions:
- **Real and verified** (link to the official page),
- **Legally free** if listed as free,
- **Clearly marked** as paid when they cost money,
- Written in your own words.

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
