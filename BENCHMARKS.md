# Benchmarks

## Season 2027-01 hill climbing on SeaRobots 0.1.5

The first two retained changes expand the launch window from 2.9 km / 185 seconds to
3.6 km / 220 seconds and begin torpedo evasion at 2.5 km instead of 1 km. A third adds
torpedo cruise control: thrust below 22.0 m/s, coasting above 22.05 m/s, and continuous
power inside 250 m. A fourth reduces cruise fin limits beyond 1 km, retaining full rudder
for sharp turns, full planes for terrain climbs, and full limits inside 1 km. A fifth keeps
distant weapon alerts active during the 18 seconds after a launch, suppressing only bow echoes
inside 1 km. A sixth estimates vertical motion from active fixes inside 700 m, bounded to
3 m/s with a 12-second decay, and adds up to six seconds of depth lead. A seventh narrows the
cruise band to 22.0–22.01 m/s. The retained controllers passed
the league's API-only compiler, bytecode scanner, and guarded smoke tests. The six existing
JUnit tests also passed. Opponents were black boxes; diagnostic tooling records private
estimates only for Sol and its own weapons.

Each result below covers all 15 pool opponents, alternating spawn slots, with a 120-minute
cap. Evaluation maps were kept separate from tuning maps. Score counts a draw as half a win.
The evaluation masters differ, so each candidate is compared with its own paired baseline.

| Seed set | Controller | Wins | Losses | Draws | Score |
|---|---|---:|---:|---:|---:|
| Tuning `5ea202701`, 8/opponent | Starting `7a3a885` | 71 | 30 | 19 | 67.1% |
| Tuning `5ea202701`, 8/opponent | Earlier firing `81b2d1f` | 80 | 14 | 26 | 77.5% |
| Tuning `5ea202701`, 8/opponent | Earlier firing and evasion | 83 | 18 | 19 | 77.1% |
| Tuning `20270161`, 8/opponent | Earlier firing `81b2d1f` | 75 | 20 | 25 | 72.9% |
| Tuning `20270161`, 8/opponent | Earlier firing and evasion | 79 | 19 | 22 | 75.0% |
| Evaluation `61e70101`, 16/opponent | Starting `7a3a885` | 126 | 72 | 42 | 61.3% |
| Evaluation `61e70101`, 16/opponent | Earlier firing `81b2d1f` | 136 | 49 | 55 | 68.1% |
| Evaluation `61e70102`, 16/opponent | Earlier firing `81b2d1f` | 136 | 55 | 49 | 66.9% |
| Evaluation `61e70102`, 16/opponent | Earlier firing and evasion | 154 | 49 | 37 | 71.9% |
| Tuning `5ea202701`, 8/opponent | Cruise control | 88 | 14 | 18 | 80.8% |
| Tuning `20270161`, 8/opponent | Cruise control | 89 | 15 | 16 | 80.8% |
| Evaluation `61e70103`, 16/opponent | Earlier firing and evasion `b3690e7` | 166 | 48 | 26 | 74.6% |
| Evaluation `61e70103`, 16/opponent | Cruise control | 175 | 38 | 27 | 78.5% |
| Overall `61e70104`, 16/opponent | Starting `7a3a885` | 133 | 62 | 45 | 64.8% |
| Overall `61e70104`, 16/opponent | Retained controller `8588285` | 162 | 32 | 46 | 77.1% |
| Tuning three masters, 480 fixtures | Cruise control `8588285` | 349 | 64 | 67 | 79.7% |
| Tuning three masters, 480 fixtures | Gentler cruise steering | 357 | 64 | 59 | 80.5% |
| Evaluation `61e70106`, 16/opponent | Cruise control `8588285` | 168 | 43 | 29 | 76.0% |
| Evaluation `61e70106`, 16/opponent | Gentler cruise steering | 173 | 35 | 32 | 78.8% |
| Overall `61e70107`, 32/opponent | Starting `7a3a885` | 264 | 129 | 87 | 64.1% |
| Overall `61e70107`, 32/opponent | Gentler steering `3edb8ca` | 335 | 68 | 77 | 77.8% |
| Tuning two masters, 240 fixtures | Gentler steering `3edb8ca` | 179 | 29 | 32 | 81.3% |
| Tuning two masters, 240 fixtures | Distant alerts after launch | 183 | 28 | 29 | 82.3% |
| Evaluation `61e70108`, 16/opponent | Gentler steering `3edb8ca` | 170 | 38 | 32 | 77.5% |
| Evaluation `61e70108`, 16/opponent | Distant alerts after launch | 176 | 37 | 27 | 79.0% |
| Tuning two masters, 240 fixtures | Vertical motion | 182 | 26 | 32 | 82.5% |
| Evaluation `61e70109`, 32/opponent | Distant alerts `e3430b3` | 358 | 60 | 62 | 81.0% |
| Evaluation `61e70109`, 32/opponent | Vertical motion | 363 | 54 | 63 | 82.2% |
| Overall `61e7010e`, 32/opponent | Starting `7a3a885` | 271 | 121 | 88 | 65.6% |
| Overall `61e7010e`, 32/opponent | Vertical motion `45a1ca7` | 362 | 59 | 59 | 81.6% |
| Replication `61e7010f`, 64/opponent | Distant alerts `e3430b3` | 694 | 130 | 136 | 79.4% |
| Replication `61e7010f`, 64/opponent | Vertical motion `45a1ca7` | 706 | 130 | 124 | 80.0% |
| Tuning two masters, 240 fixtures | Narrower cruise band | 183 | 20 | 37 | 84.0% |
| Evaluation `61e7010a`, 16/opponent | Vertical motion `45a1ca7` | 176 | 35 | 29 | 79.4% |
| Evaluation `61e7010a`, 16/opponent | Narrower cruise band | 185 | 25 | 30 | 83.3% |

