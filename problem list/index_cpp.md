# C++, Clang, CMake and systems

## What this is

A list of topics for C++, for the clang toolchain, for CMake, and for the
hardware, kernel and networking topics under low latency C++. One line for
each topic. Two pages on each line.

This file is the one list of topics. The lobster project
(`msohail22/lobster`) keeps no topic list of its own. Its list moved here on
2026-11-16, as topics 641 to 727.

The first page is the documents. It tells you the exact rule. The second page
is a tutorial. It teaches you the topic.

Read the tutorial first. Then read the documents. Then write code.

## The pages

| Name | What it is |
|---|---|
| `cppreference` | The C++ reference. The exact rule for a language feature or a library part. |
| `clang docs` | The clang and LLVM documents. Flags, sanitizers and tools. |
| `CMake docs` | The CMake reference for one command, one variable or one manual. |
| `CMake tutorial` | The official CMake tutorial, one step for each chapter. |
| `learncpp` | A full C++ course. The best start for a language topic. |
| `hacking C++` | Short pages with pictures. Good for the library and for the tools. |
| `Core Guidelines` | The rules from the C++ committee. Used where no tutorial exists. |
| `the draft` | The draft C++ standard. The exact words. Use it to settle a question. |
| `LLVM docs` | The LLVM reference: the IR, the passes, the tools. |
| `LLVM tutorial` | The LLVM frontend tutorial, one step for each chapter. |
| `lld docs` / `lldb docs` | The LLVM linker and the LLVM debugger. |
| `Itanium ABI` | The C++ ABI document. Name mangling and object layout. |
| `LLVM blog` | The series on undefined behaviour and the optimiser. |
| `Compiler Explorer` | Shows the assembly for your code. Open it for any performance topic. |
| `Valgrind manual` | memcheck, cachegrind, helgrind. |
| `perf wiki` | The Linux profiler. |
| `Preshing` | Articles on lock free code and memory orders. |
| `google benchmark` / `GoogleTest` | The benchmark and test libraries. |
| `clang-tidy docs` | The clang-tidy check list and configuration. |
| `kernel docs` | The Linux kernel documents. Memory, power, scheduler, networking. |
| `man pages` | The Linux manual pages on man7.org. The exact system call rule. |
| `Algorithmica` | A free book on fast code for real CPUs. Caches, pipelines, SIMD. |
| `Agner Fog` | The microarchitecture manual. How each CPU runs instructions. |
| `Intel intrinsics` | The list of every SIMD intrinsic and what it does. |
| `Brendan Gregg` | Articles on Linux performance tools, flame graphs and eBPF. |
| `Lord of the io_uring` | A guide to io_uring and liburing, with examples. |
| `DPDK docs` | The DPDK programmer's guide. |
| `LWN` | Articles that explain one kernel feature in depth. |
| `RFC` | The internet standards, on rfc-editor.org. |
| `Wikipedia` | Used for theory with no better first page. |
| `GitHub` | A project's own repository or document. |
| `arXiv` | The research paper behind a technique. |
| `rigtorp` | Articles on ring buffers and lock free queues in C++. |
| `Seastar` | The shard per core framework and its documents. |
| `HdrHistogram` | The latency histogram and its documents. |
| `Google SRE book` / `Google research` / `CACM` | Overload, cascading failure and tail latency. |
| Other project sites | `jemalloc`, `simdjson`, `ebpf.io`, `hwloc`, `Boost.Context`, `Cloudflare blog`, `Beej's guide`, `Protocol Buffers`, `FlatBuffers`, `Cap'n Proto`, `x86-64 psABI`, `Abseil`, `xxHash`, `memcached blog`: the official page of that one tool. |

## Rules for this file

1. Every page address comes from the site's own list of pages.
2. Every page address is tested. A page that fails is removed.
3. One topic for each line. No levels.
4. Each topic has a box. Change `[ ]` to `[x]` when the topic is done.
   GitHub shows the box but does not let you click it, so you edit the character.

## Topics

### Toolchain and compilation model

