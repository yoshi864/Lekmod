# LekMod on macOS

This folder builds LekMod's game core for the Mac version of Civilization V (Aspyr, from Steam) and installs LekMod there. Mac players can then play LekMod games with Windows players.

The Windows sources aren't forked or rewritten. The build compiles the same `CvGameCoreDLL_Expansion2` sources the Windows build uses. A few incompatibilities are handled at build time, in `compat/`.

## Installing (Mac players)

You need:

- Civilization V from Steam on macOS (Aspyr 1.4.2, build 180925), with Brave New World. Apple Silicon and Intel Macs both work.
- Apple's command line tools, for `python3` and the compiler. Run `xcode-select --install` once if you don't have them.
- To play with Windows players, the [Civ5 Crossplay Fix](https://github.com/yoshi864/civ5-crossplay-fix).

Then, in Terminal, with the game closed:

```sh
git clone --depth 1 https://github.com/EnormousApplePie/Lekmod.git
cd Lekmod
python3 LEKMOD_DLL/mac/build.py        # about a minute
python3 LEKMOD_DLL/mac/install.py      # add --eui if you use EUI
```

This installs LekMod into `Assets/DLC` and Lekmap into `Assets/Maps`, inside the app bundle. It's the same layout the Windows installer produces.

To update, pull the new version and run both commands again.

To remove LekMod and put back Aspyr's original game core:

```sh
python3 LEKMOD_DLL/mac/install.py --uninstall
```

## How it works

**Loading.** The Mac executable only loads the game core bundled in the app (`Contents/MacOS/libCvGameCoreDLL_Expansion2_DLL.dylib`). It can't load one from a DLC folder the way Windows does. So `install.py` replaces the bundled game core and keeps a backup of Aspyr's original. On Windows, LekMod's DLL runs whenever LekMod is installed, because DLC folders are always active, so the behaviour is the same.

**Compiling.** Aspyr compiled the game with clang for 64-bit macOS, while LekMod is written for 32-bit MSVC 2008. `build.py` copies the sources to `build/stage`, applies `compat/fixups.py` and compiles them with clang in MSVC-compatibility mode. Every source file includes `compat/prelude.h` before anything else.

What the compat layer handles:

| Area | Problem | Fix |
|---|---|---|
| Windows APIs | The headers aren't available on macOS | `compat/*.h` provide the small part the game core uses |
| Integer sizes | Windows `long` is 32-bit and macOS `long` is 64-bit. Random seeds, saves and network data depend on the Windows size | `long` becomes `int` in game core code (fixups `llp64-*`) |
| Sorting | `std::sort` orders equal elements differently in each standard library, which desyncs multiplayer | MSVC 2008's algorithm is used instead (`compat/msvc_sort.h`) |
| Floating point | Some compiler optimisations change results | They're turned off to match MSVC (`-ffp-contract=off`, `-fwrapv`) |
| Aspyr's object layouts | The game executable and game core share some objects | Their layouts are rebuilt to match Aspyr's, including one extra interface method Aspyr added (`compat/aspyr_abi.cpp`, `compat/abi_checks.cpp`) |
| MSVC-only C++ | Code that MSVC 2008 accepted but clang rejects, mostly in Firaxis' FireWorks headers | Exact-text fixups, listed with reasons in `compat/fixups.py` |

Every fixup states how many times it must match. If a LekMod change moves the code a fixup expects, the build stops and names the fixup, instead of quietly skipping it.

**Checking.** After linking, `build.py` checks the result against Aspyr's binaries using files in `reference/`, so CI doesn't need the game:

- Every engine symbol the game core imports must be one the executable exports (`aspyr_exe_exports.txt`).
- Every class the executable calls into must have the same number of virtual functions as in Aspyr's game core (`aspyr_vtables.json`, made with `vtables.py --dump`). A mismatch would send calls to the wrong function.

Aspyr's final Mac release won't change, so these files don't need updating.

**Lua.** Aspyr's `Network.HttpRequest` crashes the game. The installer writes `Lua/Utilities/LekmodPlatform.lua`, and `LekmodVersion.IsMac()` reads it so the main menu skips the online version check.

## CI

`.github/workflows/mac.yaml` builds and checks the game core on a macOS runner whenever `LEKMOD_DLL` changes. The dylib is uploaded as an artifact.

## Testing

### How we test

The goal is a Mac game core that plays **exactly** like the Windows DLL, since multiplayer only works if both sides compute the same game. So we don't test by playing and watching for desyncs; we make both machines play the same AI-only game and compare everything they compute.

- **Machines.** An Apple Silicon Mac running this build, and a Windows machine (a Windows 11 PC, later a Windows 11 VM) running LekMod's Windows DLL. The Windows DLL is either the shipped v35.4 DLL or one built by LekMod's own CI from the same commit as the Mac build.
- **Harness.** A small Lua harness is added to the test installs only (hooked into the main menu and `InGame.lua`). It sets up a game from a config (map script, size, speed, era, difficulty, civs, city-states, options, seed) and hands every seat to the AI (`Game.SetAIAutoPlay`, with a reserved observer slot). It plays N turns, then quits. Map and sync seeds are fixed (`MapRandSeed`/`SyncRandSeed` in `config.ini`).
- **What we compare, per game:**
  - **Every synchronised random number.** With `RandLog=5`, the game writes each sync roll to `RandCalls.csv`: turn, slice, range, value and the reason string ("AI Patrol", "Grand Strategy AI: GS rand roll." and so on). Any difference in game logic shows up here within a turn or two, and the reason string names the code.
  - **A snapshot per player per turn.** Score, gold and gold per turn, science, culture, faith, techs, policies, happiness, military might, city and unit counts, and hashes of every unit (type, position, damage) and every city (position, population, food and production stored).
- **Diagnosing a divergence.** We replay the game on both machines with detail logging. That adds every unit's ID, position, moves, activity, AI type and damage, every city's yields, and each player's gold breakdown, every turn. Where needed we add LekMod's AI logs too. The first differing line usually points at one function.
- **Crashes** are diagnosed from Windows minidumps (symbolised with the shipped PDB), from macOS crash reports, and by replaying the game deterministically under lldb.
- **Mac-only memory bugs** are found by building the Mac core with stack and heap poisoning (`-ftrivial-auto-var-init=pattern`, freshly allocated memory filled with a pattern). That turns "reads garbage" into a reproducible difference, which we then bisect by source file and by variable.

### Test matrices

- **Matrix-50 (quick games):** 25 games covering all 114 LekMod civs (each twice) and every Lekmap map script, at multiplayer settings.
- **Deity matrix (long games):** the same 25 games at Deity, played to the late game. That's 220 to 400 turns, up to 21 civs plus city-states on Huge maps, and about 1,000 units at peak. These games exercise far more AI and late-game code, and take 1 to 5 hours each.
- **Modifier matrix:** 25 new Deity games with the same maps, lengths and civ variety (fresh seeds and civ groupings), testing every game option. The Deity matrix only ever changed nine options, so most of LekMod's option-gated code never ran. Here, each of 56 options is set away from its default in exactly two games, 4 or 5 per game. That covers every option LekMod adds (no combat randomness, alternative golden ages, spoils of war, no destructive recapture, AI XP cap, the AI handicap and "gimp" options, tech/scientist/policy saving rules, fast hand, first move, turn timers and more), every base-game option, and sequential and hybrid turns. Options that cancel each other out are never dealt to the same game, and only setup-screen-only options are left out. Each Lekmap game also has five of its map options changed (world age, rainfall, resources, natural wonders and so on).
- **Team matrix:** 12 Deity games with civs in permanent teams: 2 to 10 teams of 2 to 8 civs, from 6 to 21 civs, on Standard, Large and Huge maps. Team play runs shared-tech, shared-war and team-diplomacy code that free-for-all games never touch. The games also cover always-war, raging barbarians, simultaneous turns, a Medieval start and a mix of Lekmap and base-game map scripts.

From the modifier matrix on, each machine runs its own games: a runner on the Mac (under launchd) and one inside the Windows VM (a scheduled task) plays the matrix locally. It replays any game interrupted by a crash or reboot, and keeps results until the Mac fetches and compares them. So the two machines don't need to stay connected.

## Status (2026-12-07)

- **The Mac's main crash is fixed (`b3c4c6f`).** It was the crash in the executable's unit-graphics code that hit about one long LekMod game in eight. The cause turned out to be an out-of-bounds write in the game core (below), not the executable. All seven games it had crashed (Deity g02 and g12, modifier m02, m12 and m23, team t07 and t10) were replayed with the fix on both machines:
  - **Every game reached its final turn** on the Mac and on Windows (175 to 300 turns, on Standard and Huge maps).
  - **Every game is identical** on both machines: every snapshot and every sync roll, 4.79 million sync rolls in all.

- **Team matrix (Mac build vs Windows CI DLL from the same code): no divergences left.**
  - **Identical, end to end (9 games).**
  - **Identical up to a Mac-only crash (2 games):** t07 and t10 hit the unit-graphics crash (fixed since: `b3c4c6f`).
  - **Diverged, then fixed (1 game):** t11 (16 civs in two teams, Huge Pangaea, raging barbarians) diverged at turn 203, when the AI picked a different attack target. The cause was a LekMod bug in kill yields (`b694eed`, below). Georgia earned 8 more Golden Age points on Windows at turn 149, so its Golden Age started a turn earlier. With the fix, t11 is identical on both machines through turn 220: 7,668 snapshots and 818,190 sync rolls.

- **Modifier matrix (Mac build `5f5cd1b` vs Windows CI DLL from the same code): no divergences.**
  - **Identical, end to end (21 games).** Every snapshot and every sync roll matched: 15.2 million sync rolls across the matrix, up to 1.6 million in a single game.
  - **Identical up to a Mac-only crash (4 games):** m02, m12 and m23 hit the unit-graphics crash (fixed since: `b3c4c6f`), and m14 hit a crash in the executable's UI drawing (below). The game state matched Windows right up to each crash.
  - **All 56 options** ran in two compared games each, without a single Mac-versus-Windows difference.

- **Matrix-50:** 24 of 25 games identical on Mac and Windows: every snapshot and every sync roll, over 600,000 rolls in all. The 25th (g05) differs because of a Windows-side bug: the Windows DLL itself gives different results for that game depending on stack layout (see `bRandPassed` below). The Mac matches one of the two Windows outcomes.
- **Deity matrix (Mac build vs Windows CI DLL, both from `17401c1`):**
  - **Identical, end to end (17 games):** g01, g03, g05, g07, g08, g09, g13, g14, g15, g17, g18, g19, g20, g21, g22, g23, g24. The largest are over a million sync rolls each.
  - **Identical up to a crash (4 games):**
    - g16 hit the build-queue bug on both machines (fixed since: `a48f973`).
    - g11 hit the airlift-city crash on the Mac (fixed since: `fc8a139`).
    - g02 and g12 hit the Mac-only unit-graphics crash (fixed since: `b3c4c6f`).
  - **Diverged (1 game):** g25 at turn 181, from an uninitialised read on the Windows side. Fixed since (`5f5cd1b`, below): with the fix, g25 is identical on both machines (2,581 snapshots, 200,271 sync rolls, through turn 186).
  - **Also identical up to a stop:**
    - g06 matched for 1.17 million sync rolls, up to a silent Mac exit at turn 291. It didn't reproduce on replay, which played straight past.
    - g04 matched for 583,000 rolls, up to a silent Windows exit at turn 169 (old DLL, no crash dump). That's probably the build-queue bug, which the Mac build already had fixed.
  - **Not compared:** g10 never launched on the Mac ("Failed to Load database").

## What testing has found

### Bugs in LekMod (all platforms), fixed on this branch

| Commit | Bug | Effect |
|---|---|---|
| `18be0f7` | `CvPlayerCulture::GetInfluencePerTurn` uses the capital without checking for one | Crash at end of turn when a player has no capital (turn 0 on crowded maps, or after losing it) |
| `fc8a139` | Same pattern in `IsTestCityStrategy_GoodAirliftCity`, and in goody-hut distances to city-state capitals | Crash in long games once a civ survives losing its capital |
| `a48f973` | `CvCity::popOrder` deletes its order after the completion work, which can empty or move the queue; the delete then wraps the queue size from 0 to 0xFFFFFFFF | Crash in `pushOrder`/`popOrder` on Windows, crash or hang on the Mac, in AI Deity games past turn ~170 |
| `623ff98` | `CvGameTrade::CreateTradeRoute` adds a route whose yields aren't initialised, and they're read before being set | One-turn garbage gold (for example -1,071,000 gold per turn), different on every machine. This was the main cause of Deity divergences. |
| `7cababc` | `CvDiplomacyAI::DoRequest` reads an uninitialised `bRandPassed` | Phantom failed diplomacy requests. Depends on stack layout, so two **Windows** players can desync here too. |
| `590fba6` | `m_CurrentIndex = m_CurrentIndex++` (unsequenced) in city specialization | MSVC advances the index and clang doesn't, so every production subtype becomes Military Training on other compilers |
| `4980990` | `m_bCanChooseReformationBelief` not reset in `CvPlayer::reset()` | A free Reformation belief from leftover memory |
| `349f377` | Dangling `const char*` from temporary `CvString`s (Great People names, state religion name, Lua `GetScriptData`) | Garbage or empty Great People names, wrong Great Works, crashes when logging |
| `826af6a` | `viApproachWeights[NO_MINOR_CIV_APPROACH]` (index -1) in `GetBestApproachTowardsMinorCiv` | Harmless out-of-bounds read on 32-bit Windows; crash on 64-bit |
| `2765ffc`, `4420656` | `getTechInfo(NO_TECH)` from `CvUnit::upgradePrice`, and other unchecked info getters | Same pattern: a harmless read at index -1 on Win32, a crash on 64-bit |
| `db7c08b` | New Zealand Lua passes `GetOverflowResearch()` as a tech ID | Out-of-bounds write and crash when nothing is being researched |
| `5f5cd1b` | `CvCityStrategyAI`'s yield deltas are only initialised under `AUI_WARNING_FIXES` (off), and only computed at the start of worker tasking | For a city captured or founded that turn, `ScorePlot` weighs worker builds with heap garbage, so workers choose differently on every machine. Found as g25's divergence: a worker's oil well scored 4× higher on the Mac (zeros) than on Windows (garbage) right after Palmyra captured Edessa. |
| `b694eed` | `CvUnit::setHasPromotion` rewrites every era flag of the kill-yield promotions on any promotion change, so a later promotion (a level-up, say) clears them. Units with no prerequisite tech (Warriors, Scouts) have era -1, which indexes the flags out of bounds. | Georgia's Tsikhe units (Golden Age points from kills) stop earning anything after their next promotion, on every platform. Only a kill of an era-less unit still paid out, and only where the read at index -1 happened to hit a set bit, as it did on Windows in t11. |
| `b3c4c6f` | `CvUnit::GeneratePath` flags the node after an invisible one with `if (uiIndex < (m_kLastPath.size() - 2))`. `size()` is unsigned, so for a one-node path the test wraps and the flag (bit 1) goes past the end of the 16-byte path buffer. Firaxis's code, unchanged in LekMod. | The bit lands in whatever the engine's shared memory pool placed next. On Windows that's usually harmless. On the Mac it's often an animated unit model's list of state machines: one pointer gains 2, and the executable crashes in its unit-graphics code, about one long LekMod game in eight. Found by watching the corrupted pointer with a hardware watchpoint, then confirmed by logging every pool allocation and free in the process. |

### Differences between MSVC 2008 and clang, fixed in the Mac build

| Commit | Difference | Fix |
|---|---|---|
| `a6d6a92` | MSVC 2008's x87 code keeps float intermediates in double precision | `-ffp-eval-method=double` plus a few casts |
| `bd0c55e` | MSVC picks `<cmath>`'s float overloads and rounds their arguments to float | Fixups that round those arguments the same way |
| `7bb1795` | Members never initialised by constructors | A zero-filling `operator new` for the game core, so they start at 0 every time |
| `16e8a18`, `17401c1` | Reads at index -1 that 32-bit Windows tolerates | Mac reads what Windows reads |
| `dfe6be6` | The executable's net-message debug formatter crashes on `%` in names | Net-message debug text kept away from it |

Two Lekmap issues also turned up, not fixed here:
- `LekmapPangaeaFractalv6.3.lua` and `LekmapPangaeaRectangularv4.lua` never finish generating at Huge size. They only accept a map whose biggest landmass holds all the land.
- `LekmapTeamerMapLegacy.lua` includes `HBMapGeneratorMirrored`/`HBFeatureGeneratorMirrored`, which aren't shipped, so it fails to load on both platforms.

## What we're working on

- **Mac-only UI drawing crash (m14).** The executable's UI renderer collects each frame's draw commands in a fixed-capacity list, and calls `abort()` when the list is full. It happened once in a matrix game, on a Small map with about 840 units, most of them on screen at once. Zooming all the way out on a late-game Standard map (g12, turn 171) triggers it too. It's a limit in the executable, not something the game core does wrong; a fix would be a patch to the Mac executable, like the existing Crossplay Fix patch.
- **Unmodded Civ V on the Mac, for comparison.** We ran Deity AI games without LekMod (base-game civs and maps, 6 to 20 civs, the same test setup), to tell the executable's own problems from LekMod's.
  - **With Aspyr's game core, 6 of 10 games crashed** before the end (turns 77 to 217), all at the same instruction in Aspyr's core. A team lookup for an invalid player index returns no team (-1), and the core then calls into the team slot just before the start of the teams array.
  - **With a game core built from Firaxis's SDK source** (same Mac build tooling as LekMod's), **all 20 games reached the end**, including those 10. So those crashes are bugs in Aspyr's build of the game core, which every Mac player has, and LekMod's core doesn't share them.
  - The unit-graphics crash didn't happen in those 20 games either. Its bug (`b3c4c6f`) is in the unmodded code too, but it needs a one-node path to an invisible plot to be placed just before an animation list, and LekMod's AI evidently reaches that far more often.
- **Multiplayer:** LAN games between a Mac and a Windows PC on this build, played by hand.
- **Mac launch failure** ("Failed to Load database"): occasionally a game won't start on the Mac, even with a fresh database cache. It isn't tied to the game setup: g10, m13 and m22 each failed three times in a row, then launched first time when retried.

The test harness and tools (`suite.py`, the runner, the Lua harness, matrix generators, poison builds and bisection) live in a separate repository for now. They can be added here if that's useful.

## Is this AI-made?

Yes. Yoshi Hemzal set the strategy for the reverse engineering, the comparisons between the game versions, and the test setup, and did the multiplayer testing on two machines. [Claude](https://claude.ai) (Anthropic) carried out that strategy and wrote the code and tests.