In the second evaluation, the earlier-evasion candidate hit with 313 of 1,242 torpedoes and
won 146 matches by torpedo kill. Seven losses were classified by the runner as deaths or
forfeits without an enemy torpedo kill. Maximum controller CPU was 3,953 ms per match,
against the 30,000 ms league allowance. Fable remained a difficult matchup: 1 win, 12 losses,
3 draws. These results measure this pool and these maps, rather than guaranteeing a season rank.

In the third evaluation, cruise control increased hits from 302/1,304 to 361/1,270 and
torpedo kills from 142 to 157. Maximum controller CPU was 3,656 ms, and two losses were
classified as deaths without an enemy torpedo kill. Restoring continuous power inside 700 m,
or waiting until 50 m, scored below the selected 250 m setting on tuning maps. A fuel-reserve
condition also scored below the simpler speed controller.

The overall comparison froze the starting and retained controllers before running a fourth
unused evaluation master. Across 240 paired fixtures, the retained controller gained 29 wins,
lost 30 fewer matches, and drew once more: a 12.3 percentage point score improvement.
Maximum controller CPU was 4,187 ms, with an average of 845 ms per match. Both artifacts
were compiled against the same 0.1.5 API and ran with league limits.
The retained controller had no forfeits; one win came by opponent forfeit. Its 46 draws
comprised 27 mutual kills and 19 timeouts.

Steering tuning covered masters `5ea202701`, `20270161`, and `20270162`, with 8, 8, and
16 games per opponent. The frozen steering candidate then gained five wins and lost eight
fewer matches on evaluation master `61e70106`, a 2.7 percentage point score improvement.
Hits rose from 344/1,246 to 364/1,241, and torpedo kills from 151 to 161. Both variants had
six losses without an enemy torpedo kill. The runner recorded one boundary forfeit for
each side, both in games it scored as Sol wins. The candidate's maximum controller CPU was
3,328 ms. A longer patrol interval improved tuning scores but regressed on evaluation
master `61e70105` and was rejected.

Restricting the bow-echo filter to nearby weapons improved both original tuning masters.
On fresh evaluation master `61e70108`, it gained six wins, lost once fewer, and drew five
fewer times, a 1.5 percentage point score improvement. Torpedo kills rose from 155 to 161
despite hits falling from 356/1,220 to 355/1,228. There were no forfeits on either side;
the 27 draws comprised 14 mutual kills and 13 timeouts. Two losses occurred without an
enemy torpedo kill. Maximum controller CPU was 3,281 ms, averaging 689 ms per match.

A larger overall comparison froze `3edb8ca` and the starting controller on 480 fresh paired
fixtures. The four-change artifact gained 71 wins, lost 61 fewer games, and drew ten fewer:
a 13.75 percentage point score improvement. Of the pairs, 121 improved, 39 worsened, and
320 stayed the same. A paired bootstrap within each opponent, with 10,000 replicates,
gave a 95% interval of 10.6 to 16.9 percentage points for these maps and this fixed pool.
The fifth change was evaluated separately on master `61e70108`.

