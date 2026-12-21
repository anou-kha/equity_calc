# poker-equity

A Texas Hold'em equity calculator in C++20. You give it two or more hands or ranges, plus a board
if there is one, and it tells you how often each one wins or ties.

It has a command-line tool and a WebAssembly build that runs in the browser:
https://anou-kha.github.io/equity_calc/

## How it works

If there are few enough possible boards, it goes through all of them. Otherwise it runs a Monte
Carlo simulation with a fixed seed, so the same command always gives the same numbers, and reports
a 95% margin of error.

Hands are scored with lookup tables, at about 80-90 million 7-card hands per second on one core.
The tables are built from a slower, simpler evaluator, and the tests check that the two agree on
all 133 million 7-card hands. Both modes can use several threads, and the result is the same for
any thread count.

[docs/design.md](docs/design.md) goes into more detail.

## Building

You need CMake 3.20 or newer and a C++20 compiler.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

With Visual Studio, add `--config Release` to the build command and `-C Release` to ctest.

The browser version needs Emscripten. Configure with
`emcmake cmake -S . -B build-wasm -DCMAKE_BUILD_TYPE=Release` and build the same way; the page
ends up in `build-wasm/site`.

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

Ranges use the usual notation: `QQ+`, `AKs`, `ATs+`, `A5s-A2s`, `random`. The other options are
`--dead`, `--exact`, `--trials`, `--seed`, `--threads` and `--json`; `poker_cli --help` explains
them. `poker_bench` runs the benchmarks.
