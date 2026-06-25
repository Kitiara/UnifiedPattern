# Unified Pattern

A C++20 design pattern for **runtime selection of compile-time composed types**
through real multiple inheritance. The component set of an entity is chosen at
runtime through a bitmask-keyed factory, while keeping *is-a* semantics,
native `dynamic_cast`, and zero-overhead component access when the static type
is known.

This repository is the generic reference implementation: the library, example
components, and the test and benchmark suites.

## Paper

Accompanying paper - *Unified Pattern: Runtime Selection of Compile-Time Composed
Types in C++*, Aybars Köse, **submitted to the Journal of Object Technology (JOT)**.
A link will be added here once published.

## Build

```bash
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release

build\Release\Tests.exe
build\Release\Benchmarks.exe
```

Requires a C++20 compiler and CMake ≥ 3.30. GoogleTest, Google Benchmark, and
EnTT are fetched automatically.
