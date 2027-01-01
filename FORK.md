# LinuxCNC for the LemonTart mill

LinuxCNC with the tpnext planner, plus what we needed on a three-axis EtherCAT mill. Every addition
is one plain commit on top of other people's work, so you can pick just the one you want.

| Branch | Built on | Tested |
|---|---|---|
| `lemontart-tpnext` | [grandixximo](https://github.com/grandixximo/linuxcnc) `tpnext-chain` at `945d3c12b` (2026-12-11). What our mill installs | Tests below, plus homing with simulated EtherCAT drives and real toolpaths |
| `lemontart-next` | grandixximo `tpnext-ma` at `b3d8f0e5f`, the newest on 2027-01-01 | Tests below, same cycle times on our toolpaths |

**Simulation only so far. None of it has moved a real machine yet.**

| Commit | What | From |
|---|---|---|
| S-curve jogs land on the target and always end | Jogs under a jerk limit could stay active for ever | LinuxCNC master `1c3b3949d`, Luca Toniolo |
| `cmdsmooth` | HAL component: a moving average on all joint commands, so moves don't shake the frame | New |
| `cmdsmooth`: `keep-path` | A version of that average that keeps arcs to size (a 6 mm bore at F3000: 0.3 µm small instead of 22). Costs more delay and about 8 µm overshoot at stops | New |
| Chain a corner only where that is faster | Only on `lemontart-tpnext`, because `tpnext-ma` has no `CHAIN_SMOOTH_ANGLE` yet. Smoothing short CAM lines no longer slows a face finish (141 to 106 s) | New |

## Pick something from here

```bash
git remote add lemontart https://github.com/jayem1427/linuxcnc
git fetch lemontart
git log --oneline -6 lemontart/lemontart-next
git cherry-pick <commit>
```

`cmdsmooth` works with any planner. Without git, copy `src/hal/components/cmdsmooth.comp` and run
`halcompile --install cmdsmooth.comp`. Check it with `scripts/runtests tests/cmdsmooth`.

Tip for any tpnext branch: write `G64 P0.01 Q0`. Without `Q0` the interpreter joins short lines within
the same tolerance first, so the path can be off by up to twice `P` (88 µm at `P0.05` in one test).

## Take in newer planner work

```bash
git remote add grandixximo https://github.com/grandixximo/linuxcnc
git fetch grandixximo tpnext-ma
git checkout lemontart-next && git merge FETCH_HEAD
```

Then build and run `scripts/runtests tests/cmdsmooth tests/jog-speed-change tests/tp tests/motion`.
