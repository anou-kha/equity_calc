# poker-equity

A Texas Hold'em equity calculator in C++20. Give it hands or ranges and an optional board, and it
works out how often each player wins or ties. It runs from the command line, and there's a
WebAssembly build with a small web page: https://anou-kha.github.io/equity_calc/

It enumerates every board exactly when that's cheap enough and falls back to seeded Monte Carlo
otherwise. Hand evaluation uses lookup tables (about 80-90M hands/s on one core), checked against
a simple reference evaluator on all 133M seven-card hands. Exact and Monte Carlo both run
multithreaded and give the same result for any thread count.

## Build

Needs CMake 3.20+ and a C++20 compiler.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

With Visual Studio, use `--config Release` when building and `-C Release` with ctest.

For the browser build, activate Emscripten and run
`emcmake cmake -S . -B build-wasm -DCMAKE_BUILD_TYPE=Release`, then build as above. The page ends
up in `build-wasm/site`.

## Usage

```
$ poker_cli AsKs QhQd --board Js Ts 2h
Range   Hands       Win       Tie    Equity
AsKs        1    56.06%     0.00%    56.06%
QhQd        1    43.94%     0.00%    43.94%

$ poker_cli "QQ+, AKs" random
Range      Hands       Win       Tie    Equity    95% margin
QQ+, AKs      22    79.31%     0.76%    79.70%     +/- 0.02%
random      1326    19.92%     0.76%    20.30%     +/- 0.02%
```

Ranges use the usual notation (`QQ+`, `AKs`, `ATs+`, `A5s-A2s`, `random`). Other options:
`--dead`, `--exact`, `--trials`, `--seed`, `--threads`, `--json`. See `poker_cli --help`.

`poker_bench` runs the benchmarks, and [docs/design.md](docs/design.md) explains how the pieces
work.
