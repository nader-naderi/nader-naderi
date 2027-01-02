# Engineering review guide

A concise entry point for recruiters and technical interviewers. I am a C#/.NET and Unity engineer who works on gameplay and simulation systems, language tooling, and business software. Each route below links to code, recorded verification, and the limitations of what was demonstrated. This guide does not represent every historical repository as a finished commercial product.

## Choose the route relevant to the role

| Role | Start here | Look for |
|---|---|---|
| C# / backend engineering | [Expression Evaluator](https://github.com/nader-naderi/NDR-Expression-Evaluator) and [SchoolContest](https://github.com/nader-naderi/SchoolContest/tree/docs/recruiter-readme) | Language semantics, diagnostics, data integrity, authorization and test strategy |
| Gameplay / simulation | [Industrial Dispatch](https://github.com/nader-naderi/IndustrialDispatch), [Good Morning, Sestra](https://www.indiedb.com/games/good-morning-sestra-sector4) and [SquadRTS](https://github.com/nader-naderi/SquadRTS) | Gameplay systems, formations, data-driven configuration and prototype boundaries |
| C++ / native software | [Arta Engine 2D](https://github.com/nader-naderi/ArtaEngine2D) and [NDR Engine Foundry](https://github.com/nader-naderi/NDREngine/tree/foundry-v1.0.0) | State transitions, fixed timestep, ECS, native platform boundaries, headless testing |

## 0. Industrial Dispatch — AI-assisted development under verification

**Reviewer task:** inspect the deterministic dispatch simulation, JSON contract definition and input-driven playthrough. Compare the row-major and round-robin routing experiments: total throughput stayed equal, while round-robin changed the distribution between sources from 4,994/1 to 2,497/2,498 deliveries over 10,000 ticks.

- [Simulation](https://github.com/nader-naderi/IndustrialDispatch/blob/main/Simulation/DispatchWorld.cs)
- [Fair routing experiment and tradeoffs](https://github.com/nader-naderi/IndustrialDispatch/blob/main/docs/FAIR_ROUTING.md)
- [Quality checkpoint](https://github.com/nader-naderi/IndustrialDispatch/blob/main/docs/QUALITY_CHECKPOINT.md)
- [Engineering walkthrough](https://github.com/nader-naderi/IndustrialDispatch/blob/main/docs/ENGINEERING_WALKTHROUGH.md)

From a checkout with the .NET 10 SDK:

```sh
dotnet restore IndustrialDispatch.sln
dotnet test IndustrialDispatch.sln -c Release
dotnet run --project Tools/LabRunner -c Release -- --campaign Content/Assets/Levels
```

**Evidence:** [v0.7 post-merge CI](https://github.com/nader-naderi/IndustrialDispatch/actions/runs/53100442071) passed 109 tests on Windows and Linux; the packaged Linux game completed nine contracts, earning all 27 stars via scripted keyboard and mouse input. [Windows x64 package](https://github.com/nader-naderi/IndustrialDispatch/actions/runs/53100442071/artifacts/18385429793) · [Linux x64 package](https://github.com/nader-naderi/IndustrialDispatch/actions/runs/53100442071/artifacts/18385183882) (GitHub sign-in required; CI artifacts expire 1 April 2027). [Source build and play instructions](https://github.com/nader-naderi/IndustrialDispatch#play). The initial project setup and product direction were mine; later implementation was explicitly AI-assisted. Native Windows interactive/audio verification and independent human playtesting remain outstanding. This is a playable development milestone rather than a shipped commercial game.

## 1. Expression Evaluator — separate syntax from meaning

**Reviewer task:** compare `2 + 3 * 4` with `(2 + 3) * 4`. Trace how the parser's precedence rules produce different syntax trees, then follow operator binding and evaluation.

- [Lexer](https://github.com/nader-naderi/NDR-Expression-Evaluator/blob/main/Arta/CodeAnalysis/Syntax/Lexer.cs)
- [Parser](https://github.com/nader-naderi/NDR-Expression-Evaluator/blob/main/Arta/CodeAnalysis/Syntax/Parser.cs)
- [Binder](https://github.com/nader-naderi/NDR-Expression-Evaluator/blob/main/Arta/CodeAnalysis/Binding/Binder.cs)
- [Regression suite](https://github.com/nader-naderi/NDR-Expression-Evaluator/blob/main/Arta.Tests/SyntaxRegressionTests.cs)

**Run the .NET 10 CLI:** from the repository root, run `dotnet run --project NDRExpressionEvaluator.CodeAnalysis -- --demo` or `dotnet run --project NDRExpressionEvaluator.CodeAnalysis -- --eval "2 + 3 * 4" --tree`. Try `1 / 0` and `x = 1` to inspect the diagnostic exit path.

**Evidence:** [27 passing syntax and evaluation checks on Windows and Linux, exact published CLI output, and diagnostic smoke tests](https://github.com/nader-naderi/NDR-Expression-Evaluator/actions/runs/53024423405) on merged main at commit b84df80. [Windows demo](https://github.com/nader-naderi/NDR-Expression-Evaluator/actions/runs/53024423405/artifacts/18354876380) · [Linux demo](https://github.com/nader-naderi/NDR-Expression-Evaluator/actions/runs/53024423405/artifacts/18353263284) (requires .NET 10 runtime; artifacts subject to retention). [Merged implementation](https://github.com/nader-naderi/NDR-Expression-Evaluator/pull/3). Names and assignments are deliberately unsupported with diagnostics; this is an expression-only educational prototype, not a production language.

## 2. Arta Engine 2D — state-machine safety and native startup

**Reviewer task:** follow the update loop and deferred state transitions. Consider why structural mutation during active callbacks can invalidate assumptions about the current state.

- [Application loop](https://github.com/nader-naderi/ArtaEngine2D/blob/master/SFML/Game.cpp)
- [State machine](https://github.com/nader-naderi/ArtaEngine2D/blob/master/SFML/StateMachine.cpp)
- [State-machine regression test](https://github.com/nader-naderi/ArtaEngine2D/blob/master/tests/state_machine.cpp)

With a C++17 compiler in a checkout:

```sh
g++ -std=c++17 -Wall -Wextra -Werror -I SFML SFML/StateMachine.cpp tests/state_machine.cpp -o state_machine_tests
./state_machine_tests
```

**Evidence:** [passing state-machine suite, Windows Release x86 compilation, Linux SFML application startup on commit 6ce979f](https://github.com/nader-naderi/ArtaEngine2D/actions/runs/52946287539). The Linux GUI was observed through a bounded virtual-display startup smoke, not a comprehensive gameplay or Windows GUI test.

## 3. NDR Engine Foundry — deterministic native systems

**Reviewer task:** compare the fixed-step headless kernel with the Windows rendering sandbox. Trace how simulation state, job boundaries, and render snapshots separate computation from presentation.

- [Architecture overview](https://github.com/nader-naderi/NDREngine/blob/foundry-v1.0.0/docs/ARCHITECTURE.md)
- [Core tests](https://github.com/nader-naderi/NDREngine/blob/foundry-v1.0.0/tests/core_tests.cpp)
- [Verification script](https://github.com/nader-naderi/NDREngine/blob/foundry-v1.0.0/tools/verify.sh)

On Linux, check out `foundry-v1.0.0` and run:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
bash tools/verify.sh --sanitizers
```

**Evidence:** [CI on c08f20c](https://github.com/nader-naderi/NDREngine/actions/runs/52945894999) passed Linux core/headless tests and sanitizer checks, and Windows Debug/Release CMake builds including the sandbox executable plus 2/2 tests each. Interactive D3D11 rendering and hardware frame-rate measurements are not verified. The Foundry branch is a modern foundation distinct from the historical default branch.

## 4. SquadRTS — historical Unity architecture

**Reviewer task:** review the 2023 squad prototype's unit, formation and command boundaries before considering the later testability work. Start at the [overview](https://github.com/nader-naderi/SquadRTS) which distinguishes the source branch from the testability branch.

**Evidence:** [7 structural checks passed](https://github.com/nader-naderi/SquadRTS/actions/runs/52940258075); seven Unity Edit Mode tests exist but have not been executed inside Unity. The repository is not a playable build or a shipped game.

## 5. SchoolContest — business software and deployment discipline

**Reviewer task:** examine requirements for immutable contest snapshots, per-contest authorization, timed workflows, and transactional persistence. Follow [architecture and verification documentation](https://github.com/nader-naderi/SchoolContest/tree/docs/recruiter-readme). Any running tests must use an isolated disposable database, never the live service or student data.

This repository demonstrates application architecture and verification design. [Historical CI on 06fb47c](https://github.com/nader-naderi/SchoolContest/actions/runs/50459222772) passed. It is not a claim of security certification, current live availability or independently verified production uptime. No deployment or production audit was performed for this guide.

## Evidence policy

- Test claims point to exact dated CI runs, not a badge alone. Documentation-only commits may follow the verified source commits.
- Historical source, later AI-assisted hardening and generated examples are different things. I distinguish them and can explain the decisions, tests and remaining trade-offs.
- I do not publish client data or private repositories as a condition of review. Private work is available for a permission-scoped walkthrough where appropriate.
- Current development progress is available through [Good Morning, Sestra on IndieDB](https://www.indiedb.com/games/good-morning-sestra-sector4). Contact me on [LinkedIn](https://www.linkedin.com/in/nader-naderi-87baba190/) for a focused technical conversation.

*Evidence links checked 31 December 2026.*