In that larger comparison, hits rose from 658/2,182 to 716/2,466 and torpedo kills from
235 to 309. The improved artifact had no forfeits; two wins came by opponent forfeit.
Its 77 draws comprised 42 mutual kills and 35 timeouts, with two losses without an enemy
torpedo kill. Maximum controller CPU was 6,390 ms, averaging 826 ms per match.

Vertical-motion tuning gained 0.21 score points over the alert controller across the two
original masters. On 480 fresh fixtures it gained five wins, lost six fewer games, and drew
once more: a 1.15 percentage point score improvement. Hits increased from 751/2,492 to
782/2,469, and torpedo kills from 341 to 346. Of the pairs, 38 improved, 25 worsened, and
417 stayed the same. The incremental effect remains uncertain: its paired bootstrap 95%
interval was -1.0 to 3.3 percentage points.

That candidate recorded one boundary forfeit loss and one win by opponent boundary forfeit.
Its 63 draws comprised 33 mutual kills and 30 timeouts, with three losses without an enemy
torpedo kill. Maximum controller CPU was 3,984 ms, averaging 790 ms per match. League
preflight and all six JUnit tests passed on the exact evaluated source snapshot.

Another 480-fixture comparison froze the six-change controller `45a1ca7` against the
starting controller on master `61e7010e`. It gained 91 wins, lost 62 fewer games, and drew
29 fewer: a 15.94 percentage point score improvement. Of the pairs, 125 improved, 25
worsened, and 330 stayed the same. The paired bootstrap 95% interval was 12.8 to 19.2
percentage points. Hits increased from 664/2,151 to 759/2,476 and torpedo kills from
241 to 334. Maximum controller CPU was 3,453 ms, averaging 760 ms per match.

That comparison included one own boundary forfeit loss, two wins by opponent boundary
forfeit, and one win by opponent CPU forfeit. Its 59 draws comprised 35 mutual kills and
24 timeouts; three losses occurred without an enemy torpedo kill. This establishes the
combined improvement on another map set; it does not isolate the sixth change's effect.

The larger vertical-motion replication covered 960 paired fixtures on `61e7010f`. It
gained 12 wins with unchanged losses and 12 fewer draws, a 0.625 percentage point score
improvement. Combining the two preselected evaluation sets gives 1,069 wins, 184 losses,
187 draws versus 1,052 wins, 190 losses, 198 draws: a 0.80 percentage point score gain
across 1,440 fixtures. Its paired bootstrap 95% interval is -0.5 to 2.1 percentage points,
so the incremental effect remains uncertain despite both sets improving.

Narrowing the cruise band improved the two tuning masters by 1.46 score points. On fresh
master `61e7010a`, it gained nine wins, lost ten fewer matches, and drew once more: a
3.96 percentage point score gain. Of the pairs, 23 improved, 12 worsened, and 205 stayed
the same; the paired bootstrap 95% interval was 0.8 to 7.1 percentage points. Hits rose
from 362/1,238 to 410/1,192 and torpedo kills from 164 to 176. All 15 opponent series
scored above 50% on this set. There were no forfeits on either side, and no losses
without an enemy torpedo kill. The 30 draws comprised 17 mutual kills and 13 timeouts.
Maximum controller CPU was 3,921 ms, averaging 697 ms per match. The exact selected
source passed league preflight and all six JUnit tests.

Reproduce on the corresponding local commit:

```powershell
.\spar.cmd validate
.\spar.cmd battle --opponents all --games 8 --seed 0x5ea202701 --threads 8
.\spar.cmd battle --opponents all --games 8 --seed 0x20270161 --threads 8
.\spar.cmd battle --opponents all --games 16 --seed 0x61e70101 --threads 8
.\spar.cmd battle --opponents all --games 16 --seed 0x61e70102 --threads 8
.\spar.cmd battle --opponents all --games 16 --seed 0x61e70103 --threads 8
.\spar.cmd battle --opponents all --games 16 --seed 0x61e70104 --threads 8
.\spar.cmd battle --opponents all --games 16 --seed 0x20270162 --threads 4
.\spar.cmd battle --opponents all --games 16 --seed 0x61e70106 --threads 4
.\spar.cmd battle --opponents all --games 16 --seed 0x61e70108 --threads 4
.\spar.cmd battle --opponents all --games 32 --seed 0x61e70107 --threads 2
.\spar.cmd battle --opponents all --games 32 --seed 0x61e70109 --threads 4
.\spar.cmd battle --opponents all --games 32 --seed 0x61e7010e --threads 4
.\spar.cmd battle --opponents all --games 64 --seed 0x61e7010f --threads 4
.\spar.cmd battle --opponents all --games 16 --seed 0x61e7010a --threads 4
```

