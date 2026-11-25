# Close-out — mp/crm-bringup

<!-- Writing (see skill `explain`): STE-lite - answer first, at most 25 words per sentence, active voice, one term one meaning, no filler. Add a diagram (Mermaid; WaveDrom for timing) where flow, state or timing is the subject. Each open point or decision gives context, current decision, proposed change and impact. Check: python3 -I ~/.claude/plugins/cache/simple-english/simple-english/2.0.0/evals/ste_lint.py --type descriptive <file> -->

- **Outcome:** `arch/modules/crm.md` 0.1 (`draft`) exists. It specifies the bring-up increment F1–F5:
  the `clk_dsp` and `clk_aurora_user` reset generators, `MMCM_RST`, `STATUS.MMCM_LOCKED`,
  `EVENT.MMCM_LOCK_LOST`, six methods and scenarios R1–R9. F6 (sat-switch) and F7 (clock measurement) are `[STUB]`.
- **State:**
  - Commit `4493af8` `[arc](crm): add bring-up module spec 0.1`. Local, not pushed. Files: `crm.md`
    (new), `FAD.md` (§2.4 two lines, §6 row 15 `in_progress`), `FAD.pdf` (rebuilt by the hook), `glossary.md` (GL-60, `last_updated`).
  - Checks: `ms-check.py` 0 errors, 0 warnings. `scope-markers.py`: no open marker in the bring-up
    sections or R1–R9. `consistency-check`: 0 blockers, 8 warnings, 3 infos (proposal file §Findings plus the list below).
  - Branch base is `mp/crm-rework` `43a34d2` + `9cc5f9d`, not `main`.
- **Merge:** do not open a PR on its own. This branch carries the 9 unmerged crm-rework commits.
  PR it after crm-rework merges, or after the B1 rebase. Merge type and squash per CONTRIBUTING.md. Do not push.
- **Decisions taken** (all engineer, 2026-10-12; recorded in [scope.md](scope.md) and
  [proposals/2026-10-12-write.md](proposals/2026-10-12-write.md) §Decisions taken):
  - The MS names no WP. `prj/wp.yaml` owns WP membership.
  - The MS cites proposed ADR-0032 D1/D3/D4/D7 with no marker.
  - Later increments are §Features `[STUB]` rows with no body (CRM-OQ-20, CRM-OQ-21).
  - `MMCM_LOCK_LOST` sets when `LOCKED` falls while `MMCM_RST` = 0 (fpga-arch ruling 2026-10-02, G6-5).
  - `BLOCK_ID` row with `[TBD]`, outside the bring-up increment (CRM-OQ-22).
  - Methods `set_mmcm_rst(v)`, `clear_events(mask)`, `read_mmcm_rst()`, `read_status()`, `read_events()`, `read_block_id()`.
  - Traces `sfu: [SFU-MON-08]`, `fad_der: []`.
  - Long form of `crm`: "clock monitor and reset manager" (MS, FAD §2.4.2, GL-60).
  - No FAD changelog row or version bump. FAD stays 0.9.31.
- **Open points** (ready-to-paste `todo.md` rows; rows 7 and 8 of §WP2 scope already carry WP placement and F-1…F-4):

| # | Item | Pointer |
|---|---|---|
| 9 | `/reground` swf-sfu-01, swf-rf-if-02, swf-sfu-02: the "crm MS not authored" STUBs are stale (oq-16, oq-15, oq-12); sfu-02 re-points to F7 / CRM-OQ-21 | `crm-bringup/closeout.md` |
| 10 | FAD has no §6.1 heading; every MS cites "§6.1 row N". Rule: cite "§6 row N" or add `### 6.1` to the FAD (repo-wide) | consistency-check 2026-10-12 |
| 11 | `state.md` stale `crm` lines: l.172 "MS `crm` not authored", l.213 ADR-0032 "OQ-1…5", l.255 CF-16 → retired CRM-OQ-17 (§6a delta) | B2 or next state pass |
| 12 | `infrastructure.drawio` labels `crm` as "clock_ctrl … sat-switch sequencing", "dual-rail": contradicts ADR-0032 D1, GL-44 | FAD figures owed (state.md l.149) |
| 13 | ADR-0032 acceptance before `crm` MS goes to `baselined` (ruling 2026-10-12) | crm-rework |

- **Not verified:**
  - No `/reground`, `/critique` or `/improve` on `crm.md`. The consistency-check ran in a fresh-context agent; nobody reviewed the decisions independently.
  - No AMD guide read this run: UG572 and UG949 are cited through ADR-0032 only.
  - No `plan.md` was written. The work ran as one `/write` pass.
  - `wt.py close` was not run (engineer: closeout only), so `closeout-facts.md` does not exist.
- **Unblocks / follow-ups:**
  - fpga-design can start the crm uArch for the bring-up increment once the MS is `baselined`. Today it is `draft`.
  - crm-rework B1 (rebase onto `main`), B2 (FAD repoint to the MS), C (D4 choice; then F6 via `/write` 1b).
  - Clock measurement F7: `/write` 1b from `crm/ms-seed.md` §Clock measurement. Its two markers (MEAS_WINDOW INIT, measured-clock list) enter then.
- **Cost:** not available. `closeout-facts.md` comes from `wt.py close`, which was not run.

## §B1 — merged 2026-10-15

- **Outcome:** crm PR merged to main as `5ec6fa8` (tree = local `d565ee1`). One commit: ADR-0033 (crm module, proposed), crm MS 0.1, FAD 0.9.33, rf_if 0.19, swf-sfu-01/swf-rf-if-02/swf-sfu-02, ADR-0009/0017/0024, register_bus, glossary, state.md. Facts: `closeout-facts.md`.
- **Rulings applied (Marco, 2026-10-15):** Q-L lane re-select on an operator command only; `MMCM_LOCK_LOST` rule in ADR-0033 D4 (CRM-OQ-24 closed); ADR OQ-1…5 and ADR-0009-OQ-5 citations repointed (FAD-OQ-37 new); our FAD-OQ-25 → FAD-OQ-36.
- **Checks:** consistency-check 0 blockers after the last fix (that last fix verified by grep, not a third full run); 3 warnings owed by crm F6/F7.
- **Open:**
  - Raul: `obg_link.md` L383, L616–L620 still say re-select "on RX failure" (`pr.md` §For Raul).
  - FAD §4.3.1 keeps "the commissioned master lane in `nv_cfg` is not rewritten"; check whether the operator command must persist the lane.
  - ADR-0033 acceptance (todo §WP2 #13); B2 and C on a new branch (`arch-simplify/plan.md`).
- **Cleanup (Marco runs; Claude does not remove worktrees):**
  ```bash
  cd /workarea/apaweuc1svm02/marco.pausini/bpms-v1.0/bpms-sfu-fpga-design
  # mp-crm-rework holds one untracked file, arch/rtm.md.new (generated RTM proposal); --force discards it
  git worktree remove --force ../sfu-wt/mp-crm-rework
  git worktree remove ../sfu-wt/mp-crm-bringup
  git branch -D mp/crm-rework mp/crm-bringup
  git push origin --delete mp/crm-rework
  ```
  Archive tags stay: `archive/mp-crm-bringup-pre-rebase`, `archive/crm-rework-pre-rebase`.