1. [ ] How a C++ program is built — [cppreference](https://en.cppreference.com/cpp/language/translation_phases) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-the-compiler-linker-and-libraries/)
2. [ ] Translation units and separate compilation — [cppreference](https://en.cppreference.com/cpp/language/definition) · [hacking C++](https://hackingcpp.com/cpp/lang/separate_compilation)
3. [ ] The preprocessor — [cppreference](https://en.cppreference.com/cpp/preprocessor) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-the-preprocessor/)
4. [ ] Header files — [cppreference](https://en.cppreference.com/cpp/language/definition) · [learncpp](https://www.learncpp.com/cpp-tutorial/header-files/)
5. [ ] Header guards — [cppreference](https://en.cppreference.com/cpp/preprocessor/conditional) · [learncpp](https://www.learncpp.com/cpp-tutorial/header-guards/)
6. [ ] Forward declarations — [cppreference](https://en.cppreference.com/cpp/language/declarations) · [learncpp](https://www.learncpp.com/cpp-tutorial/forward-declarations/)
7. [ ] One definition rule — [cppreference](https://en.cppreference.com/cpp/language/definition) · [learncpp](https://www.learncpp.com/cpp-tutorial/programs-with-multiple-code-files/)
8. [ ] Internal and external linkage — [cppreference](https://en.cppreference.com/cpp/language/storage_duration) · [learncpp](https://www.learncpp.com/cpp-tutorial/internal-linkage/)
9. [ ] Inline functions and variables — [cppreference](https://en.cppreference.com/cpp/language/inline) · [learncpp](https://www.learncpp.com/cpp-tutorial/inline-functions-and-variables/)
10. [ ] Static and dynamic libraries — [cppreference](https://en.cppreference.com/cpp/language/definition) · [learncpp](https://www.learncpp.com/cpp-tutorial/a1-static-and-dynamic-libraries/)
11. [ ] Choosing a language standard — [cppreference](https://en.cppreference.com/cpp/language/history) · [learncpp](https://www.learncpp.com/cpp-tutorial/configuring-your-compiler-choosing-a-language-standard/)
12. [ ] Compiler warning and error levels — [clang docs](https://clang.llvm.org/docs/DiagnosticsReference.html) · [learncpp](https://www.learncpp.com/cpp-tutorial/configuring-your-compiler-warning-and-error-levels/)
13. [ ] Build configurations — [clang docs](https://clang.llvm.org/docs/CommandGuide/clang.html) · [learncpp](https://www.learncpp.com/cpp-tutorial/configuring-your-compiler-build-configurations/)
14. [ ] Compiler extensions — [clang docs](https://clang.llvm.org/docs/LanguageExtensions.html) · [learncpp](https://www.learncpp.com/cpp-tutorial/configuring-your-compiler-compiler-extensions/)

### Clang and LLVM

15. [ ] The clang driver and command line — [clang docs](https://clang.llvm.org/docs/CommandGuide/clang.html) · [hacking C++](https://hackingcpp.com/cpp/tools/compilers)
16. [ ] Clang language extensions — [clang docs](https://clang.llvm.org/docs/LanguageExtensions.html) · [hacking C++](https://hackingcpp.com/cpp/tools/compilers)
17. [ ] Clang diagnostics — [clang docs](https://clang.llvm.org/docs/DiagnosticsReference.html) · [hacking C++](https://hackingcpp.com/cpp/diagnostics)
18. [ ] Attributes in clang — [clang docs](https://clang.llvm.org/docs/AttributeReference.html) · [hacking C++](https://hackingcpp.com/cpp/lang/attributes)
19. [ ] Address sanitizer — [clang docs](https://clang.llvm.org/docs/AddressSanitizer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/asan)
20. [ ] Undefined behaviour sanitizer — [clang docs](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/ubsan)
21. [ ] Thread sanitizer — [clang docs](https://clang.llvm.org/docs/ThreadSanitizer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/analyzers)
22. [ ] Memory sanitizer — [clang docs](https://clang.llvm.org/docs/MemorySanitizer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/analyzers)
23. [ ] Leak sanitizer — [clang docs](https://clang.llvm.org/docs/LeakSanitizer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/analyzers)
24. [ ] clang-format — [clang docs](https://clang.llvm.org/docs/ClangFormat.html) · [hacking C++](https://hackingcpp.com/cpp/tools/formatters)
25. [ ] clang-format style options — [clang docs](https://clang.llvm.org/docs/ClangFormatStyleOptions.html) · [hacking C++](https://hackingcpp.com/cpp/tools/formatters)
26. [ ] clang-tidy — [clang-tidy docs](https://clang.llvm.org/extra/clang-tidy/) · [hacking C++](https://hackingcpp.com/cpp/tools/analyzers)
27. [ ] The clang static analyzer — [clang docs](https://clang.llvm.org/docs/ClangStaticAnalyzer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/analyzers)
28. [ ] LibTooling and clang tools — [clang docs](https://clang.llvm.org/docs/LibTooling.html) · [hacking C++](https://hackingcpp.com/cpp/tools/ecosystem)
29. [ ] The clang AST — [clang docs](https://clang.llvm.org/docs/IntroductionToTheClangAST.html) · [hacking C++](https://hackingcpp.com/cpp/tools/ecosystem)
30. [ ] AST matchers — [clang docs](https://clang.llvm.org/docs/LibASTMatchers.html) · [hacking C++](https://hackingcpp.com/cpp/tools/ecosystem)
31. [ ] Precompiled headers and modules in clang — [clang docs](https://clang.llvm.org/docs/StandardCPlusPlusModules.html) · [hacking C++](https://hackingcpp.com/cpp/tools/compilers)
32. [ ] Cross compilation — [clang docs](https://clang.llvm.org/docs/CrossCompilation.html) · [hacking C++](https://hackingcpp.com/cpp/tools/compilers)
33. [ ] Link time optimisation — [clang docs](https://clang.llvm.org/docs/ThinLTO.html) · [hacking C++](https://hackingcpp.com/cpp/tools/compilers)
34. [ ] Profile guided optimisation — [clang docs](https://clang.llvm.org/docs/UsersManual.html) · [hacking C++](https://hackingcpp.com/cpp/tools/profilers)
35. [ ] Sanitizer coverage — [clang docs](https://clang.llvm.org/docs/SanitizerCoverage.html) · [hacking C++](https://hackingcpp.com/cpp/tools/analyzers)
36. [ ] Source based code coverage — [clang docs](https://clang.llvm.org/docs/SourceBasedCodeCoverage.html) · [learncpp](https://www.learncpp.com/cpp-tutorial/code-coverage/)
37. [ ] Hardening and control flow integrity — [clang docs](https://clang.llvm.org/docs/ControlFlowIntegrity.html) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
38. [ ] Clang optimisation reports — [clang docs](https://clang.llvm.org/docs/UsersManual.html) · [hacking C++](https://hackingcpp.com/cpp/tools/profilers)

### CMake

39. [ ] What CMake is and how it runs — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake.1.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Getting%20Started%20with%20CMake.html)
40. [ ] The CMake language — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-language.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/CMake%20Language%20Fundamentals.html)
41. [ ] Your first CMakeLists — [CMake docs](https://cmake.org/cmake/help/latest/command/cmake_minimum_required.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Getting%20Started%20with%20CMake.html)
42. [ ] project() — [CMake docs](https://cmake.org/cmake/help/latest/command/project.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Getting%20Started%20with%20CMake.html)
43. [ ] add_executable — [CMake docs](https://cmake.org/cmake/help/latest/command/add_executable.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Getting%20Started%20with%20CMake.html)
44. [ ] add_library — [CMake docs](https://cmake.org/cmake/help/latest/command/add_library.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Library%20Concepts.html)
45. [ ] Targets and the buildsystem — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Target%20Commands.html)
46. [ ] target_link_libraries — [CMake docs](https://cmake.org/cmake/help/latest/command/target_link_libraries.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Target%20Commands.html)
47. [ ] target_include_directories — [CMake docs](https://cmake.org/cmake/help/latest/command/target_include_directories.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Target%20Commands.html)
48. [ ] target_compile_options — [CMake docs](https://cmake.org/cmake/help/latest/command/target_compile_options.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Target%20Commands.html)
49. [ ] target_compile_definitions — [CMake docs](https://cmake.org/cmake/help/latest/command/target_compile_definitions.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Target%20Commands.html)
50. [ ] PUBLIC, PRIVATE and INTERFACE — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Library%20Concepts.html)
51. [ ] Properties — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-properties.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Target%20Commands.html)
52. [ ] Variables and the cache — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-variables.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Configuration%20and%20Cache%20Variables.html)
53. [ ] option() and configuration — [CMake docs](https://cmake.org/cmake/help/latest/command/option.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Configuration%20and%20Cache%20Variables.html)
54. [ ] configure_file — [CMake docs](https://cmake.org/cmake/help/latest/command/configure_file.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Configuration%20and%20Cache%20Variables.html)
55. [ ] Generator expressions — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Target%20Commands.html)
56. [ ] Generators — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Getting%20Started%20with%20CMake.html)
57. [ ] find_package — [CMake docs](https://cmake.org/cmake/help/latest/command/find_package.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Finding%20Dependencies.html)
58. [ ] Using dependencies — [CMake docs](https://cmake.org/cmake/help/latest/guide/using-dependencies/index.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Finding%20Dependencies.html)
59. [ ] FetchContent — [CMake docs](https://cmake.org/cmake/help/latest/module/FetchContent.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Finding%20Dependencies.html)
60. [ ] ExternalProject — [CMake docs](https://cmake.org/cmake/help/latest/module/ExternalProject.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Finding%20Dependencies.html)
61. [ ] Compile features and standards — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-compile-features.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/CMake%20Language%20Fundamentals.html)
62. [ ] Toolchain files — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20System%20Introspection.html)
63. [ ] System introspection — [CMake docs](https://cmake.org/cmake/help/latest/module/CheckCXXSourceCompiles.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20System%20Introspection.html)
64. [ ] Custom commands and generated files — [CMake docs](https://cmake.org/cmake/help/latest/command/add_custom_command.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Custom%20Commands%20and%20Generated%20Files.html)
65. [ ] install() — [CMake docs](https://cmake.org/cmake/help/latest/command/install.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Installation%20Commands%20and%20Concepts.html)
66. [ ] Importing and exporting targets — [CMake docs](https://cmake.org/cmake/help/latest/guide/importing-exporting/index.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Installation%20Commands%20and%20Concepts.html)
67. [ ] CPack — [CMake docs](https://cmake.org/cmake/help/latest/manual/cpack.1.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Installation%20Commands%20and%20Concepts.html)
68. [ ] CTest and testing — [CMake docs](https://cmake.org/cmake/help/latest/manual/ctest.1.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Testing%20and%20CTest.html)
69. [ ] enable_testing and add_test — [CMake docs](https://cmake.org/cmake/help/latest/command/add_test.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Testing%20and%20CTest.html)
70. [ ] CMake presets — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Getting%20Started%20with%20CMake.html)
71. [ ] C++ modules in CMake — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-cxxmodules.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Miscellaneous%20Features.html)
72. [ ] IDE integration — [CMake docs](https://cmake.org/cmake/help/latest/guide/ide-integration/index.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Getting%20Started%20with%20CMake.html)
73. [ ] Sanitizers and tooling from CMake — [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_FLAGS.html) · [hacking C++](https://hackingcpp.com/cpp/tools/build_systems)

### Language core

74. [ ] Statements and program structure — [cppreference](https://en.cppreference.com/cpp/language/statements) · [learncpp](https://www.learncpp.com/cpp-tutorial/statements-and-the-structure-of-a-program/)
75. [ ] Comments — [cppreference](https://en.cppreference.com/cpp/comment) · [learncpp](https://www.learncpp.com/cpp-tutorial/comments/)
76. [ ] Objects and variables — [cppreference](https://en.cppreference.com/cpp/language/objects) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-objects-and-variables/)
77. [ ] Variable assignment and initialisation — [cppreference](https://en.cppreference.com/cpp/language/initialization) · [learncpp](https://www.learncpp.com/cpp-tutorial/variable-assignment-and-initialization/)
78. [ ] Fundamental types — [cppreference](https://en.cppreference.com/cpp/language/types) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-fundamental-data-types/)
79. [ ] Signed integers — [cppreference](https://en.cppreference.com/cpp/language/types) · [learncpp](https://www.learncpp.com/cpp-tutorial/signed-integers/)
80. [ ] Unsigned integers — [cppreference](https://en.cppreference.com/cpp/language/types) · [learncpp](https://www.learncpp.com/cpp-tutorial/unsigned-integers-and-why-to-avoid-them/)
81. [ ] Fixed width integers and size_t — [cppreference](https://en.cppreference.com/cpp/types/integer) · [learncpp](https://www.learncpp.com/cpp-tutorial/fixed-width-integers-and-size-t/)
82. [ ] Floating point numbers — [cppreference](https://en.cppreference.com/cpp/language/types) · [learncpp](https://www.learncpp.com/cpp-tutorial/floating-point-numbers/)
83. [ ] Characters — [cppreference](https://en.cppreference.com/cpp/language/character_literal) · [learncpp](https://www.learncpp.com/cpp-tutorial/chars/)
84. [ ] Boolean values — [cppreference](https://en.cppreference.com/cpp/language/bool_literal) · [learncpp](https://www.learncpp.com/cpp-tutorial/boolean-values/)
85. [ ] Literals — [cppreference](https://en.cppreference.com/cpp/language/expressions) · [learncpp](https://www.learncpp.com/cpp-tutorial/literals/)
86. [ ] Operator precedence and associativity — [cppreference](https://en.cppreference.com/cpp/language/operator_precedence) · [learncpp](https://www.learncpp.com/cpp-tutorial/operator-precedence-and-associativity/)
87. [ ] Arithmetic operators — [cppreference](https://en.cppreference.com/cpp/language/operator_arithmetic) · [learncpp](https://www.learncpp.com/cpp-tutorial/arithmetic-operators/)
88. [ ] Increment and decrement — [cppreference](https://en.cppreference.com/cpp/language/operator_incdec) · [learncpp](https://www.learncpp.com/cpp-tutorial/increment-decrement-operators-and-side-effects/)
89. [ ] Logical operators — [cppreference](https://en.cppreference.com/cpp/language/operator_logical) · [learncpp](https://www.learncpp.com/cpp-tutorial/logical-operators/)
90. [ ] Relational operators — [cppreference](https://en.cppreference.com/cpp/language/operator_comparison) · [learncpp](https://www.learncpp.com/cpp-tutorial/relational-operators-and-floating-point-comparisons/)
91. [ ] The conditional operator — [cppreference](https://en.cppreference.com/cpp/language/operator_other) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-conditional-operator/)
92. [ ] Bitwise operators — [cppreference](https://en.cppreference.com/cpp/language/operator_arithmetic) · [learncpp](https://www.learncpp.com/cpp-tutorial/bitwise-operators/)
93. [ ] Bit manipulation and bit masks — [cppreference](https://en.cppreference.com/cpp/header/bit) · [learncpp](https://www.learncpp.com/cpp-tutorial/bit-manipulation-with-bitwise-operators-and-bit-masks/)
94. [ ] if statements — [cppreference](https://en.cppreference.com/cpp/language/if) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-if-statements/)
95. [ ] switch statements — [cppreference](https://en.cppreference.com/cpp/language/switch) · [learncpp](https://www.learncpp.com/cpp-tutorial/switch-statement-basics/)
96. [ ] switch fallthrough and scoping — [cppreference](https://en.cppreference.com/cpp/language/attributes/fallthrough) · [learncpp](https://www.learncpp.com/cpp-tutorial/switch-fallthrough-and-scoping/)
97. [ ] while and do while — [cppreference](https://en.cppreference.com/cpp/language/while) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-loops-and-while-statements/)
98. [ ] for statements — [cppreference](https://en.cppreference.com/cpp/language/for) · [learncpp](https://www.learncpp.com/cpp-tutorial/for-statements/)
99. [ ] break and continue — [cppreference](https://en.cppreference.com/cpp/language/break) · [learncpp](https://www.learncpp.com/cpp-tutorial/break-and-continue/)
100. [ ] goto — [cppreference](https://en.cppreference.com/cpp/language/goto) · [learncpp](https://www.learncpp.com/cpp-tutorial/goto-statements/)
101. [ ] Range based for loops — [cppreference](https://en.cppreference.com/cpp/language/range-for) · [learncpp](https://www.learncpp.com/cpp-tutorial/range-based-for-loops-for-each/)
102. [ ] Halts and early exit — [cppreference](https://en.cppreference.com/cpp/utility/program/exit) · [learncpp](https://www.learncpp.com/cpp-tutorial/halts-exiting-your-program-early/)
103. [ ] Functions — [cppreference](https://en.cppreference.com/cpp/language/functions) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-functions/)
104. [ ] Function parameters and arguments — [cppreference](https://en.cppreference.com/cpp/language/function) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-function-parameters-and-arguments/)
105. [ ] Return values — [cppreference](https://en.cppreference.com/cpp/language/return) · [learncpp](https://www.learncpp.com/cpp-tutorial/function-return-values-value-returning-functions/)
106. [ ] void functions — [cppreference](https://en.cppreference.com/cpp/language/types) · [learncpp](https://www.learncpp.com/cpp-tutorial/void-functions-non-value-returning-functions/)
107. [ ] Default arguments — [cppreference](https://en.cppreference.com/cpp/language/default_arguments) · [learncpp](https://www.learncpp.com/cpp-tutorial/default-arguments/)
108. [ ] Function overloading — [cppreference](https://en.cppreference.com/cpp/language/overload_resolution) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-function-overloading/)
109. [ ] Overload resolution — [cppreference](https://en.cppreference.com/cpp/language/overload_resolution) · [learncpp](https://www.learncpp.com/cpp-tutorial/function-overload-resolution-and-ambiguous-matches/)
110. [ ] Deleted functions — [cppreference](https://en.cppreference.com/cpp/language/function) · [learncpp](https://www.learncpp.com/cpp-tutorial/deleting-functions/)
111. [ ] Function pointers — [cppreference](https://en.cppreference.com/cpp/language/pointer) · [learncpp](https://www.learncpp.com/cpp-tutorial/function-pointers/)
112. [ ] Recursion — [cppreference](https://en.cppreference.com/cpp/language/functions) · [learncpp](https://www.learncpp.com/cpp-tutorial/recursion/)
113. [ ] Command line arguments — [cppreference](https://en.cppreference.com/cpp/language/main_function) · [learncpp](https://www.learncpp.com/cpp-tutorial/command-line-arguments/)
114. [ ] Ellipsis and why to avoid them — [cppreference](https://en.cppreference.com/cpp/language/variadic_arguments) · [learncpp](https://www.learncpp.com/cpp-tutorial/ellipsis-and-why-to-avoid-them/)
115. [ ] Local scope — [cppreference](https://en.cppreference.com/cpp/language/scope) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-local-scope/)
116. [ ] Global variables — [cppreference](https://en.cppreference.com/cpp/language/storage_duration) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-global-variables/)
117. [ ] Static local variables — [cppreference](https://en.cppreference.com/cpp/language/storage_duration) · [learncpp](https://www.learncpp.com/cpp-tutorial/static-local-variables/)
118. [ ] Scope, duration and linkage — [cppreference](https://en.cppreference.com/cpp/language/storage_duration) · [learncpp](https://www.learncpp.com/cpp-tutorial/scope-duration-and-linkage-summary/)
119. [ ] Namespaces — [cppreference](https://en.cppreference.com/cpp/language/namespace) · [hacking C++](https://hackingcpp.com/cpp/lang/namespaces)
120. [ ] Using declarations and directives — [cppreference](https://en.cppreference.com/cpp/language/namespace) · [learncpp](https://www.learncpp.com/cpp-tutorial/using-declarations-and-using-directives/)
121. [ ] Unnamed and inline namespaces — [cppreference](https://en.cppreference.com/cpp/language/namespace) · [learncpp](https://www.learncpp.com/cpp-tutorial/unnamed-and-inline-namespaces/)
122. [ ] Argument dependent lookup — [cppreference](https://en.cppreference.com/cpp/language/adl) · [hacking C++](https://hackingcpp.com/cpp/lang/adl)
123. [ ] Constant variables — [cppreference](https://en.cppreference.com/cpp/language/cv) · [learncpp](https://www.learncpp.com/cpp-tutorial/constant-variables-named-constants/)
124. [ ] constexpr variables — [cppreference](https://en.cppreference.com/cpp/language/constexpr) · [learncpp](https://www.learncpp.com/cpp-tutorial/constexpr-variables/)
125. [ ] Constant expressions — [cppreference](https://en.cppreference.com/cpp/language/constant_expression) · [learncpp](https://www.learncpp.com/cpp-tutorial/constant-expressions/)
126. [ ] constexpr functions — [cppreference](https://en.cppreference.com/cpp/language/constexpr) · [learncpp](https://www.learncpp.com/cpp-tutorial/constexpr-functions/)
127. [ ] consteval and immediate functions — [cppreference](https://en.cppreference.com/cpp/language/consteval) · [learncpp](https://www.learncpp.com/cpp-tutorial/constexpr-functions-part-3-and-consteval/)
128. [ ] constexpr if — [cppreference](https://en.cppreference.com/cpp/language/if) · [learncpp](https://www.learncpp.com/cpp-tutorial/constexpr-if-statements/)
129. [ ] Type aliases and typedef — [cppreference](https://en.cppreference.com/cpp/language/type_alias) · [learncpp](https://www.learncpp.com/cpp-tutorial/typedefs-and-type-aliases/)
130. [ ] Type deduction with auto — [cppreference](https://en.cppreference.com/cpp/language/auto) · [learncpp](https://www.learncpp.com/cpp-tutorial/type-deduction-for-objects-using-the-auto-keyword/)
131. [ ] Type deduction for functions — [cppreference](https://en.cppreference.com/cpp/language/function) · [learncpp](https://www.learncpp.com/cpp-tutorial/type-deduction-for-functions/)
132. [ ] Implicit conversions — [cppreference](https://en.cppreference.com/cpp/language/implicit_conversion) · [learncpp](https://www.learncpp.com/cpp-tutorial/implicit-type-conversion/)
133. [ ] Arithmetic conversions — [cppreference](https://en.cppreference.com/cpp/language/usual_arithmetic_conversions) · [learncpp](https://www.learncpp.com/cpp-tutorial/arithmetic-conversions/)
134. [ ] Narrowing conversions — [cppreference](https://en.cppreference.com/cpp/language/list_initialization) · [learncpp](https://www.learncpp.com/cpp-tutorial/narrowing-conversions-list-initialization-and-constexpr-initializers/)
135. [ ] Explicit casts and static_cast — [cppreference](https://en.cppreference.com/cpp/language/static_cast) · [learncpp](https://www.learncpp.com/cpp-tutorial/explicit-type-conversion-casting-and-static-cast/)
136. [ ] The cast operators — [cppreference](https://en.cppreference.com/cpp/language/explicit_cast) · [hacking C++](https://hackingcpp.com/cpp/lang/type_casts)
137. [ ] Undefined behaviour — [cppreference](https://en.cppreference.com/cpp/language/ub) · [learncpp](https://www.learncpp.com/cpp-tutorial/uninitialized-variables-and-undefined-behavior/)
138. [ ] The as-if rule — [cppreference](https://en.cppreference.com/cpp/language/as_if) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-as-if-rule-and-compile-time-optimization/)
139. [ ] Attributes — [cppreference](https://en.cppreference.com/cpp/language/attributes) · [hacking C++](https://hackingcpp.com/cpp/lang/attributes)
140. [ ] Structured bindings — [cppreference](https://en.cppreference.com/cpp/language/structured_binding) · [hacking C++](https://hackingcpp.com/cpp/lang/aggregates)

### Memory

141. [ ] Memory basics — [cppreference](https://en.cppreference.com/cpp/language/memory_model) · [hacking C++](https://hackingcpp.com/cpp/lang/memory_basics)
142. [ ] Pointers — [cppreference](https://en.cppreference.com/cpp/language/pointer) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-pointers/)
143. [ ] Null pointers — [cppreference](https://en.cppreference.com/cpp/types/NULL) · [learncpp](https://www.learncpp.com/cpp-tutorial/null-pointers/)
144. [ ] Pointers and const — [cppreference](https://en.cppreference.com/cpp/language/pointer) · [learncpp](https://www.learncpp.com/cpp-tutorial/pointers-and-const/)
145. [ ] Pointer arithmetic — [cppreference](https://en.cppreference.com/cpp/language/operator_arithmetic) · [hacking C++](https://hackingcpp.com/cpp/lang/pointer_arithmetic)
146. [ ] Pointers to pointers — [cppreference](https://en.cppreference.com/cpp/language/pointer) · [learncpp](https://www.learncpp.com/cpp-tutorial/pointers-to-pointers/)
147. [ ] void pointers — [cppreference](https://en.cppreference.com/cpp/language/pointer) · [learncpp](https://www.learncpp.com/cpp-tutorial/void-pointers/)
148. [ ] Lvalue references — [cppreference](https://en.cppreference.com/cpp/language/reference) · [learncpp](https://www.learncpp.com/cpp-tutorial/lvalue-references/)
149. [ ] References to const — [cppreference](https://en.cppreference.com/cpp/language/reference) · [learncpp](https://www.learncpp.com/cpp-tutorial/lvalue-references-to-const/)
150. [ ] Pass by reference — [cppreference](https://en.cppreference.com/cpp/language/reference) · [learncpp](https://www.learncpp.com/cpp-tutorial/pass-by-lvalue-reference/)
151. [ ] Pass by address — [cppreference](https://en.cppreference.com/cpp/language/pointer) · [learncpp](https://www.learncpp.com/cpp-tutorial/pass-by-address/)
152. [ ] Return by reference — [cppreference](https://en.cppreference.com/cpp/language/return) · [learncpp](https://www.learncpp.com/cpp-tutorial/return-by-reference-and-return-by-address/)
153. [ ] The stack and the heap — [cppreference](https://en.cppreference.com/cpp/language/storage_duration) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-stack-and-the-heap/)
154. [ ] new and delete — [cppreference](https://en.cppreference.com/cpp/language/new) · [learncpp](https://www.learncpp.com/cpp-tutorial/dynamic-memory-allocation-with-new-and-delete/)
155. [ ] Dynamically allocating arrays — [cppreference](https://en.cppreference.com/cpp/language/new) · [learncpp](https://www.learncpp.com/cpp-tutorial/dynamically-allocating-arrays/)
156. [ ] Manual memory management — [cppreference](https://en.cppreference.com/cpp/memory) · [hacking C++](https://hackingcpp.com/cpp/lang/manual_memory_management)
157. [ ] RAII — [cppreference](https://en.cppreference.com/cpp/language/raii) · [hacking C++](https://hackingcpp.com/cpp/lang/special_class_members)
158. [ ] Smart pointers — [cppreference](https://en.cppreference.com/cpp/memory) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-smart-pointers-move-semantics/)
159. [ ] unique_ptr — [cppreference](https://en.cppreference.com/cpp/memory/unique_ptr) · [hacking C++](https://hackingcpp.com/cpp/std/unique_ownership)
160. [ ] shared_ptr — [cppreference](https://en.cppreference.com/cpp/memory/shared_ptr) · [hacking C++](https://hackingcpp.com/cpp/std/shared_ownership)
161. [ ] weak_ptr — [cppreference](https://en.cppreference.com/cpp/memory/weak_ptr) · [hacking C++](https://hackingcpp.com/cpp/std/shared_ownership)
162. [ ] Allocators — [cppreference](https://en.cppreference.com/cpp/memory/allocator) · [hacking C++](https://hackingcpp.com/cpp/design/allocators)
163. [ ] Object sizes and sizeof — [cppreference](https://en.cppreference.com/cpp/language/sizeof) · [learncpp](https://www.learncpp.com/cpp-tutorial/object-sizes-and-the-sizeof-operator/)
164. [ ] Alignment — [cppreference](https://en.cppreference.com/cpp/language/alignof) · [hacking C++](https://hackingcpp.com/cpp/lang/memory_basics)
165. [ ] Object lifetime — [cppreference](https://en.cppreference.com/cpp/language/lifetime) · [hacking C++](https://hackingcpp.com/cpp/lang/memory_basics)

### Classes and object orientation

166. [ ] Structs and members — [cppreference](https://en.cppreference.com/cpp/language/classes) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-structs-members-and-member-selection/)
167. [ ] Aggregate initialisation — [cppreference](https://en.cppreference.com/cpp/language/aggregate_initialization) · [learncpp](https://www.learncpp.com/cpp-tutorial/struct-aggregate-initialization/)
168. [ ] Classes — [cppreference](https://en.cppreference.com/cpp/language/classes) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-classes/)
169. [ ] Member functions — [cppreference](https://en.cppreference.com/cpp/language/member_functions) · [learncpp](https://www.learncpp.com/cpp-tutorial/member-functions/)
170. [ ] Access specifiers — [cppreference](https://en.cppreference.com/cpp/language/access) · [learncpp](https://www.learncpp.com/cpp-tutorial/public-and-private-members-and-access-specifiers/)
171. [ ] Encapsulation and data hiding — [cppreference](https://en.cppreference.com/cpp/language/access) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-benefits-of-data-hiding-encapsulation/)
172. [ ] Access functions — [cppreference](https://en.cppreference.com/cpp/language/member_functions) · [learncpp](https://www.learncpp.com/cpp-tutorial/access-functions/)
173. [ ] The this pointer — [cppreference](https://en.cppreference.com/cpp/language/this) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-hidden-this-pointer-and-member-function-chaining/)
174. [ ] Constructors — [cppreference](https://en.cppreference.com/cpp/language/constructor) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-constructors/)
175. [ ] Member initialiser lists — [cppreference](https://en.cppreference.com/cpp/language/constructor) · [learncpp](https://www.learncpp.com/cpp-tutorial/constructor-member-initializer-lists/)
176. [ ] Default constructors — [cppreference](https://en.cppreference.com/cpp/language/default_constructor) · [learncpp](https://www.learncpp.com/cpp-tutorial/default-constructors-and-default-arguments/)
177. [ ] Delegating constructors — [cppreference](https://en.cppreference.com/cpp/language/constructor) · [learncpp](https://www.learncpp.com/cpp-tutorial/delegating-constructors/)
178. [ ] Converting constructors and explicit — [cppreference](https://en.cppreference.com/cpp/language/converting_constructor) · [learncpp](https://www.learncpp.com/cpp-tutorial/converting-constructors-and-the-explicit-keyword/)
179. [ ] Copy constructor — [cppreference](https://en.cppreference.com/cpp/language/copy_constructor) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-the-copy-constructor/)
180. [ ] Copy assignment — [cppreference](https://en.cppreference.com/cpp/language/copy_assignment) · [learncpp](https://www.learncpp.com/cpp-tutorial/overloading-the-assignment-operator/)
181. [ ] Destructors — [cppreference](https://en.cppreference.com/cpp/language/destructor) · [hacking C++](https://hackingcpp.com/cpp/lang/destructors)
182. [ ] Special member functions — [cppreference](https://en.cppreference.com/cpp/language/member_functions) · [hacking C++](https://hackingcpp.com/cpp/lang/special_class_members)
183. [ ] Shallow and deep copying — [cppreference](https://en.cppreference.com/cpp/language/copy_constructor) · [learncpp](https://www.learncpp.com/cpp-tutorial/shallow-vs-deep-copying/)
184. [ ] const objects and const member functions — [cppreference](https://en.cppreference.com/cpp/language/cv) · [learncpp](https://www.learncpp.com/cpp-tutorial/const-class-objects-and-const-member-functions/)
185. [ ] Static member variables — [cppreference](https://en.cppreference.com/cpp/language/static) · [learncpp](https://www.learncpp.com/cpp-tutorial/static-member-variables/)
186. [ ] Static member functions — [cppreference](https://en.cppreference.com/cpp/language/static) · [learncpp](https://www.learncpp.com/cpp-tutorial/static-member-functions/)
187. [ ] Friend functions and classes — [cppreference](https://en.cppreference.com/cpp/language/friend) · [hacking C++](https://hackingcpp.com/cpp/lang/friends)
188. [ ] Nested types — [cppreference](https://en.cppreference.com/cpp/language/nested_types) · [learncpp](https://www.learncpp.com/cpp-tutorial/nested-types-member-types/)
189. [ ] Temporary objects — [cppreference](https://en.cppreference.com/cpp/language/lifetime) · [learncpp](https://www.learncpp.com/cpp-tutorial/temporary-class-objects/)
190. [ ] Copy elision — [cppreference](https://en.cppreference.com/cpp/language/copy_elision) · [learncpp](https://www.learncpp.com/cpp-tutorial/class-initialization-and-copy-elision/)
191. [ ] Operator overloading — [cppreference](https://en.cppreference.com/cpp/language/operators) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-operator-overloading/)
192. [ ] Overloading the subscript operator — [cppreference](https://en.cppreference.com/cpp/language/operators) · [learncpp](https://www.learncpp.com/cpp-tutorial/overloading-the-subscript-operator/)
193. [ ] Overloading the call operator — [cppreference](https://en.cppreference.com/cpp/language/operators) · [learncpp](https://www.learncpp.com/cpp-tutorial/overloading-the-parenthesis-operator/)
194. [ ] Overloading the io operators — [cppreference](https://en.cppreference.com/cpp/language/operators) · [learncpp](https://www.learncpp.com/cpp-tutorial/overloading-the-io-operators/)
195. [ ] Overloading typecasts — [cppreference](https://en.cppreference.com/cpp/language/cast_operator) · [learncpp](https://www.learncpp.com/cpp-tutorial/overloading-typecasts/)
196. [ ] The spaceship operator — [cppreference](https://en.cppreference.com/cpp/language/operator_comparison) · [hacking C++](https://hackingcpp.com/cpp/lang/comparisons)
197. [ ] Inheritance — [cppreference](https://en.cppreference.com/cpp/language/derived_class) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-inheritance/)
198. [ ] Inheritance and access specifiers — [cppreference](https://en.cppreference.com/cpp/language/access) · [learncpp](https://www.learncpp.com/cpp-tutorial/inheritance-and-access-specifiers/)
199. [ ] Order of construction — [cppreference](https://en.cppreference.com/cpp/language/constructor) · [learncpp](https://www.learncpp.com/cpp-tutorial/order-of-construction-of-derived-classes/)
200. [ ] Calling inherited functions and overriding — [cppreference](https://en.cppreference.com/cpp/language/virtual) · [learncpp](https://www.learncpp.com/cpp-tutorial/calling-inherited-functions-and-overriding-behavior/)
201. [ ] Hiding inherited functionality — [cppreference](https://en.cppreference.com/cpp/language/using_declaration) · [learncpp](https://www.learncpp.com/cpp-tutorial/hiding-inherited-functionality/)
202. [ ] Multiple inheritance — [cppreference](https://en.cppreference.com/cpp/language/derived_class) · [learncpp](https://www.learncpp.com/cpp-tutorial/multiple-inheritance/)
203. [ ] Virtual base classes — [cppreference](https://en.cppreference.com/cpp/language/derived_class) · [learncpp](https://www.learncpp.com/cpp-tutorial/virtual-base-classes/)
204. [ ] Virtual functions — [cppreference](https://en.cppreference.com/cpp/language/virtual) · [learncpp](https://www.learncpp.com/cpp-tutorial/virtual-functions/)
205. [ ] override and final — [cppreference](https://en.cppreference.com/cpp/language/override) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-override-and-final-specifiers-and-covariant-return-types/)
206. [ ] Virtual destructors — [cppreference](https://en.cppreference.com/cpp/language/destructor) · [learncpp](https://www.learncpp.com/cpp-tutorial/virtual-destructors-virtual-assignment-and-overriding-virtualization/)
207. [ ] The virtual table — [cppreference](https://en.cppreference.com/cpp/language/virtual) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-virtual-table/)
208. [ ] Early and late binding — [cppreference](https://en.cppreference.com/cpp/language/virtual) · [learncpp](https://www.learncpp.com/cpp-tutorial/early-binding-and-late-binding/)
209. [ ] Abstract classes and interfaces — [cppreference](https://en.cppreference.com/cpp/language/abstract_class) · [learncpp](https://www.learncpp.com/cpp-tutorial/pure-virtual-functions-abstract-base-classes-and-interface-classes/)
210. [ ] Object slicing — [cppreference](https://en.cppreference.com/cpp/language/derived_class) · [learncpp](https://www.learncpp.com/cpp-tutorial/object-slicing/)
211. [ ] dynamic_cast and run time type information — [cppreference](https://en.cppreference.com/cpp/language/dynamic_cast) · [learncpp](https://www.learncpp.com/cpp-tutorial/dynamic-casting/)
212. [ ] typeid — [cppreference](https://en.cppreference.com/cpp/language/typeid) · [hacking C++](https://hackingcpp.com/cpp/lang/object_oriented_programming)
213. [ ] Composition — [cppreference](https://en.cppreference.com/cpp/language/classes) · [learncpp](https://www.learncpp.com/cpp-tutorial/composition/)
214. [ ] Aggregation — [cppreference](https://en.cppreference.com/cpp/language/classes) · [learncpp](https://www.learncpp.com/cpp-tutorial/aggregation/)
215. [ ] Association and dependencies — [cppreference](https://en.cppreference.com/cpp/language/classes) · [learncpp](https://www.learncpp.com/cpp-tutorial/association/)
216. [ ] Value and reference semantics — [cppreference](https://en.cppreference.com/cpp/language/reference) · [hacking C++](https://hackingcpp.com/cs/value_vs_reference_semantics)
217. [ ] The pimpl idiom — [cppreference](https://en.cppreference.com/cpp/language/classes) · [hacking C++](https://hackingcpp.com/cpp/design/pimpl)

### Move semantics

218. [ ] Value categories — [cppreference](https://en.cppreference.com/cpp/language/value_category) · [learncpp](https://www.learncpp.com/cpp-tutorial/value-categories-lvalues-and-rvalues/)
219. [ ] Rvalue references — [cppreference](https://en.cppreference.com/cpp/language/reference) · [learncpp](https://www.learncpp.com/cpp-tutorial/rvalue-references/)
220. [ ] Move constructors and move assignment — [cppreference](https://en.cppreference.com/cpp/language/move_constructor) · [hacking C++](https://hackingcpp.com/cpp/lang/move_semantics)
221. [ ] std::move — [cppreference](https://en.cppreference.com/cpp/utility/move) · [learncpp](https://www.learncpp.com/cpp-tutorial/stdmove/)
222. [ ] Perfect forwarding — [cppreference](https://en.cppreference.com/cpp/utility/forward) · [hacking C++](https://hackingcpp.com/cpp/lang/perfect_forwarding)
223. [ ] Reference qualifiers — [cppreference](https://en.cppreference.com/cpp/language/member_functions) · [learncpp](https://www.learncpp.com/cpp-tutorial/ref-qualifiers/)

### Templates and generic programming

224. [ ] Function templates — [cppreference](https://en.cppreference.com/cpp/language/function_template) · [learncpp](https://www.learncpp.com/cpp-tutorial/function-templates/)
225. [ ] Template instantiation — [cppreference](https://en.cppreference.com/cpp/language/function_template) · [learncpp](https://www.learncpp.com/cpp-tutorial/function-template-instantiation/)
226. [ ] Templates with multiple types — [cppreference](https://en.cppreference.com/cpp/language/function_template) · [learncpp](https://www.learncpp.com/cpp-tutorial/function-templates-with-multiple-template-types/)
227. [ ] Templates across multiple files — [cppreference](https://en.cppreference.com/cpp/language/function_template) · [learncpp](https://www.learncpp.com/cpp-tutorial/using-function-templates-in-multiple-files/)
228. [ ] Class templates — [cppreference](https://en.cppreference.com/cpp/language/class_template) · [learncpp](https://www.learncpp.com/cpp-tutorial/class-templates/)
229. [ ] Class template argument deduction — [cppreference](https://en.cppreference.com/cpp/language/class_template_argument_deduction) · [learncpp](https://www.learncpp.com/cpp-tutorial/class-template-argument-deduction-ctad-and-deduction-guides/)
230. [ ] Non type template parameters — [cppreference](https://en.cppreference.com/cpp/language/template_parameters) · [learncpp](https://www.learncpp.com/cpp-tutorial/non-type-template-parameters/)
231. [ ] Template specialisation — [cppreference](https://en.cppreference.com/cpp/language/template_specialization) · [learncpp](https://www.learncpp.com/cpp-tutorial/function-template-specialization/)
232. [ ] Partial specialisation — [cppreference](https://en.cppreference.com/cpp/language/partial_specialization) · [learncpp](https://www.learncpp.com/cpp-tutorial/partial-template-specialization/)
233. [ ] Alias templates — [cppreference](https://en.cppreference.com/cpp/language/type_alias) · [learncpp](https://www.learncpp.com/cpp-tutorial/alias-templates/)
234. [ ] Variadic templates and parameter packs — [cppreference](https://en.cppreference.com/cpp/language/pack) · [hacking C++](https://hackingcpp.com/cpp/lang/templates)
235. [ ] Fold expressions — [cppreference](https://en.cppreference.com/cpp/language/fold) · [hacking C++](https://hackingcpp.com/cpp/lang/templates)
236. [ ] Concepts — [cppreference](https://en.cppreference.com/cpp/language/constraints) · [hacking C++](https://hackingcpp.com/cpp/lang/concepts)
237. [ ] The standard concepts library — [cppreference](https://en.cppreference.com/cpp/concepts) · [hacking C++](https://hackingcpp.com/cpp/lang/concepts)
238. [ ] requires expressions — [cppreference](https://en.cppreference.com/cpp/language/requires) · [hacking C++](https://hackingcpp.com/cpp/lang/concepts)
239. [ ] Type traits — [cppreference](https://en.cppreference.com/cpp/types) · [hacking C++](https://hackingcpp.com/cpp/std/type_traits)
240. [ ] SFINAE — [cppreference](https://en.cppreference.com/cpp/language/sfinae) · [hacking C++](https://hackingcpp.com/cpp/lang/templates)
241. [ ] The curiously recurring template pattern — [cppreference](https://en.cppreference.com/cpp/language/crtp) · [hacking C++](https://hackingcpp.com/cpp/design/polymorphic_copying)
242. [ ] Template metaprogramming — [cppreference](https://en.cppreference.com/cpp/language/templates) · [hacking C++](https://hackingcpp.com/cpp/lang/templates)
243. [ ] Function objects — [cppreference](https://en.cppreference.com/cpp/utility/functional) · [hacking C++](https://hackingcpp.com/cpp/design/function_objects)
244. [ ] Lambdas — [cppreference](https://en.cppreference.com/cpp/language/lambda) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-lambdas-anonymous-functions/)
245. [ ] Lambda captures — [cppreference](https://en.cppreference.com/cpp/language/lambda) · [learncpp](https://www.learncpp.com/cpp-tutorial/lambda-captures/)
246. [ ] std::function — [cppreference](https://en.cppreference.com/cpp/utility/functional/function) · [hacking C++](https://hackingcpp.com/cpp/design/function_objects)

### Standard library

247. [ ] The standard library — [cppreference](https://en.cppreference.com/cpp/standard_library) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-standard-library/)
248. [ ] Containers overview — [cppreference](https://en.cppreference.com/cpp/container) · [hacking C++](https://hackingcpp.com/cpp/std/containers)
249. [ ] std::array — [cppreference](https://en.cppreference.com/cpp/container/array) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-stdarray/)
250. [ ] std::vector — [cppreference](https://en.cppreference.com/cpp/container/vector) · [hacking C++](https://hackingcpp.com/cpp/std/vector)
251. [ ] vector resizing and capacity — [cppreference](https://en.cppreference.com/cpp/container/vector) · [learncpp](https://www.learncpp.com/cpp-tutorial/stdvector-resizing-and-capacity/)
252. [ ] vector as a stack — [cppreference](https://en.cppreference.com/cpp/container/vector) · [learncpp](https://www.learncpp.com/cpp-tutorial/stdvector-and-stack-behavior/)
253. [ ] std::deque — [cppreference](https://en.cppreference.com/cpp/container/deque) · [hacking C++](https://hackingcpp.com/cpp/std/sequence_containers)
254. [ ] std::list and forward_list — [cppreference](https://en.cppreference.com/cpp/container/list) · [hacking C++](https://hackingcpp.com/cpp/std/sequence_containers)
255. [ ] std::map and multimap — [cppreference](https://en.cppreference.com/cpp/container/map) · [hacking C++](https://hackingcpp.com/cpp/std/associative_containers)
256. [ ] std::set and multiset — [cppreference](https://en.cppreference.com/cpp/container/set) · [hacking C++](https://hackingcpp.com/cpp/std/associative_containers)
257. [ ] Unordered containers and hashing — [cppreference](https://en.cppreference.com/cpp/container/unordered_map) · [hacking C++](https://hackingcpp.com/cpp/std/associative_containers)
258. [ ] std::stack, queue and priority_queue — [cppreference](https://en.cppreference.com/cpp/container/stack) · [hacking C++](https://hackingcpp.com/cpp/std/special_containers)
259. [ ] std::bitset — [cppreference](https://en.cppreference.com/cpp/utility/bitset) · [learncpp](https://www.learncpp.com/cpp-tutorial/bit-flags-and-bit-manipulation-via-stdbitset/)
260. [ ] Iterators — [cppreference](https://en.cppreference.com/cpp/iterator) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-iterators/)
261. [ ] Iterator categories — [cppreference](https://en.cppreference.com/cpp/iterator) · [hacking C++](https://hackingcpp.com/cpp/std/special_iterators)
262. [ ] Container traversal — [cppreference](https://en.cppreference.com/cpp/iterator) · [hacking C++](https://hackingcpp.com/cpp/std/container_traversal)
263. [ ] Algorithms — [cppreference](https://en.cppreference.com/cpp/algorithm) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-standard-library-algorithms/)
264. [ ] Sorting algorithms — [cppreference](https://en.cppreference.com/cpp/algorithm/sort) · [hacking C++](https://hackingcpp.com/cpp/std/algorithms/reordering)
265. [ ] Searching algorithms — [cppreference](https://en.cppreference.com/cpp/algorithm/find) · [hacking C++](https://hackingcpp.com/cpp/std/algorithms/finding)
266. [ ] Numeric algorithms — [cppreference](https://en.cppreference.com/cpp/numeric) · [hacking C++](https://hackingcpp.com/cpp/std/algorithms/numeric)
267. [ ] Heap algorithms — [cppreference](https://en.cppreference.com/cpp/algorithm/make_heap) · [hacking C++](https://hackingcpp.com/cpp/std/algorithms/heap_operations)
268. [ ] Ranges — [cppreference](https://en.cppreference.com/cpp/ranges) · [hacking C++](https://hackingcpp.com/cpp/std/range_views_intro)
269. [ ] Range views — [cppreference](https://en.cppreference.com/cpp/ranges) · [hacking C++](https://hackingcpp.com/cpp/std/range_views)
270. [ ] Range algorithms — [cppreference](https://en.cppreference.com/cpp/algorithm/ranges) · [hacking C++](https://hackingcpp.com/cpp/std/algorithms/range_overview)
271. [ ] std::span — [cppreference](https://en.cppreference.com/cpp/container/span) · [hacking C++](https://hackingcpp.com/cpp/std/span)
272. [ ] std::string — [cppreference](https://en.cppreference.com/cpp/string/basic_string) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-stdstring/)
273. [ ] string_view — [cppreference](https://en.cppreference.com/cpp/string/basic_string_view) · [hacking C++](https://hackingcpp.com/cpp/std/string_basics)
274. [ ] C style strings — [cppreference](https://en.cppreference.com/cpp/string/byte) · [learncpp](https://www.learncpp.com/cpp-tutorial/c-style-strings/)
275. [ ] std::optional — [cppreference](https://en.cppreference.com/cpp/utility/optional) · [learncpp](https://www.learncpp.com/cpp-tutorial/stdoptional/)
276. [ ] std::variant — [cppreference](https://en.cppreference.com/cpp/utility/variant) · [hacking C++](https://hackingcpp.com/cpp/lang/custom_type_basics)
277. [ ] std::any — [cppreference](https://en.cppreference.com/cpp/utility/any) · [hacking C++](https://hackingcpp.com/cpp/lang/custom_type_basics)
278. [ ] std::pair and std::tuple — [cppreference](https://en.cppreference.com/cpp/utility/pair) · [hacking C++](https://hackingcpp.com/cpp/lang/aggregates)
279. [ ] std::format — [cppreference](https://en.cppreference.com/cpp/utility/format) · [hacking C++](https://hackingcpp.com/cpp/libs/fmt)
280. [ ] Input and output streams — [cppreference](https://en.cppreference.com/cpp/io) · [learncpp](https://www.learncpp.com/cpp-tutorial/input-and-output-io-streams/)
281. [ ] Output with ostream — [cppreference](https://en.cppreference.com/cpp/io/basic_ostream) · [learncpp](https://www.learncpp.com/cpp-tutorial/output-with-ostream-and-ios/)
282. [ ] Input with istream — [cppreference](https://en.cppreference.com/cpp/io/basic_istream) · [learncpp](https://www.learncpp.com/cpp-tutorial/input-with-istream/)
283. [ ] Stream states and input validation — [cppreference](https://en.cppreference.com/cpp/io/basic_ios) · [learncpp](https://www.learncpp.com/cpp-tutorial/stream-states-and-input-validation/)
284. [ ] String streams — [cppreference](https://en.cppreference.com/cpp/io/basic_stringstream) · [learncpp](https://www.learncpp.com/cpp-tutorial/stream-classes-for-strings/)
285. [ ] File input and output — [cppreference](https://en.cppreference.com/cpp/io/basic_fstream) · [hacking C++](https://hackingcpp.com/cpp/std/file_streams)
286. [ ] Random file access — [cppreference](https://en.cppreference.com/cpp/io/basic_istream/seekg) · [learncpp](https://www.learncpp.com/cpp-tutorial/random-file-io/)
287. [ ] The filesystem library — [cppreference](https://en.cppreference.com/cpp/filesystem) · [hacking C++](https://hackingcpp.com/cpp/std/file_streams)
288. [ ] Random numbers — [cppreference](https://en.cppreference.com/cpp/numeric/random) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-random-number-generation/)
289. [ ] Mersenne twister — [cppreference](https://en.cppreference.com/cpp/numeric/random/mersenne_twister_engine) · [learncpp](https://www.learncpp.com/cpp-tutorial/generating-random-numbers-using-mersenne-twister/)
290. [ ] chrono and timing — [cppreference](https://en.cppreference.com/cpp/chrono) · [learncpp](https://www.learncpp.com/cpp-tutorial/timing-your-code/)
291. [ ] Numeric limits — [cppreference](https://en.cppreference.com/cpp/types/numeric_limits) · [hacking C++](https://hackingcpp.com/cpp/lang/fundamental_types)

### Error handling

292. [ ] Detecting and handling errors — [cppreference](https://en.cppreference.com/cpp/error) · [learncpp](https://www.learncpp.com/cpp-tutorial/detecting-and-handling-errors/)
293. [ ] The need for exceptions — [cppreference](https://en.cppreference.com/cpp/language/exceptions) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-need-for-exceptions/)
294. [ ] Basic exception handling — [cppreference](https://en.cppreference.com/cpp/language/try_catch) · [hacking C++](https://hackingcpp.com/cpp/lang/exceptions)
295. [ ] Exceptions, functions and stack unwinding — [cppreference](https://en.cppreference.com/cpp/language/throw) · [learncpp](https://www.learncpp.com/cpp-tutorial/exceptions-functions-and-stack-unwinding/)
296. [ ] Uncaught exceptions and catch all — [cppreference](https://en.cppreference.com/cpp/error/terminate) · [learncpp](https://www.learncpp.com/cpp-tutorial/uncaught-exceptions-catch-all-handlers/)
297. [ ] Exceptions, classes and inheritance — [cppreference](https://en.cppreference.com/cpp/error/exception) · [learncpp](https://www.learncpp.com/cpp-tutorial/exceptions-classes-and-inheritance/)
298. [ ] Rethrowing exceptions — [cppreference](https://en.cppreference.com/cpp/language/throw) · [learncpp](https://www.learncpp.com/cpp-tutorial/rethrowing-exceptions/)
299. [ ] Function try blocks — [cppreference](https://en.cppreference.com/cpp/language/function-try-block) · [learncpp](https://www.learncpp.com/cpp-tutorial/function-try-blocks/)
300. [ ] noexcept — [cppreference](https://en.cppreference.com/cpp/language/noexcept_spec) · [learncpp](https://www.learncpp.com/cpp-tutorial/exception-specifications-and-noexcept/)
301. [ ] Exception dangers and downsides — [cppreference](https://en.cppreference.com/cpp/language/exceptions) · [learncpp](https://www.learncpp.com/cpp-tutorial/exception-dangers-and-downsides/)
302. [ ] std::expected — [cppreference](https://en.cppreference.com/cpp/utility/expected) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
303. [ ] assert and static_assert — [cppreference](https://en.cppreference.com/cpp/error/assert) · [learncpp](https://www.learncpp.com/cpp-tutorial/basic-debugging-tactics/)
304. [ ] Error codes and system_error — [cppreference](https://en.cppreference.com/cpp/error/error_code) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)

### Concurrency

305. [ ] The memory model — [cppreference](https://en.cppreference.com/cpp/language/memory_model) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
306. [ ] std::thread — [cppreference](https://en.cppreference.com/cpp/thread/thread) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
307. [ ] jthread and stop tokens — [cppreference](https://en.cppreference.com/cpp/thread/jthread) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
308. [ ] Mutexes — [cppreference](https://en.cppreference.com/cpp/thread/mutex) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
309. [ ] Lock guards and unique_lock — [cppreference](https://en.cppreference.com/cpp/thread/lock_guard) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
310. [ ] Condition variables — [cppreference](https://en.cppreference.com/cpp/thread/condition_variable) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
311. [ ] std::atomic — [cppreference](https://en.cppreference.com/cpp/atomic/atomic) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
312. [ ] Memory orders — [cppreference](https://en.cppreference.com/cpp/atomic/memory_order) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
313. [ ] std::async and futures — [cppreference](https://en.cppreference.com/cpp/thread/async) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
314. [ ] Promises and packaged tasks — [cppreference](https://en.cppreference.com/cpp/thread/promise) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
315. [ ] Latches and barriers — [cppreference](https://en.cppreference.com/cpp/thread/latch) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
316. [ ] Semaphores — [cppreference](https://en.cppreference.com/cpp/thread/counting_semaphore) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
317. [ ] Parallel algorithms — [cppreference](https://en.cppreference.com/cpp/algorithm/execution_policy_tag_t) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
318. [ ] Coroutines — [cppreference](https://en.cppreference.com/cpp/language/coroutines) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
319. [ ] Data races and thread safety — [cppreference](https://en.cppreference.com/cpp/language/memory_model) · [hacking C++](https://hackingcpp.com/cpp/tools/analyzers)

### Modern C++ by standard

320. [ ] C++11 — [cppreference](https://en.cppreference.com/cpp/11) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-c11/)
321. [ ] C++14 — [cppreference](https://en.cppreference.com/cpp/14) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-c14/)
322. [ ] C++17 — [cppreference](https://en.cppreference.com/cpp/17) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-c17/)
323. [ ] C++20 — [cppreference](https://en.cppreference.com/cpp/20) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-c20/)
324. [ ] C++23 — [cppreference](https://en.cppreference.com/cpp/23) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-c23/)
325. [ ] Modules — [cppreference](https://en.cppreference.com/cpp/language/modules) · [clang docs](https://clang.llvm.org/docs/StandardCPlusPlusModules.html)
326. [ ] Three way comparison — [cppreference](https://en.cppreference.com/cpp/language/operator_comparison) · [hacking C++](https://hackingcpp.com/cpp/lang/comparisons)
327. [ ] Designated initialisers and aggregates — [cppreference](https://en.cppreference.com/cpp/language/aggregate_initialization) · [hacking C++](https://hackingcpp.com/cpp/lang/aggregates)
328. [ ] Enumerations — [cppreference](https://en.cppreference.com/cpp/language/enum) · [hacking C++](https://hackingcpp.com/cpp/lang/enumerations)
329. [ ] Scoped enumerations — [cppreference](https://en.cppreference.com/cpp/language/enum) · [learncpp](https://www.learncpp.com/cpp-tutorial/scoped-enumerations-enum-classes/)

### Debugging, testing and performance

330. [ ] The debugging process — [cppreference](https://en.cppreference.com/cpp/language/ub) · [learncpp](https://www.learncpp.com/cpp-tutorial/the-debugging-process/)
331. [ ] Syntax and semantic errors — [clang docs](https://clang.llvm.org/docs/DiagnosticsReference.html) · [learncpp](https://www.learncpp.com/cpp-tutorial/syntax-and-semantic-errors/)
332. [ ] Common semantic errors — [cppreference](https://en.cppreference.com/cpp/language/ub) · [learncpp](https://www.learncpp.com/cpp-tutorial/common-semantic-errors-in-c/)
333. [ ] A strategy for debugging — [cppreference](https://en.cppreference.com/cpp/language/ub) · [learncpp](https://www.learncpp.com/cpp-tutorial/a-strategy-for-debugging/)
334. [ ] Using an integrated debugger — [cppreference](https://en.cppreference.com/cpp/language/ub) · [learncpp](https://www.learncpp.com/cpp-tutorial/using-an-integrated-debugger-running-and-breakpoints/)
335. [ ] Stepping through code — [cppreference](https://en.cppreference.com/cpp/language/ub) · [learncpp](https://www.learncpp.com/cpp-tutorial/using-an-integrated-debugger-stepping/)
336. [ ] Watching variables and the call stack — [cppreference](https://en.cppreference.com/cpp/language/ub) · [learncpp](https://www.learncpp.com/cpp-tutorial/using-an-integrated-debugger-the-call-stack/)
337. [ ] gdb and lldb — [clang docs](https://clang.llvm.org/docs/CommandGuide/clang.html) · [hacking C++](https://hackingcpp.com/cpp/tools/gdb_intro)
338. [ ] Debuggers overview — [clang docs](https://clang.llvm.org/docs/CommandGuide/clang.html) · [hacking C++](https://hackingcpp.com/cpp/tools/debuggers)
339. [ ] Valgrind — [clang docs](https://clang.llvm.org/docs/AddressSanitizer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/valgrind)
340. [ ] Profilers — [clang docs](https://clang.llvm.org/docs/UsersManual.html) · [hacking C++](https://hackingcpp.com/cpp/tools/profilers)
341. [ ] Benchmarking and timing — [cppreference](https://en.cppreference.com/cpp/chrono) · [learncpp](https://www.learncpp.com/cpp-tutorial/timing-your-code/)
342. [ ] Testing your code — [cppreference](https://en.cppreference.com/cpp/error/assert) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-testing-your-code/)
343. [ ] Testing frameworks — [cppreference](https://en.cppreference.com/cpp/error/assert) · [hacking C++](https://hackingcpp.com/cpp/tools/testing_frameworks)
344. [ ] Code coverage — [clang docs](https://clang.llvm.org/docs/SourceBasedCodeCoverage.html) · [learncpp](https://www.learncpp.com/cpp-tutorial/code-coverage/)
345. [ ] Static analysers — [clang docs](https://clang.llvm.org/docs/ClangStaticAnalyzer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/analyzers)
346. [ ] Package managers — [CMake docs](https://cmake.org/cmake/help/latest/guide/using-dependencies/index.html) · [hacking C++](https://hackingcpp.com/cpp/tools/package_managers)
347. [ ] Build systems overview — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake.1.html) · [hacking C++](https://hackingcpp.com/cpp/tools/build_systems)
348. [ ] The C++ Core Guidelines — [cppreference](https://en.cppreference.com/cpp/language) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
349. [ ] Design principles — [cppreference](https://en.cppreference.com/cpp/language/classes) · [hacking C++](https://hackingcpp.com/cpp/design/principles)

### The object model

350. [ ] Object representation and value representation — [cppreference](https://en.cppreference.com/cpp/language/object) · [the draft](https://eel.is/c++draft/basic.types)
351. [ ] Subobjects and pointer interconvertibility — [cppreference](https://en.cppreference.com/cpp/language/object) · [the draft](https://eel.is/c++draft/basic.compound)
352. [ ] Trivial, trivially copyable and standard layout types — [cppreference](https://en.cppreference.com/cpp/types/is_trivially_copyable) · [the draft](https://eel.is/c++draft/basic.types)
353. [ ] Implicit lifetime types — [cppreference](https://en.cppreference.com/cpp/language/lifetime) · [the draft](https://eel.is/c++draft/basic.life)
354. [ ] offsetof and when it is legal — [cppreference](https://en.cppreference.com/cpp/types/offsetof) · [the draft](https://eel.is/c++draft/support.types)
355. [ ] Empty base optimisation — [cppreference](https://en.cppreference.com/cpp/language/ebo) · [hacking C++](https://hackingcpp.com/cpp/lang/memory_basics)
356. [ ] no_unique_address — [cppreference](https://en.cppreference.com/cpp/language/attributes/no_unique_address) · [hacking C++](https://hackingcpp.com/cpp/lang/memory_basics)
357. [ ] Padding and member order — [cppreference](https://en.cppreference.com/cpp/language/object) · [hacking C++](https://hackingcpp.com/cpp/design/arithmetic_types)
358. [ ] alignas and over-aligned types — [cppreference](https://en.cppreference.com/cpp/language/alignas) · [the draft](https://eel.is/c++draft/basic.align)
359. [ ] max_align_t — [cppreference](https://en.cppreference.com/cpp/types/max_align_t) · [the draft](https://eel.is/c++draft/basic.align)
360. [ ] Unions and the active member — [cppreference](https://en.cppreference.com/cpp/language/union) · [the draft](https://eel.is/c++draft/class.union)
361. [ ] Strict aliasing — [cppreference](https://en.cppreference.com/cpp/language/reinterpret_cast) · [LLVM blog](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html)
362. [ ] Type punning with memcpy — [cppreference](https://en.cppreference.com/cpp/string/byte/memcpy) · [LLVM blog](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html)
363. [ ] std::bit_cast — [cppreference](https://en.cppreference.com/cpp/numeric/bit_cast) · [the draft](https://eel.is/c++draft/bit.cast)
364. [ ] std::launder — [cppreference](https://en.cppreference.com/cpp/utility/launder) · [the draft](https://eel.is/c++draft/ptr.launder)
365. [ ] std::start_lifetime_as — [cppreference](https://en.cppreference.com/cpp/memory/start_lifetime_as) · [the draft](https://eel.is/c++draft/obj.lifetime)
366. [ ] reinterpret_cast rules — [cppreference](https://en.cppreference.com/cpp/language/reinterpret_cast) · [the draft](https://eel.is/c++draft/expr.reinterpret.cast)
367. [ ] const_cast — [cppreference](https://en.cppreference.com/cpp/language/const_cast) · [the draft](https://eel.is/c++draft/expr.const.cast)
368. [ ] std::byte — [cppreference](https://en.cppreference.com/cpp/types/byte) · [cppreference](https://en.cppreference.com/cpp/header/cstddef)
369. [ ] Bit fields — [cppreference](https://en.cppreference.com/cpp/language/bit_field) · [the draft](https://eel.is/c++draft/class.bit)
370. [ ] volatile — [cppreference](https://en.cppreference.com/cpp/language/cv) · [the draft](https://eel.is/c++draft/dcl.type.cv)
371. [ ] mutable — [cppreference](https://en.cppreference.com/cpp/language/cv) · [the draft](https://eel.is/c++draft/dcl.stc)

### Initialisation and lifetime

372. [ ] The initialisation taxonomy — [cppreference](https://en.cppreference.com/cpp/language/initialization) · [the draft](https://eel.is/c++draft/dcl.init)
373. [ ] Default initialisation — [cppreference](https://en.cppreference.com/cpp/language/default_initialization) · [the draft](https://eel.is/c++draft/dcl.init)
374. [ ] Value initialisation — [cppreference](https://en.cppreference.com/cpp/language/value_initialization) · [the draft](https://eel.is/c++draft/dcl.init)
375. [ ] Zero initialisation — [cppreference](https://en.cppreference.com/cpp/language/zero_initialization) · [the draft](https://eel.is/c++draft/dcl.init)
376. [ ] Direct and copy initialisation — [cppreference](https://en.cppreference.com/cpp/language/copy_initialization) · [the draft](https://eel.is/c++draft/dcl.init)
377. [ ] List initialisation — [cppreference](https://en.cppreference.com/cpp/language/list_initialization) · [the draft](https://eel.is/c++draft/dcl.init.list)
378. [ ] Braces against parentheses — [cppreference](https://en.cppreference.com/cpp/language/list_initialization) · [learncpp](https://www.learncpp.com/cpp-tutorial/narrowing-conversions-list-initialization-and-constexpr-initializers/)
379. [ ] The most vexing parse — [cppreference](https://en.cppreference.com/cpp/language/list_initialization) · [the draft](https://eel.is/c++draft/dcl.ambig.res)
380. [ ] Static initialisation order — [cppreference](https://en.cppreference.com/cpp/language/initialization) · [the draft](https://eel.is/c++draft/basic.start.static)
381. [ ] constinit — [cppreference](https://en.cppreference.com/cpp/language/constinit) · [the draft](https://eel.is/c++draft/dcl.constinit)
382. [ ] Function local statics as the fix — [cppreference](https://en.cppreference.com/cpp/language/storage_duration) · [learncpp](https://www.learncpp.com/cpp-tutorial/static-local-variables/)
383. [ ] thread_local — [cppreference](https://en.cppreference.com/cpp/language/storage_duration) · [the draft](https://eel.is/c++draft/basic.stc.thread)
384. [ ] Temporary lifetime extension — [cppreference](https://en.cppreference.com/cpp/language/lifetime) · [the draft](https://eel.is/c++draft/class.temporary)
385. [ ] Dangling references and views — [cppreference](https://en.cppreference.com/cpp/string/basic_string_view) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
386. [ ] Evaluation order and sequencing — [cppreference](https://en.cppreference.com/cpp/language/eval_order) · [the draft](https://eel.is/c++draft/intro.execution)

### Undefined behaviour

387. [ ] Undefined, unspecified and implementation defined — [cppreference](https://en.cppreference.com/cpp/language/ub) · [LLVM blog](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html)
388. [ ] Ill-formed and no diagnostic required — [cppreference](https://en.cppreference.com/cpp/language/ub) · [the draft](https://eel.is/c++draft/intro.compliance)
389. [ ] Signed integer overflow — [cppreference](https://en.cppreference.com/cpp/language/operator_arithmetic) · [clang docs](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
390. [ ] Shift past the bit width — [cppreference](https://en.cppreference.com/cpp/language/operator_arithmetic) · [clang docs](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
391. [ ] Out of bounds access — [cppreference](https://en.cppreference.com/cpp/language/operator_member_access) · [clang docs](https://clang.llvm.org/docs/AddressSanitizer.html)
392. [ ] Use after free and double free — [cppreference](https://en.cppreference.com/cpp/language/lifetime) · [clang docs](https://clang.llvm.org/docs/AddressSanitizer.html)
393. [ ] Dangling references — [cppreference](https://en.cppreference.com/cpp/language/reference) · [clang docs](https://clang.llvm.org/docs/AddressSanitizer.html)
394. [ ] Misaligned access — [cppreference](https://en.cppreference.com/cpp/language/alignas) · [clang docs](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
395. [ ] Reading an indeterminate value — [cppreference](https://en.cppreference.com/cpp/language/default_initialization) · [clang docs](https://clang.llvm.org/docs/MemorySanitizer.html)
396. [ ] Invalid downcast — [cppreference](https://en.cppreference.com/cpp/language/dynamic_cast) · [clang docs](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
397. [ ] Modifying a const object — [cppreference](https://en.cppreference.com/cpp/language/const_cast) · [the draft](https://eel.is/c++draft/dcl.type.cv)
398. [ ] ODR violations — [cppreference](https://en.cppreference.com/cpp/language/definition) · [the draft](https://eel.is/c++draft/basic.def.odr)
399. [ ] Data races — [cppreference](https://en.cppreference.com/cpp/language/memory_model) · [clang docs](https://clang.llvm.org/docs/ThreadSanitizer.html)
400. [ ] Infinite loops with no side effects — [cppreference](https://en.cppreference.com/cpp/language/ub) · [LLVM blog](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html)
401. [ ] UB and the optimiser — [cppreference](https://en.cppreference.com/cpp/language/ub) · [LLVM blog](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html)
402. [ ] std::unreachable and assumptions — [cppreference](https://en.cppreference.com/cpp/utility/unreachable) · [LLVM blog](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html)
403. [ ] The UBSan check list — [clang docs](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/ubsan)
404. [ ] Library hardening and assertions — [cppreference](https://en.cppreference.com/cpp/error/assert) · [clang docs](https://clang.llvm.org/docs/UsersManual.html)

### Performance, cache and code generation

405. [ ] Reading generated assembly — [LLVM docs](https://llvm.org/docs/CommandGuide/llc.html) · [Compiler Explorer](https://godbolt.org/)
406. [ ] Compiler Explorer as a tool — [LLVM docs](https://llvm.org/docs/LangRef.html) · [Compiler Explorer](https://godbolt.org/)
407. [ ] Cache lines and the memory hierarchy — [cppreference](https://en.cppreference.com/cpp/thread/hardware_destructive_interference_size) · [hacking C++](https://hackingcpp.com/cpp/design/node_based_data_structures)
408. [ ] Spatial and temporal locality — [cppreference](https://en.cppreference.com/cpp/container/vector) · [hacking C++](https://hackingcpp.com/cpp/design/node_based_data_structures)
409. [ ] Data oriented design — [cppreference](https://en.cppreference.com/cpp/container/vector) · [hacking C++](https://hackingcpp.com/cpp/design/traversal_approaches)
410. [ ] Array of structs against struct of arrays — [cppreference](https://en.cppreference.com/cpp/container/vector) · [hacking C++](https://hackingcpp.com/cpp/design/traversal_approaches)
411. [ ] False sharing — [cppreference](https://en.cppreference.com/cpp/thread/hardware_destructive_interference_size) · [Preshing](https://preshing.com/20120612/an-introduction-to-lock-free-programming/)
412. [ ] Branch prediction — [cppreference](https://en.cppreference.com/cpp/language/attributes/likely) · [Compiler Explorer](https://godbolt.org/)
413. [ ] likely and unlikely — [cppreference](https://en.cppreference.com/cpp/language/attributes/likely) · [Compiler Explorer](https://godbolt.org/)
414. [ ] Allocation cost — [cppreference](https://en.cppreference.com/cpp/memory/new/operator_new) · [hacking C++](https://hackingcpp.com/cpp/design/allocators)
415. [ ] Polymorphic allocators — [cppreference](https://en.cppreference.com/cpp/header/memory_resource) · [hacking C++](https://hackingcpp.com/cpp/design/allocators)
416. [ ] Small buffer optimisation — [cppreference](https://en.cppreference.com/cpp/string/basic_string) · [hacking C++](https://hackingcpp.com/cpp/std/string_basics)
417. [ ] reserve and capacity discipline — [cppreference](https://en.cppreference.com/cpp/container/vector/reserve) · [learncpp](https://www.learncpp.com/cpp-tutorial/stdvector-resizing-and-capacity/)
418. [ ] Inlining and the cost model — [cppreference](https://en.cppreference.com/cpp/language/inline) · [LLVM docs](https://llvm.org/docs/Passes.html)
419. [ ] Devirtualisation — [cppreference](https://en.cppreference.com/cpp/language/virtual) · [LLVM docs](https://llvm.org/docs/Passes.html)
420. [ ] Auto vectorisation — [LLVM docs](https://llvm.org/docs/Vectorizers.html) · [Compiler Explorer](https://godbolt.org/)
421. [ ] SIMD and target features — [clang docs](https://clang.llvm.org/docs/LanguageExtensions.html) · [LLVM docs](https://llvm.org/docs/Vectorizers.html)
422. [ ] Fast math and what it breaks — [clang docs](https://clang.llvm.org/docs/UsersManual.html) · [LLVM docs](https://llvm.org/docs/LangRef.html)
423. [ ] llvm-mca and instruction cost — [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-mca.html) · [Compiler Explorer](https://godbolt.org/)
424. [ ] perf stat and perf record — [perf wiki](https://perfwiki.github.io/main/) · [hacking C++](https://hackingcpp.com/cpp/tools/profilers)
425. [ ] Cachegrind and callgrind — [Valgrind manual](https://valgrind.org/docs/manual/cg-manual.html) · [Valgrind manual](https://valgrind.org/docs/manual/cl-manual.html)
426. [ ] Microbenchmark method — [google benchmark](https://google.github.io/benchmark/user_guide.html) · [hacking C++](https://hackingcpp.com/cpp/tools/profilers)
427. [ ] google benchmark — [google benchmark](https://google.github.io/benchmark/user_guide.html) · [hacking C++](https://hackingcpp.com/cpp/tools/testing_frameworks)
428. [ ] Build time profiling — [clang docs](https://clang.llvm.org/docs/UsersManual.html) · [hacking C++](https://hackingcpp.com/cpp/tools/build_systems)

### Competitive programming C++

429. [ ] Fast input and output — [cppreference](https://en.cppreference.com/cpp/io/ios_base/sync_with_stdio) · [learncpp](https://www.learncpp.com/cpp-tutorial/introduction-to-iostream-cout-cin-and-endl/)
430. [ ] from_chars and to_chars — [cppreference](https://en.cppreference.com/cpp/utility/from_chars) · [hacking C++](https://hackingcpp.com/cpp/std/string_basics)
431. [ ] The bit header functions — [cppreference](https://en.cppreference.com/cpp/header/bit) · [hacking C++](https://hackingcpp.com/cpp/lang/fundamental_types)
432. [ ] popcount, countl_zero and bit_width — [cppreference](https://en.cppreference.com/cpp/numeric/popcount) · [cppreference](https://en.cppreference.com/cpp/header/bit)
433. [ ] Extended integers and __int128 — [cppreference](https://en.cppreference.com/cpp/language/types) · [clang docs](https://clang.llvm.org/docs/LanguageExtensions.html)
434. [ ] Safe integer comparison — [cppreference](https://en.cppreference.com/cpp/utility/intcmp) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
435. [ ] bitset for speed — [cppreference](https://en.cppreference.com/cpp/utility/bitset) · [learncpp](https://www.learncpp.com/cpp-tutorial/bit-flags-and-bit-manipulation-via-stdbitset/)
436. [ ] Overflow in hot loops — [cppreference](https://en.cppreference.com/cpp/language/operator_arithmetic) · [clang docs](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)

### ABI, linking and binaries

437. [ ] Name mangling — [Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html) · [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-cxxfilt.html)
438. [ ] The Itanium C++ ABI — [Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html) · [LLVM docs](https://llvm.org/docs/LangRef.html)
439. [ ] Demangling with llvm-cxxfilt — [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-cxxfilt.html) · [Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)
440. [ ] extern "C" and language linkage — [cppreference](https://en.cppreference.com/cpp/language/language_linkage) · [the draft](https://eel.is/c++draft/dcl.link)
441. [ ] Symbol visibility — [clang docs](https://clang.llvm.org/docs/LTOVisibility.html) · [Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)
442. [ ] Vague linkage and weak symbols — [cppreference](https://en.cppreference.com/cpp/language/inline) · [Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)
443. [ ] The linker and symbol resolution — [lld docs](https://lld.llvm.org/ELF/warn_backrefs.html) · [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-nm.html)
444. [ ] lld — [lld docs](https://lld.llvm.org/index.html) · [lld docs](https://lld.llvm.org/NewLLD.html)
445. [ ] Section garbage collection — [lld docs](https://lld.llvm.org/ELF/start-stop-gc.html) · [clang docs](https://clang.llvm.org/docs/UsersManual.html)
446. [ ] Shared libraries and SONAME — [lld docs](https://lld.llvm.org/missingkeyfunction.html) · [learncpp](https://www.learncpp.com/cpp-tutorial/a1-static-and-dynamic-libraries/)
447. [ ] ABI stability of the standard library — [Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html) · [clang docs](https://clang.llvm.org/docs/UsersManual.html)
448. [ ] Inline namespaces for versioning — [cppreference](https://en.cppreference.com/cpp/language/namespace) · [Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)
449. [ ] llvm-nm and symbol tables — [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-nm.html) · [Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)
450. [ ] llvm-objdump and disassembly — [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-objdump.html) · [Compiler Explorer](https://godbolt.org/)
451. [ ] llvm-readelf — [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-readelf.html) · [lld docs](https://lld.llvm.org/ELF/linker_script.html)
452. [ ] llvm-size and binary size — [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-size.html) · [lld docs](https://lld.llvm.org/ELF/large_sections.html)
453. [ ] llvm-strip and llvm-ar — [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-strip.html) · [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-ar.html)
454. [ ] Debug info and DWARF — [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-dwarfdump.html) · [LLVM docs](https://llvm.org/docs/SourceLevelDebugging.html)
455. [ ] llvm-symbolizer — [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-symbolizer.html) · [clang docs](https://clang.llvm.org/docs/AddressSanitizer.html)

### LLVM in depth

456. [ ] LLVM IR — [LLVM docs](https://llvm.org/docs/LangRef.html) · [Compiler Explorer](https://godbolt.org/)
457. [ ] Emitting IR with clang — [clang docs](https://clang.llvm.org/docs/CommandGuide/clang.html) · [Compiler Explorer](https://godbolt.org/)
458. [ ] SSA form — [LLVM docs](https://llvm.org/docs/LangRef.html) · [LLVM tutorial](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/LangImpl07.html)
459. [ ] opt and the pass pipeline — [LLVM docs](https://llvm.org/docs/CommandGuide/opt.html) · [LLVM docs](https://llvm.org/docs/NewPassManager.html)
460. [ ] The standard passes — [LLVM docs](https://llvm.org/docs/Passes.html) · [LLVM docs](https://llvm.org/docs/NewPassManager.html)
461. [ ] Optimisation levels — [clang docs](https://clang.llvm.org/docs/CommandGuide/clang.html) · [LLVM docs](https://llvm.org/docs/Passes.html)
462. [ ] llc and code generation — [LLVM docs](https://llvm.org/docs/CommandGuide/llc.html) · [LLVM docs](https://llvm.org/docs/CodeGenerator.html)
463. [ ] Machine IR — [LLVM docs](https://llvm.org/docs/MIRLangRef.html) · [LLVM docs](https://llvm.org/docs/CodeGenerator.html)
464. [ ] The driver and cc1 — [clang docs](https://clang.llvm.org/docs/CommandGuide/clang.html) · [clang docs](https://clang.llvm.org/docs/UsersManual.html)
465. [ ] Writing an LLVM pass — [LLVM docs](https://llvm.org/docs/WritingAnLLVMNewPMPass.html) · [LLVM docs](https://llvm.org/docs/NewPassManager.html)
466. [ ] Building a frontend — [LLVM tutorial](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/index.html) · [LLVM tutorial](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/LangImpl01.html)
467. [ ] Getting started with the LLVM source — [LLVM docs](https://llvm.org/docs/GettingStarted.html) · [LLVM docs](https://llvm.org/docs/MyFirstTypoFix.html)

### Editor and project tooling

468. [ ] clangd — [clang docs](https://clang.llvm.org/docs/JSONCompilationDatabase.html) · [hacking C++](https://hackingcpp.com/cpp/tools/ecosystem)
469. [ ] The compilation database — [clang docs](https://clang.llvm.org/docs/JSONCompilationDatabase.html) · [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html)
470. [ ] Exporting compile commands from CMake — [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html) · [clang docs](https://clang.llvm.org/docs/JSONCompilationDatabase.html)
471. [ ] Configuring clang-tidy — [clang-tidy docs](https://clang.llvm.org/extra/clang-tidy/) · [hacking C++](https://hackingcpp.com/cpp/tools/analyzers)
472. [ ] Writing a clang-tidy check — [clang-tidy docs](https://clang.llvm.org/extra/clang-tidy/) · [clang docs](https://clang.llvm.org/docs/LibASTMatchers.html)
473. [ ] clang-query — [clang docs](https://clang.llvm.org/docs/LibASTMatchersTutorial.html) · [clang docs](https://clang.llvm.org/docs/LibASTMatchers.html)
474. [ ] include-what-you-use — [clang docs](https://clang.llvm.org/docs/ClangTools.html) · [hacking C++](https://hackingcpp.com/cpp/tools/ecosystem)
475. [ ] clang-repl — [clang docs](https://clang.llvm.org/docs/ClangRepl.html) · [hacking C++](https://hackingcpp.com/cpp/tools/ecosystem)
476. [ ] Other clang tools — [clang docs](https://clang.llvm.org/docs/ClangTools.html) · [hacking C++](https://hackingcpp.com/cpp/tools/ecosystem)
477. [ ] Fuzzing with libFuzzer — [clang docs](https://clang.llvm.org/docs/UsersManual.html) · [clang docs](https://clang.llvm.org/docs/SanitizerCoverage.html)
478. [ ] Sanitizer options and suppressions — [clang docs](https://clang.llvm.org/docs/AddressSanitizer.html) · [clang docs](https://clang.llvm.org/docs/SanitizerSpecialCaseList.html)
479. [ ] Choosing a standard library — [clang docs](https://clang.llvm.org/docs/UsersManual.html) · [hacking C++](https://hackingcpp.com/cpp/tools/compilers)
480. [ ] Hardening flags — [clang docs](https://clang.llvm.org/docs/UsersManual.html) · [clang docs](https://clang.llvm.org/docs/ControlFlowIntegrity.html)
481. [ ] Feature test macros — [cppreference](https://en.cppreference.com/cpp/feature_test) · [clang docs](https://clang.llvm.org/docs/LanguageExtensions.html)
482. [ ] Clang builtins — [clang docs](https://clang.llvm.org/docs/LanguageExtensions.html) · [clang docs](https://clang.llvm.org/docs/AttributeReference.html)

### Debugging in depth

483. [ ] lldb — [lldb docs](https://lldb.llvm.org/index.html) · [lldb docs](https://lldb.llvm.org/use/tutorial.html)
484. [ ] lldb commands — [lldb docs](https://lldb.llvm.org/use/map.html) · [lldb docs](https://lldb.llvm.org/use/tutorial.html)
485. [ ] Debugging optimised code — [LLVM docs](https://llvm.org/docs/SourceLevelDebugging.html) · [lldb docs](https://lldb.llvm.org/use/tutorial.html)
486. [ ] Valgrind memcheck — [Valgrind manual](https://valgrind.org/docs/manual/mc-manual.html) · [Valgrind manual](https://valgrind.org/docs/manual/manual.html)
487. [ ] Valgrind against sanitizers — [Valgrind manual](https://valgrind.org/docs/manual/mc-manual.html) · [clang docs](https://clang.llvm.org/docs/AddressSanitizer.html)
488. [ ] helgrind and drd — [Valgrind manual](https://valgrind.org/docs/manual/hg-manual.html) · [Valgrind manual](https://valgrind.org/docs/manual/drd-manual.html)

### Error handling in depth

489. [ ] The exception safety guarantees — [cppreference](https://en.cppreference.com/cpp/language/exceptions) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
490. [ ] Copy and swap — [cppreference](https://en.cppreference.com/cpp/language/copy_assignment) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
491. [ ] Throwing from a destructor — [cppreference](https://en.cppreference.com/cpp/language/destructor) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
492. [ ] noexcept violations and terminate — [cppreference](https://en.cppreference.com/cpp/error/terminate) · [cppreference](https://en.cppreference.com/cpp/language/noexcept_spec)
493. [ ] exception_ptr and current_exception — [cppreference](https://en.cppreference.com/cpp/error/exception_ptr) · [cppreference](https://en.cppreference.com/cpp/error/current_exception)
494. [ ] Nested exceptions — [cppreference](https://en.cppreference.com/cpp/error/nested_exception) · [cppreference](https://en.cppreference.com/cpp/error/throw_with_nested)
495. [ ] Scope guards — [cppreference](https://en.cppreference.com/cpp/language/raii) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
496. [ ] Building without exceptions or RTTI — [clang docs](https://clang.llvm.org/docs/UsersManual.html) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
497. [ ] The cost of exceptions — [cppreference](https://en.cppreference.com/cpp/language/exceptions) · [LLVM docs](https://llvm.org/docs/ExceptionHandling.html)
498. [ ] source_location — [cppreference](https://en.cppreference.com/cpp/utility/source_location) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
499. [ ] stacktrace — [cppreference](https://en.cppreference.com/cpp/utility/basic_stacktrace) · [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-symbolizer.html)
500. [ ] Choosing an error strategy — [cppreference](https://en.cppreference.com/cpp/utility/expected) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)

### Generic programming in depth

501. [ ] decltype — [cppreference](https://en.cppreference.com/cpp/language/decltype) · [the draft](https://eel.is/c++draft/dcl.type.decltype)
502. [ ] decltype(auto) — [cppreference](https://en.cppreference.com/cpp/language/auto) · [the draft](https://eel.is/c++draft/dcl.spec.auto)
503. [ ] declval — [cppreference](https://en.cppreference.com/cpp/utility/declval) · [cppreference](https://en.cppreference.com/cpp/language/decltype)
504. [ ] Two phase lookup and dependent names — [cppreference](https://en.cppreference.com/cpp/language/dependent_name) · [the draft](https://eel.is/c++draft/temp.dep)
505. [ ] The typename and template disambiguators — [cppreference](https://en.cppreference.com/cpp/language/dependent_name) · [the draft](https://eel.is/c++draft/temp.names)
506. [ ] Reference collapsing — [cppreference](https://en.cppreference.com/cpp/language/reference) · [hacking C++](https://hackingcpp.com/cpp/lang/perfect_forwarding)
507. [ ] Forwarding references — [cppreference](https://en.cppreference.com/cpp/language/reference) · [hacking C++](https://hackingcpp.com/cpp/lang/perfect_forwarding)
508. [ ] Explicit instantiation and extern template — [cppreference](https://en.cppreference.com/cpp/language/class_template) · [the draft](https://eel.is/c++draft/temp.explicit)
509. [ ] Deducing this — [cppreference](https://en.cppreference.com/cpp/language/member_functions) · [the draft](https://eel.is/c++draft/dcl.fct)
510. [ ] Abbreviated function templates — [cppreference](https://en.cppreference.com/cpp/language/function_template) · [the draft](https://eel.is/c++draft/dcl.fct)
511. [ ] if consteval — [cppreference](https://en.cppreference.com/cpp/language/if) · [cppreference](https://en.cppreference.com/cpp/types/is_constant_evaluated)
512. [ ] Tag dispatch — [cppreference](https://en.cppreference.com/cpp/iterator/iterator_tags) · [hacking C++](https://hackingcpp.com/cpp/lang/templates)
513. [ ] Hidden friends and ADL customisation — [cppreference](https://en.cppreference.com/cpp/language/adl) · [hacking C++](https://hackingcpp.com/cpp/lang/adl)
514. [ ] Customisation point objects — [cppreference](https://en.cppreference.com/cpp/ranges/cpo) · [hacking C++](https://hackingcpp.com/cpp/std/range_views_intro)
515. [ ] Writing your own concept — [cppreference](https://en.cppreference.com/cpp/language/constraints) · [hacking C++](https://hackingcpp.com/cpp/lang/concepts)
516. [ ] Writing your own iterator — [cppreference](https://en.cppreference.com/cpp/iterator/iterator_traits) · [hacking C++](https://hackingcpp.com/cpp/std/special_iterators)
517. [ ] Writing your own range and view — [cppreference](https://en.cppreference.com/cpp/ranges/view_interface) · [hacking C++](https://hackingcpp.com/cpp/std/range_views)
518. [ ] Writing your own allocator — [cppreference](https://en.cppreference.com/cpp/memory/allocator_traits) · [hacking C++](https://hackingcpp.com/cpp/design/allocators)
519. [ ] Type erasure by hand — [cppreference](https://en.cppreference.com/cpp/utility/functional/function) · [hacking C++](https://hackingcpp.com/cpp/design/function_objects)
520. [ ] Expression templates — [cppreference](https://en.cppreference.com/cpp/language/templates) · [hacking C++](https://hackingcpp.com/cpp/lang/templates)
521. [ ] Policy based design — [cppreference](https://en.cppreference.com/cpp/language/class_template) · [hacking C++](https://hackingcpp.com/cpp/design/principles)

### Standard library in depth

522. [ ] Iterator invalidation rules — [cppreference](https://en.cppreference.com/cpp/container/vector) · [hacking C++](https://hackingcpp.com/cpp/std/sequence_containers)
523. [ ] Container complexity and choosing one — [cppreference](https://en.cppreference.com/cpp/container) · [hacking C++](https://hackingcpp.com/cpp/std/containers)
524. [ ] Strict weak ordering — [cppreference](https://en.cppreference.com/cpp/algorithm/sort) · [the draft](https://eel.is/c++draft/alg.sorting)
525. [ ] Transparent comparators — [cppreference](https://en.cppreference.com/cpp/utility/functional/less_void) · [hacking C++](https://hackingcpp.com/cpp/std/associative_containers)
526. [ ] Heterogeneous lookup — [cppreference](https://en.cppreference.com/cpp/container/map/find) · [hacking C++](https://hackingcpp.com/cpp/std/associative_containers)
527. [ ] Specialising std::hash — [cppreference](https://en.cppreference.com/cpp/utility/hash) · [hacking C++](https://hackingcpp.com/cpp/std/associative_containers)
528. [ ] erase_if and the erase remove idiom — [cppreference](https://en.cppreference.com/cpp/algorithm/remove) · [hacking C++](https://hackingcpp.com/cpp/std/algorithms/removing)
529. [ ] std::visit and the overload idiom — [cppreference](https://en.cppreference.com/cpp/utility/variant/visit) · [hacking C++](https://hackingcpp.com/cpp/lang/custom_type_basics)
530. [ ] invoke and apply — [cppreference](https://en.cppreference.com/cpp/utility/functional/invoke) · [cppreference](https://en.cppreference.com/cpp/utility/apply)
531. [ ] bind_front and move_only_function — [cppreference](https://en.cppreference.com/cpp/utility/functional/bind_front) · [cppreference](https://en.cppreference.com/cpp/utility/functional/move_only_function)
532. [ ] reference_wrapper — [cppreference](https://en.cppreference.com/cpp/utility/functional/reference_wrapper) · [hacking C++](https://hackingcpp.com/cpp/design/function_objects)
533. [ ] enable_shared_from_this — [cppreference](https://en.cppreference.com/cpp/memory/enable_shared_from_this) · [hacking C++](https://hackingcpp.com/cpp/std/shared_ownership)
534. [ ] Custom deleters and unique_ptr arrays — [cppreference](https://en.cppreference.com/cpp/memory/unique_ptr) · [hacking C++](https://hackingcpp.com/cpp/std/unique_ownership)
535. [ ] make_shared against new — [cppreference](https://en.cppreference.com/cpp/memory/shared_ptr/make_shared) · [hacking C++](https://hackingcpp.com/cpp/std/shared_ownership)
536. [ ] Breaking reference cycles — [cppreference](https://en.cppreference.com/cpp/memory/weak_ptr) · [hacking C++](https://hackingcpp.com/cpp/std/shared_ownership)
537. [ ] std::exchange — [cppreference](https://en.cppreference.com/cpp/utility/exchange) · [hacking C++](https://hackingcpp.com/cpp/lang/move_semantics)
538. [ ] The moved from state — [cppreference](https://en.cppreference.com/cpp/utility/move) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
539. [ ] noexcept move and container growth — [cppreference](https://en.cppreference.com/cpp/container/vector/push_back) · [hacking C++](https://hackingcpp.com/cpp/lang/move_semantics)
540. [ ] Writing a formatter — [cppreference](https://en.cppreference.com/cpp/utility/format/formatter) · [hacking C++](https://hackingcpp.com/cpp/libs/fmt)
541. [ ] print and println — [cppreference](https://en.cppreference.com/cpp/io/print) · [hacking C++](https://hackingcpp.com/cpp/libs/fmt)
542. [ ] flat_map and flat_set — [cppreference](https://en.cppreference.com/cpp/container/flat_map) · [hacking C++](https://hackingcpp.com/cpp/std/associative_containers)
543. [ ] mdspan — [cppreference](https://en.cppreference.com/cpp/container/mdspan) · [hacking C++](https://hackingcpp.com/cpp/std/span)
544. [ ] generator — [cppreference](https://en.cppreference.com/cpp/coroutine/generator) · [cppreference](https://en.cppreference.com/cpp/language/coroutines)
545. [ ] chrono calendars and time zones — [cppreference](https://en.cppreference.com/cpp/chrono/year_month_day) · [cppreference](https://en.cppreference.com/cpp/chrono/time_zone)
546. [ ] Range projections and sentinels — [cppreference](https://en.cppreference.com/cpp/ranges) · [hacking C++](https://hackingcpp.com/cpp/std/range_views)
547. [ ] Borrowed ranges and dangling — [cppreference](https://en.cppreference.com/cpp/ranges/borrowed_range) · [hacking C++](https://hackingcpp.com/cpp/std/range_views)
548. [ ] C interop — [cppreference](https://en.cppreference.com/cpp/language/language_linkage) · [cppreference](https://en.cppreference.com/cpp/header/cstdio)

### Concurrency in depth

549. [ ] Lock free programming — [cppreference](https://en.cppreference.com/cpp/atomic/atomic) · [Preshing](https://preshing.com/20120612/an-introduction-to-lock-free-programming/)
550. [ ] Acquire and release semantics — [cppreference](https://en.cppreference.com/cpp/atomic/memory_order) · [Preshing](https://preshing.com/20120612/an-introduction-to-lock-free-programming/)
551. [ ] Sequential consistency — [cppreference](https://en.cppreference.com/cpp/atomic/memory_order) · [Preshing](https://preshing.com/20120612/an-introduction-to-lock-free-programming/)
552. [ ] Compare and swap — [cppreference](https://en.cppreference.com/cpp/atomic/atomic/compare_exchange) · [Preshing](https://preshing.com/20120612/an-introduction-to-lock-free-programming/)
553. [ ] The ABA problem — [cppreference](https://en.cppreference.com/cpp/atomic/atomic) · [Preshing](https://preshing.com/20120612/an-introduction-to-lock-free-programming/)
554. [ ] Spin locks against mutexes — [cppreference](https://en.cppreference.com/cpp/atomic/atomic_flag) · [Preshing](https://preshing.com/20120612/an-introduction-to-lock-free-programming/)
555. [ ] shared_mutex and reader writer locks — [cppreference](https://en.cppreference.com/cpp/thread/shared_mutex) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
556. [ ] call_once — [cppreference](https://en.cppreference.com/cpp/thread/call_once) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
557. [ ] Thread pools — [cppreference](https://en.cppreference.com/cpp/thread/jthread) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
558. [ ] Coroutine mechanics — [cppreference](https://en.cppreference.com/cpp/language/coroutines) · [cppreference](https://en.cppreference.com/cpp/coroutine/coroutine_handle)
559. [ ] Awaitables and awaiters — [cppreference](https://en.cppreference.com/cpp/language/coroutines) · [cppreference](https://en.cppreference.com/cpp/coroutine/suspend_always)
560. [ ] Finding races with TSan — [clang docs](https://clang.llvm.org/docs/ThreadSanitizer.html) · [Valgrind manual](https://valgrind.org/docs/manual/hg-manual.html)

### Idioms, patterns and API design

561. [ ] Rule of zero and rule of five — [cppreference](https://en.cppreference.com/cpp/language/rule_of_three) · [hacking C++](https://hackingcpp.com/cpp/lang/special_class_members)
562. [ ] Implicit special member suppression — [cppreference](https://en.cppreference.com/cpp/language/member_functions) · [hacking C++](https://hackingcpp.com/cpp/lang/special_class_members)
563. [ ] The ADL swap idiom — [cppreference](https://en.cppreference.com/cpp/algorithm/swap) · [hacking C++](https://hackingcpp.com/cpp/lang/adl)
564. [ ] Strong typedefs and units — [cppreference](https://en.cppreference.com/cpp/language/type_alias) · [hacking C++](https://hackingcpp.com/cpp/design/literal_types)
565. [ ] Named constructor idiom — [cppreference](https://en.cppreference.com/cpp/language/static) · [hacking C++](https://hackingcpp.com/cpp/design/function_interface_example1)
566. [ ] Non virtual interface — [cppreference](https://en.cppreference.com/cpp/language/virtual) · [hacking C++](https://hackingcpp.com/cpp/design/principles)
567. [ ] Static against dynamic polymorphism — [cppreference](https://en.cppreference.com/cpp/language/templates) · [hacking C++](https://hackingcpp.com/cpp/design/polymorphic_copying)
568. [ ] Visitor with variant — [cppreference](https://en.cppreference.com/cpp/utility/variant/visit) · [hacking C++](https://hackingcpp.com/cpp/design/principles)
569. [ ] State machines with variant — [cppreference](https://en.cppreference.com/cpp/utility/variant) · [hacking C++](https://hackingcpp.com/cpp/design/principles)
570. [ ] Factory — [cppreference](https://en.cppreference.com/cpp/language/static) · [hacking C++](https://hackingcpp.com/cpp/design/function_interface_example1)
571. [ ] Singleton and its init order trap — [cppreference](https://en.cppreference.com/cpp/language/storage_duration) · [hacking C++](https://hackingcpp.com/cpp/design/principles)
572. [ ] Observer — [cppreference](https://en.cppreference.com/cpp/memory/weak_ptr) · [hacking C++](https://hackingcpp.com/cpp/design/principles)
573. [ ] Dependency injection — [cppreference](https://en.cppreference.com/cpp/language/abstract_class) · [hacking C++](https://hackingcpp.com/cpp/design/principles)
574. [ ] const correctness — [cppreference](https://en.cppreference.com/cpp/language/cv) · [hacking C++](https://hackingcpp.com/cpp/design/east_vs_west_const)
575. [ ] Parameter passing policy — [cppreference](https://en.cppreference.com/cpp/language/reference) · [hacking C++](https://hackingcpp.com/cpp/recipe/string_parameters)
576. [ ] Return by value against out parameters — [cppreference](https://en.cppreference.com/cpp/language/copy_elision) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
577. [ ] Header hygiene — [cppreference](https://en.cppreference.com/cpp/language/definition) · [clang docs](https://clang.llvm.org/docs/ClangTools.html)
578. [ ] Avoiding C arrays — [cppreference](https://en.cppreference.com/cpp/container/array) · [hacking C++](https://hackingcpp.com/cpp/design/avoid_c_arrays)
579. [ ] SOLID in C++ terms — [cppreference](https://en.cppreference.com/cpp/language/classes) · [hacking C++](https://hackingcpp.com/cpp/design/principles)

### Reading the standard

580. [ ] The draft standard — [the draft](https://eel.is/c++draft/intro.structure) · [cppreference](https://en.cppreference.com/cpp/language/history)
581. [ ] How the document is organised — [the draft](https://eel.is/c++draft/intro.structure) · [the draft](https://eel.is/c++draft/contents)
582. [ ] The lifetime rules — [the draft](https://eel.is/c++draft/basic.life) · [cppreference](https://en.cppreference.com/cpp/language/lifetime)
583. [ ] The memory model in the standard — [the draft](https://eel.is/c++draft/intro.memory) · [cppreference](https://en.cppreference.com/cpp/language/memory_model)
584. [ ] Overload resolution in the standard — [the draft](https://eel.is/c++draft/over.match) · [cppreference](https://en.cppreference.com/cpp/language/overload_resolution)
585. [ ] WG21 papers — [the draft](https://eel.is/c++draft/intro.scope) · [cppreference](https://en.cppreference.com/cpp/language/history)

### CMake in depth

586. [ ] add_subdirectory — [CMake docs](https://cmake.org/cmake/help/latest/command/add_subdirectory.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Library%20Concepts.html)
587. [ ] ALIAS targets and namespaces — [CMake docs](https://cmake.org/cmake/help/latest/command/add_library.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Library%20Concepts.html)
588. [ ] target_sources and file sets — [CMake docs](https://cmake.org/cmake/help/latest/command/target_sources.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Target%20Commands.html)
589. [ ] CXX_MODULES file sets — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-cxxmodules.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Miscellaneous%20Features.html)
590. [ ] Policies — [CMake docs](https://cmake.org/cmake/help/latest/command/cmake_policy.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-policies.7.html)
591. [ ] Functions and macros — [CMake docs](https://cmake.org/cmake/help/latest/command/function.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/macro.html)
592. [ ] cmake_parse_arguments — [CMake docs](https://cmake.org/cmake/help/latest/command/cmake_parse_arguments.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/function.html)
593. [ ] Variable scope — [CMake docs](https://cmake.org/cmake/help/latest/command/set.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-language.7.html)
594. [ ] include and the module path — [CMake docs](https://cmake.org/cmake/help/latest/command/include.html) · [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_MODULE_PATH.html)
595. [ ] include_guard — [CMake docs](https://cmake.org/cmake/help/latest/command/include_guard.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/include.html)
596. [ ] if and its condition quirks — [CMake docs](https://cmake.org/cmake/help/latest/command/if.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-language.7.html)
597. [ ] foreach and while — [CMake docs](https://cmake.org/cmake/help/latest/command/foreach.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/while.html)
598. [ ] list operations — [CMake docs](https://cmake.org/cmake/help/latest/command/list.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-language.7.html)
599. [ ] string operations — [CMake docs](https://cmake.org/cmake/help/latest/command/string.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-language.7.html)
600. [ ] file operations — [CMake docs](https://cmake.org/cmake/help/latest/command/file.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-language.7.html)
601. [ ] Why not file(GLOB) for sources — [CMake docs](https://cmake.org/cmake/help/latest/command/file.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/CMake%20Language%20Fundamentals.html)
602. [ ] message and log levels — [CMake docs](https://cmake.org/cmake/help/latest/command/message.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake.1.html)
603. [ ] Debugging a CMake build — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake.1.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/message.html)
604. [ ] set_target_properties — [CMake docs](https://cmake.org/cmake/help/latest/command/set_target_properties.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-properties.7.html)
605. [ ] INTERFACE properties — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/In-Depth%20CMake%20Library%20Concepts.html)
606. [ ] IMPORTED targets — [CMake docs](https://cmake.org/cmake/help/latest/command/add_library.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html)
607. [ ] OBJECT and INTERFACE libraries — [CMake docs](https://cmake.org/cmake/help/latest/command/add_library.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html)
608. [ ] BUILD_SHARED_LIBS — [CMake docs](https://cmake.org/cmake/help/latest/variable/BUILD_SHARED_LIBS.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/add_library.html)
609. [ ] Position independent code — [CMake docs](https://cmake.org/cmake/help/latest/prop_tgt/POSITION_INDEPENDENT_CODE.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html)
610. [ ] GenerateExportHeader — [CMake docs](https://cmake.org/cmake/help/latest/module/GenerateExportHeader.html) · [CMake docs](https://cmake.org/cmake/help/latest/prop_tgt/LANG_VISIBILITY_PRESET.html)
611. [ ] target_link_options — [CMake docs](https://cmake.org/cmake/help/latest/command/target_link_options.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/target_compile_options.html)
612. [ ] add_custom_target — [CMake docs](https://cmake.org/cmake/help/latest/command/add_custom_target.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/add_custom_command.html)
613. [ ] Build types and multi config — [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html) · [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_CONFIGURATION_TYPES.html)
614. [ ] target_compile_features — [CMake docs](https://cmake.org/cmake/help/latest/command/target_compile_features.html) · [CMake docs](https://cmake.org/cmake/help/latest/prop_tgt/CXX_STANDARD.html)
615. [ ] Warnings as errors — [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_COMPILE_WARNING_AS_ERROR.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/target_compile_options.html)
616. [ ] The find commands — [CMake docs](https://cmake.org/cmake/help/latest/command/find_library.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/find_program.html)
617. [ ] CMAKE_PREFIX_PATH — [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_PREFIX_PATH.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/find_package.html)
618. [ ] Module mode against config mode — [CMake docs](https://cmake.org/cmake/help/latest/command/find_package.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html)
619. [ ] Writing a package config file — [CMake docs](https://cmake.org/cmake/help/latest/module/CMakePackageConfigHelpers.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html)
620. [ ] install(EXPORT) — [CMake docs](https://cmake.org/cmake/help/latest/command/install.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html)
621. [ ] FetchContent with find_package — [CMake docs](https://cmake.org/cmake/help/latest/module/FetchContent.html) · [CMake docs](https://cmake.org/cmake/help/latest/guide/using-dependencies/index.html)
622. [ ] Toolchain files for vcpkg and conan — [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_TOOLCHAIN_FILE.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html)
623. [ ] CPack generators — [CMake docs](https://cmake.org/cmake/help/latest/module/CPack.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cpack.1.html)
624. [ ] clang-tidy from CMake — [CMake docs](https://cmake.org/cmake/help/latest/prop_tgt/LANG_CLANG_TIDY.html) · [clang-tidy docs](https://clang.llvm.org/extra/clang-tidy/)
625. [ ] Compiler launcher and ccache — [CMake docs](https://cmake.org/cmake/help/latest/prop_tgt/LANG_COMPILER_LAUNCHER.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-properties.7.html)
626. [ ] Interprocedural optimisation — [CMake docs](https://cmake.org/cmake/help/latest/prop_tgt/INTERPROCEDURAL_OPTIMIZATION.html) · [CMake docs](https://cmake.org/cmake/help/latest/module/CheckIPOSupported.html)
627. [ ] Precompiled headers — [CMake docs](https://cmake.org/cmake/help/latest/command/target_precompile_headers.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html)
628. [ ] Unity builds — [CMake docs](https://cmake.org/cmake/help/latest/prop_tgt/UNITY_BUILD.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html)
629. [ ] Wiring sanitizers per target — [CMake docs](https://cmake.org/cmake/help/latest/command/target_compile_options.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html)
630. [ ] Test properties and fixtures — [CMake docs](https://cmake.org/cmake/help/latest/prop_test/FIXTURES_REQUIRED.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/set_tests_properties.html)
631. [ ] Test discovery with GoogleTest — [CMake docs](https://cmake.org/cmake/help/latest/module/GoogleTest.html) · [GoogleTest](https://google.github.io/googletest/primer.html)
632. [ ] ctest options — [CMake docs](https://cmake.org/cmake/help/latest/manual/ctest.1.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Testing%20and%20CTest.html)
633. [ ] Cross compiling specifics — [CMake docs](https://cmake.org/cmake/help/latest/variable/CMAKE_SYSTEM_NAME.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html)
634. [ ] Driving the build from the command line — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake.1.html) · [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html)

### Testing

635. [ ] GoogleTest — [GoogleTest](https://google.github.io/googletest/primer.html) · [CMake docs](https://cmake.org/cmake/help/latest/module/GoogleTest.html)
636. [ ] Assertions and matchers — [GoogleTest](https://google.github.io/googletest/primer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/testing_frameworks)
637. [ ] Test fixtures — [GoogleTest](https://google.github.io/googletest/primer.html) · [CMake docs](https://cmake.org/cmake/help/latest/prop_test/FIXTURES_REQUIRED.html)
638. [ ] Mocking — [GoogleTest](https://google.github.io/googletest/primer.html) · [hacking C++](https://hackingcpp.com/cpp/tools/testing_frameworks)
639. [ ] Property based and fuzz testing — [clang docs](https://clang.llvm.org/docs/SanitizerCoverage.html) · [clang docs](https://clang.llvm.org/docs/UsersManual.html)
640. [ ] Sanitizers in continuous integration — [clang docs](https://clang.llvm.org/docs/AddressSanitizer.html) · [CMake docs](https://cmake.org/cmake/help/latest/command/target_compile_options.html)

### Hardware, CPU and memory

641. [ ] NUMA and memory placement — [kernel docs](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html) · [man pages](https://man7.org/linux/man-pages/man7/numa.7.html)
642. [ ] TLB and huge pages — [kernel docs](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html) · [Algorithmica](https://en.algorithmica.org/hpc/cpu-cache/paging/)
643. [ ] Transparent huge pages — [kernel docs](https://docs.kernel.org/admin-guide/mm/transhuge.html) · [man pages](https://man7.org/linux/man-pages/man2/madvise.2.html)
644. [ ] Page faults and mmap — [man pages](https://man7.org/linux/man-pages/man2/mmap.2.html) · [kernel docs](https://docs.kernel.org/mm/page_tables.html)
645. [ ] Hardware and software prefetching — [Algorithmica](https://en.algorithmica.org/hpc/cpu-cache/prefetching/) · [Algorithmica](https://en.algorithmica.org/hpc/cpu-cache/mlp/)
646. [ ] Store buffers and memory reordering — [Preshing](https://preshing.com/20120515/memory-reordering-caught-in-the-act/) · [kernel docs](https://docs.kernel.org/core-api/wrappers/memory-barriers.html)
647. [ ] Pipelining and instruction level parallelism — [Algorithmica](https://en.algorithmica.org/hpc/pipelining/) · [Algorithmica](https://en.algorithmica.org/hpc/pipelining/throughput/)
648. [ ] Out of order execution and dependency chains — [Algorithmica](https://en.algorithmica.org/hpc/pipelining/hazards/) · [Agner Fog](https://www.agner.org/optimize/microarchitecture.pdf)
649. [ ] Branchless code — [Algorithmica](https://en.algorithmica.org/hpc/pipelining/branchless/) · [Compiler Explorer](https://godbolt.org/)
650. [ ] Code layout, loop alignment and the micro-op cache — [Algorithmica](https://en.algorithmica.org/hpc/architecture/layout/) · [Agner Fog](https://www.agner.org/optimize/microarchitecture.pdf)
651. [ ] SMT and hyper-threading contention — [kernel docs](https://docs.kernel.org/admin-guide/hw-vuln/core-scheduling.html) · [kernel docs](https://docs.kernel.org/admin-guide/cputopology.html)
652. [ ] Frequency scaling and turbo — [kernel docs](https://docs.kernel.org/admin-guide/pm/cpufreq.html) · [kernel docs](https://docs.kernel.org/admin-guide/pm/amd-pstate.html)
653. [ ] C-states and cpuidle — [kernel docs](https://docs.kernel.org/admin-guide/pm/cpuidle.html) · [kernel docs](https://docs.kernel.org/power/pm_qos_interface.html)
654. [ ] Non-temporal stores and write combining — [Algorithmica](https://en.algorithmica.org/hpc/cpu-cache/bandwidth/) · [Intel intrinsics](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
655. [ ] Memory bandwidth and cache allocation with resctrl — [kernel docs](https://docs.kernel.org/filesystems/resctrl.html) · [Algorithmica](https://en.algorithmica.org/hpc/cpu-cache/sharing/)
656. [ ] Cache associativity and 4K aliasing — [Algorithmica](https://en.algorithmica.org/hpc/cpu-cache/associativity/) · [Agner Fog](https://www.agner.org/optimize/microarchitecture.pdf)
657. [ ] Slab, arena and pool allocators — [kernel docs](https://docs.kernel.org/mm/slab.html) · [jemalloc](https://jemalloc.net/jemalloc.3.html)
658. [ ] Fragmentation and slab calcification — [kernel docs](https://docs.kernel.org/admin-guide/mm/concepts.html) · [jemalloc](https://jemalloc.net/jemalloc.3.html)
659. [ ] Cache-oblivious layout — [Algorithmica](https://en.algorithmica.org/hpc/external-memory/oblivious/) · [Algorithmica](https://en.algorithmica.org/hpc/data-structures/s-tree/)

### SIMD in depth

660. [ ] Intrinsics with immintrin.h — [Intel intrinsics](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html) · [Algorithmica](https://en.algorithmica.org/hpc/simd/intrinsics/)
661. [ ] Masking and predication — [Algorithmica](https://en.algorithmica.org/hpc/simd/masking/) · [Intel intrinsics](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
662. [ ] Shuffles, permutes and horizontal operations — [Algorithmica](https://en.algorithmica.org/hpc/simd/shuffling/) · [Algorithmica](https://en.algorithmica.org/hpc/simd/reduction/)
663. [ ] Aligned and unaligned loads — [Algorithmica](https://en.algorithmica.org/hpc/simd/moving/) · [Algorithmica](https://en.algorithmica.org/hpc/cpu-cache/alignment/)
664. [ ] SWAR, pdep and pext — [Wikipedia](https://en.wikipedia.org/wiki/SWAR) · [Intel intrinsics](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
665. [ ] SIMD parsing, simdjson style — [simdjson](https://simdjson.org/) · [arXiv](https://arxiv.org/abs/1902.08318)
666. [ ] Gather, scatter and SVE — [Intel intrinsics](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html) · [LLVM docs](https://llvm.org/docs/Vectorizers.html)

### Concurrency for low latency

667. [ ] SPSC ring buffers — [rigtorp](https://rigtorp.se/ringbuffer/) · [GitHub](https://github.com/rigtorp/SPSCQueue)
668. [ ] MPSC and MPMC queues — [GitHub](https://github.com/rigtorp/MPMCQueue) · [GitHub](https://github.com/cameron314/concurrentqueue)
669. [ ] Hazard pointers, RCU and epoch reclamation — [kernel docs](https://docs.kernel.org/RCU/whatisRCU.html) · [Preshing](https://preshing.com/20160726/using-quiescent-states-to-reclaim-memory/)
670. [ ] Seqlocks — [kernel docs](https://docs.kernel.org/locking/seqlock.html) · [GitHub](https://github.com/rigtorp/Seqlock)
671. [ ] Futexes and backoff — [man pages](https://man7.org/linux/man-pages/man7/futex.7.html) · [Preshing](https://preshing.com/20120226/roll-your-own-lightweight-mutex/)
672. [ ] Thread affinity and pinning — [man pages](https://man7.org/linux/man-pages/man2/sched_setaffinity.2.html) · [man pages](https://man7.org/linux/man-pages/man7/cpuset.7.html)
673. [ ] Shard per core, share nothing — [Seastar](https://seastar.io/shared-nothing/) · [GitHub](https://github.com/scylladb/seastar/blob/master/doc/tutorial.md)
674. [ ] Work stealing — [Wikipedia](https://en.wikipedia.org/wiki/Work_stealing) · [Wikipedia](https://en.wikipedia.org/wiki/Cilk)
675. [ ] Fibers and stackful coroutines — [Boost.Context](https://www.boost.org/doc/libs/release/libs/context/doc/html/index.html) · [Wikipedia](https://en.wikipedia.org/wiki/Fiber_%28computer_science%29)

### Linux kernel and I/O

676. [ ] System call cost and the vDSO — [man pages](https://man7.org/linux/man-pages/man7/vdso.7.html) · [man pages](https://man7.org/linux/man-pages/man2/syscall.2.html)
677. [ ] epoll and event loops — [man pages](https://man7.org/linux/man-pages/man7/epoll.7.html) · [man pages](https://man7.org/linux/man-pages/man2/epoll_wait.2.html)
678. [ ] recvmmsg and sendmmsg batching — [man pages](https://man7.org/linux/man-pages/man2/recvmmsg.2.html) · [man pages](https://man7.org/linux/man-pages/man2/sendmmsg.2.html)
679. [ ] io_uring — [man pages](https://man7.org/linux/man-pages/man7/io_uring.7.html) · [Lord of the io_uring](https://unixism.net/loti/what_is_io_uring.html)
680. [ ] io_uring queues and liburing — [man pages](https://man7.org/linux/man-pages/man2/io_uring_setup.2.html) · [Lord of the io_uring](https://unixism.net/loti/tutorial/index.html)
681. [ ] AF_XDP and XDP — [kernel docs](https://docs.kernel.org/networking/af_xdp.html) · [GitHub](https://github.com/xdp-project/xdp-tutorial)
682. [ ] eBPF — [kernel docs](https://docs.kernel.org/bpf/index.html) · [ebpf.io](https://ebpf.io/what-is-ebpf/)
683. [ ] DPDK and poll mode drivers — [DPDK docs](https://doc.dpdk.org/guides/prog_guide/overview.html) · [DPDK docs](https://doc.dpdk.org/guides/prog_guide/mempool_lib.html)
684. [ ] RDMA and InfiniBand — [kernel docs](https://docs.kernel.org/infiniband/index.html) · [GitHub](https://github.com/linux-rdma/rdma-core)
685. [ ] Zero copy with MSG_ZEROCOPY and splice — [kernel docs](https://docs.kernel.org/networking/msg_zerocopy.html) · [man pages](https://man7.org/linux/man-pages/man2/splice.2.html)
686. [ ] mmap, direct I/O and the page cache — [man pages](https://man7.org/linux/man-pages/man2/open.2.html) · [kernel docs](https://docs.kernel.org/mm/page_cache.html)
687. [ ] The path of a received packet — [Cloudflare blog](https://blog.cloudflare.com/how-to-receive-a-million-packets/) · [kernel docs](https://docs.kernel.org/networking/skbuff.html)
688. [ ] Interrupts, softirq, NAPI and coalescing — [kernel docs](https://docs.kernel.org/networking/napi.html) · [kernel docs](https://docs.kernel.org/networking/net_dim.html)
689. [ ] RSS, RPS and RFS flow steering — [kernel docs](https://docs.kernel.org/networking/scaling.html) · [kernel docs](https://docs.kernel.org/networking/multiqueue.html)
690. [ ] SO_REUSEPORT — [man pages](https://man7.org/linux/man-pages/man7/socket.7.html) · [LWN](https://lwn.net/Articles/542629/)
691. [ ] Scheduler classes and SCHED_FIFO — [man pages](https://man7.org/linux/man-pages/man7/sched.7.html) · [kernel docs](https://docs.kernel.org/scheduler/sched-rt-group.html)
692. [ ] isolcpus and nohz_full — [kernel docs](https://docs.kernel.org/timers/no_hz.html) · [kernel docs](https://docs.kernel.org/admin-guide/cpu-isolation.html)
693. [ ] cgroups and container latency — [kernel docs](https://docs.kernel.org/admin-guide/cgroup-v2.html) · [man pages](https://man7.org/linux/man-pages/man7/cgroups.7.html)
694. [ ] CPU topology and hwloc — [kernel docs](https://docs.kernel.org/admin-guide/cputopology.html) · [hwloc](https://www.open-mpi.org/projects/hwloc/)
695. [ ] PCIe, DMA and DDIO — [kernel docs](https://docs.kernel.org/core-api/dma-api-howto.html) · [DPDK docs](https://doc.dpdk.org/guides/prog_guide/perf_opt_guidelines.html)
696. [ ] Spectre mitigations and their cost — [kernel docs](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html) · [Brendan Gregg](https://www.brendangregg.com/blog/2018-02-09/kpti-kaiser-meltdown-performance.html)

### Networking

697. [ ] UDP sockets — [man pages](https://man7.org/linux/man-pages/man7/udp.7.html) · [Beej's guide](https://beej.us/guide/bgnet/html/)
698. [ ] Consistent hashing — [Wikipedia](https://en.wikipedia.org/wiki/Consistent_hashing) · [Wikipedia](https://en.wikipedia.org/wiki/Rendezvous_hashing)
699. [ ] MTU, TSO and GRO — [kernel docs](https://docs.kernel.org/networking/segmentation-offloads.html) · [kernel docs](https://docs.kernel.org/networking/checksum-offloads.html)
700. [ ] NIC hardware timestamping and PTP — [kernel docs](https://docs.kernel.org/networking/timestamping.html) · [kernel docs](https://docs.kernel.org/driver-api/ptp.html)
701. [ ] Protocol framing and varints — [GitHub](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) · [Protocol Buffers](https://protobuf.dev/programming-guides/encoding/)
702. [ ] Serialisation with FlatBuffers, Cap'n Proto and SBE — [FlatBuffers](https://flatbuffers.dev/) · [Cap'n Proto](https://capnproto.org/)
703. [ ] Backpressure and flow control — [Wikipedia](https://en.wikipedia.org/wiki/Flow_control_%28data%29) · [man pages](https://man7.org/linux/man-pages/man7/tcp.7.html)
704. [ ] Head of line blocking — [Wikipedia](https://en.wikipedia.org/wiki/Head-of-line_blocking) · [RFC](https://www.rfc-editor.org/rfc/rfc9000.html)
705. [ ] Tail at scale and hedged requests — [Google research](https://research.google/pubs/the-tail-at-scale/) · [CACM](https://cacm.acm.org/research/the-tail-at-scale/)
706. [ ] Admission control and load shedding — [Google SRE book](https://sre.google/sre-book/handling-overload/) · [Google SRE book](https://sre.google/sre-book/addressing-cascading-failures/)
707. [ ] TCP congestion control, Nagle and delayed ACK — [man pages](https://man7.org/linux/man-pages/man7/tcp.7.html) · [RFC](https://www.rfc-editor.org/rfc/rfc5681.html)
708. [ ] Multicast, QUIC and bufferbloat — [RFC](https://www.rfc-editor.org/rfc/rfc9000.html) · [Wikipedia](https://en.wikipedia.org/wiki/Bufferbloat)

### Measurement and latency

709. [ ] rdtsc and the invariant TSC — [Intel intrinsics](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html) · [kernel docs](https://docs.kernel.org/timers/timekeeping.html)
710. [ ] Clock sources and clock_gettime — [man pages](https://man7.org/linux/man-pages/man2/clock_gettime.2.html) · [man pages](https://man7.org/linux/man-pages/man7/time.7.html)
711. [ ] Latency percentiles and coordinated omission — [GitHub](https://github.com/giltene/wrk2) · [HdrHistogram](https://hdrhistogram.org/)
712. [ ] HdrHistogram — [HdrHistogram](https://hdrhistogram.org/) · [GitHub](https://github.com/HdrHistogram/HdrHistogram_c)
713. [ ] Hardware performance counters — [man pages](https://man7.org/linux/man-pages/man2/perf_event_open.2.html) · [Algorithmica](https://en.algorithmica.org/hpc/profiling/events/)
714. [ ] Top-down microarchitecture analysis — [perf wiki](https://perfwiki.github.io/main/top-down-analysis/) · [Algorithmica](https://en.algorithmica.org/hpc/profiling/)
715. [ ] Flame graphs and off-CPU analysis — [Brendan Gregg](https://www.brendangregg.com/flamegraphs.html) · [Brendan Gregg](https://www.brendangregg.com/offcpuanalysis.html)
716. [ ] bpftrace and tracepoints — [GitHub](https://github.com/bpftrace/bpftrace) · [Brendan Gregg](https://www.brendangregg.com/ebpf.html)
717. [ ] Benchmark noise and A/A runs — [Algorithmica](https://en.algorithmica.org/hpc/profiling/noise/) · [google benchmark](https://google.github.io/benchmark/reducing_variance.html)
718. [ ] Queueing theory and Little's law — [Wikipedia](https://en.wikipedia.org/wiki/Little%27s_law) · [Wikipedia](https://en.wikipedia.org/wiki/M/M/1_queue)
719. [ ] Percentile estimation, t-digest against HdrHistogram — [GitHub](https://github.com/tdunning/t-digest) · [HdrHistogram](https://hdrhistogram.org/)

### Compiler details for the hot path

720. [ ] restrict and pointer aliasing — [cppreference](https://en.cppreference.com/c/language/restrict) · [Algorithmica](https://en.algorithmica.org/hpc/compilation/contracts/)
721. [ ] Hot and cold code splitting — [clang docs](https://clang.llvm.org/docs/AttributeReference.html) · [Algorithmica](https://en.algorithmica.org/hpc/architecture/layout/)
722. [ ] Calling conventions and register pressure — [Algorithmica](https://en.algorithmica.org/hpc/architecture/functions/) · [x86-64 psABI](https://gitlab.com/x86-psABIs/x86-64-ABI)
723. [ ] BOLT post link optimisation — [GitHub](https://github.com/llvm/llvm-project/blob/main/bolt/README.md) · [LLVM docs](https://llvm.org/docs/CommandGuide/llvm-mca.html)

### Caches and data structures

724. [ ] Open addressing hash tables — [Wikipedia](https://en.wikipedia.org/wiki/Open_addressing) · [Abseil](https://abseil.io/about/design/swisstables)
725. [ ] Hash functions and xxHash — [xxHash](https://xxhash.com/) · [Preshing](https://preshing.com/20110504/hash-collision-probabilities/)
726. [ ] Timer wheels — [LWN](https://lwn.net/Articles/646950/) · [kernel docs](https://docs.kernel.org/timers/highres.html)
727. [ ] Eviction policies, LRU, CLOCK and TinyLFU — [memcached blog](https://memcached.org/blog/modern-lru/) · [arXiv](https://arxiv.org/abs/1512.00727)

### Projects to build

728. [ ] A vector clone — [cppreference](https://en.cppreference.com/cpp/container/vector) · [hacking C++](https://hackingcpp.com/cpp/std/vector)
729. [ ] An arena allocator — [cppreference](https://en.cppreference.com/cpp/header/memory_resource) · [hacking C++](https://hackingcpp.com/cpp/design/allocators)
730. [ ] A function_ref — [cppreference](https://en.cppreference.com/cpp/utility/functional/function) · [hacking C++](https://hackingcpp.com/cpp/design/function_objects)
731. [ ] A thread pool — [cppreference](https://en.cppreference.com/cpp/thread/jthread) · [Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
732. [ ] An expression evaluator with variant — [cppreference](https://en.cppreference.com/cpp/utility/variant) · [hacking C++](https://hackingcpp.com/cpp/lang/custom_type_basics)
733. [ ] A clang-tidy check — [clang-tidy docs](https://clang.llvm.org/extra/clang-tidy/) · [clang docs](https://clang.llvm.org/docs/LibASTMatchersTutorial.html)
734. [ ] An installable CMake package — [CMake docs](https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html) · [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/Installation%20Commands%20and%20Concepts.html)
735. [ ] A small intrusive linked list — [cppreference](https://en.cppreference.com/cpp/language/pointer) · [hacking C++](https://hackingcpp.com/cpp/design/node_based_data_structures)