The excluded `.hillclimb/JOURNAL.md` records discarded experiments and local run locations.
Wider or smaller salvos, smaller fuses, faster pursuit, sustained close turns, smoother
terminal tracking, and a guarded close approach all regressed on the tuning pool and were reverted.

## SeaRobots 0.1.4 upgrade comparison

On 2026-11-29, Sol won 123 of 180 games in the two four-opponent series on 0.1.4,
up from 122 on 0.1.3. Gemini accounted for all 27 losses on 0.1.4. These results
support keeping the general strategy and prioritizing the Gemini matchup for further work.

The first series replayed the archived 33-map evaluation. The second used 12 fresh maps
at the league's 120-minute limit. Each game was paired by opponent, world seed, spawn
slot, and time limit. Spawn slots alternated. All five controller source hashes matched
the archived evaluation, and the fresh runs used the same controller classes on both
engine versions. No tuning took place during these runs.

Each table entry gives Sol's **wins / losses / draws**.

| Opponent | 33 maps, 30 min, 0.1.3 | 33 maps, 30 min, 0.1.4 | 12 maps, 120 min, 0.1.3 | 12 maps, 120 min, 0.1.4 |
|---|---:|---:|---:|---:|
| Default | 29 / 1 / 3 | 30 / 0 / 3 | 10 / 0 / 2 | 11 / 0 / 1 |
| Gemini | 6 / 14 / 13 | 6 / 18 / 9 | 1 / 8 / 3 | 1 / 9 / 2 |
| Claude | 24 / 0 / 9 | 23 / 0 / 10 | 11 / 0 / 1 | 10 / 0 / 2 |
| Codex | 30 / 0 / 3 | 30 / 0 / 3 | 11 / 0 / 1 | 12 / 0 / 0 |
| **Total** | **89 / 15 / 28** | **89 / 18 / 25** | **33 / 8 / 7** | **34 / 9 / 5** |

The 0.1.4 league totals include two wins by opponent CPU forfeit, one each from Claude
and Codex on the same fresh map. On 0.1.3, Claude also forfeited that fixture and Codex
drew on time. Sol won 121 games on each version when counting wins decided in play.
The runner's `all` series covers the four combat opponents. In a separate run against
the noncombat Sub Drone, all 12 outcomes matched across versions at **11 / 0 / 1**.
Each version awarded one of those wins by opponent forfeit. Sol had no forfeits in any series.

### Gemini follow-up

A further 32 fresh maps at 120 minutes gave **5 / 17 / 10** on 0.1.3 and **3 / 21 / 8**
on 0.1.4. Across all 77 Gemini pairs, the record went from **12 / 39 / 26** to
**10 / 48 / 19**. Eighteen outcomes got worse, eight improved, and 51 stayed the same.
Thirteen mutual-destruction draws became losses, while six losses became mutual draws.
Losses increased in both spawn slots and in all three series. Gemini was already the
weakest matchup on 0.1.3, and the upgrade increased the cost of those close games.
The paired comparison measures the effect of the release as a whole.

### Reproduction

The master seeds are hexadecimal. Use the same command with
`-Dsearobots.version=0.1.3` to run the older engine. The original 0.1.3 scores for the
33-map series come from the archived holdout. The competition runs invoked the headless
runner directly without replay recording.

```sh
mvn -Pmatch33 -Dopponent=all   -Dgames=33 -Dseed=20261126 -DcombatMinutes=30
mvn -Pmatch33 -Dopponent=all   -Dgames=12 -Dseed=20261129 -DcombatMinutes=120
mvn -Pmatch33 -Dopponent=drone -Dgames=12 -Dseed=20261129 -DcombatMinutes=120
mvn -Pmatch33 -Dopponent=gemini -Dgames=32 -Dseed=61001402 -DcombatMinutes=120
```

The per-game file covers all 224 paired fixtures, with both versions' outcomes,
end reasons, simulated times, and available forfeit details. [Paired results](benchmarks/upgrade-0.1.4.csv)

## SeaRobots 0.1.3 benchmarks

Measured locally on 2026-11-26 with SeaRobots **0.1.3**, Oracle JDK **25.0.2**, and the engine's
league controller limits. Opponents were executed as black boxes. Their controller source
and bytecode were never inspected.

### Frozen implementation: fresh-seed evaluation

The production sources were frozen before this evaluation. SHA-256 hashes were checked
afterward and are recorded in [source-sha256.csv](benchmarks/source-sha256.csv).

**33 previously unused world seeds**, each played against all four opponents: **132 matches**.
The master seed is hexadecimal `20261126`. Spawn slots alternate within each series; the
same 33 maps are used for each opponent. Each match has a **30 minute simulated time limit**.
All requested games completed, with no exclusions and no controller forfeits.

| Opponent | Wins | Losses | Draws | Win rate |
|---|---:|---:|---:|---:|
| Default | 29 | 1 | 3 | 87.9% |
| Gemini | 6 | 14 | 13 | 18.2% |
| Claude | 24 | 0 | 9 | 72.7% |
| Codex | 30 | 0 | 3 | 90.9% |
| **Total** | **89** | **15** | **28** | **67.4%** |

Of the draws, **20 were mutual destruction** and **8 were timeouts**. A mutual kill is counted
as a draw throughout. Peak measured controller CPU was **1,093 ms for an entire match**,
shared by the submarine and its torpedoes, against the 30,000 ms league budget.

Gemini remains the strongest opponent for this implementation. Long pursuits can exhaust
weapon endurance, and simultaneous exchanges can produce mutual kills. The scoreboard
includes these outcomes.

Full per-game results, world seeds, spawn order, final HP, ammunition usage, and controller
CPU: [holdout.csv](benchmarks/holdout.csv).

Reproduce using the inherited Maven profile:

```sh
mvn -Pmatch33 -Dopponent=all -Dgames=33 -Dseed=20261126 -Dthreads=4 -DcombatMinutes=30
```

The measured run used four separate headless JVMs, one per opponent, with four workers
and a 1 GiB heap each. The Maven command invokes the same engine runner and guardrails;
its replay recording and sequential opponent series can change wall time and CPU readings.
The benchmark does not claim 132 distinct maps or a statistically independent sample of
132 world seeds.

### Full match-duration check

A separate eight-game check used hexadecimal master seed `61000001` and the standard
**120 minute simulated time limit**. All eight matches completed without forfeits:

| Opponent | Wins | Losses | Draws |
|---|---:|---:|---:|
| Default | 2 | 0 | 0 |
| Gemini | 0 | 1 | 1 |
| Claude | 1 | 0 | 1 |
| Codex | 2 | 0 | 0 |
| **Total** | **5** | **1** | **2** |

The limit is a cap; matches end earlier when decided. Results are stored separately in
[full-duration.csv](benchmarks/full-duration.csv).

```sh
mvn -Pmatch33 -Dopponent=all -Dgames=2 -Dseed=61000001 -Dthreads=2 -DcombatMinutes=120
```

### Development comparison

Development used hexadecimal master seed `61`, four alternating-spawn games per opponent,
and a 30 minute time limit. The first complete gauntlet and the selected implementation were:

| Version | Wins | Losses | Draws | Forfeits |
|---|---:|---:|---:|---:|
| Initial implementation | 10 | 3 | 3 | 0 |
| Selected implementation | 11 | 2 | 3 | 0 |

See [baseline.csv](benchmarks/baseline.csv) and [tuned.csv](benchmarks/tuned.csv).
This small tuning set was used for selection; it is separate from the fresh-seed evaluation.

Changes included terrain corridors and earlier climb commands for torpedoes, curved
navigation projections, recovery when stalled against terrain, sustained escape courses,
a 12 metre fuse, and four-weapon salvos. Alternatives with quieter seekers, delayed
submarine pings, smaller salvos, and earlier long evasions were also simulated. The selected
policy gave the best complete tuning gauntlet among those alternatives.

### Verification

- Six regression tests passed: API-only standalone compilation, intercept geometry,
  active/passive tracking precedence, guarded patrol across four procedural maps,
  launcher rejection, and malformed torpedo missions.
- Engine league preflight passed, including its bytecode rules scan and two guarded smoke matches.
- Production sources: five Java files, with only `searobots-api` and JDK dependencies.
- A controller JAR was packaged under `target/`; the service-provider entry names `Sol61Submarine`.

The Windows sandbox's path canonicalization restriction affected Maven's compiler.
Local verification compiled explicit source files with `javac`, then ran Maven Surefire
and the unmodified engine preflight. Normal development and CI use `mvn test` and `mvn -Pcheck`.

Raw run logs are retained under `target/final-*.log`. The PowerShell helper
`scripts/summarize-benchmarks.ps1` converts completed runner logs into the published CSV format.
