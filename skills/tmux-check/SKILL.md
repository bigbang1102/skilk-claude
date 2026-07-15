---
name: tmux-check
description: Spawn N independent AI reviewers (codex + claude/ไอ้แดง oracle) in one tmux window, send them the same review target, poll, then consolidate their findings into one merged severity-tagged report. Use when the user says "/tmux-check", "ตรวจร่วมกัน", "cross-check", "review หลายตัว".
argument-hint: "<N> <target>   e.g. /tmux-check 3 MovementScatter.tsx"
disable-model-invocation: true
---

# /tmux-check — Multi-Reviewer Cross-Check

Open **N** AI reviewers in ONE tmux window (N panes), feed them the same target,
wait, then merge their findings. Reviewers alternate **codex** (ไอ้คล็อต) and
**claude launched from `~/oracle` = ไอ้แดง oracle** (its persona + ψ memory live in
`~/oracle/CLAUDE.md`; plain `claude` in the repo is NOT ไอ้แดง).

Reference doc lives per-project at `.agents/TMUX_MULTI_REVIEW.md`.

## Args
- `$1` = **N** reviewers (default 3 if omitted)
- rest = **target** to review (file path, `git diff`, branch, PR, or a description)

## Rule of thumb for N
- 2 = quick sanity (1 codex + 1 claude)
- 3 = default (codex, claude, codex) — good coverage
- 4+ = deep audit; assign each a distinct angle (correctness / perf-load / security / UX-edge)

---

## Step 0 — detect engines + roots
```bash
CODEX=$(command -v codex || true)   # empty → codex unavailable
CLAUDE=$(command -v claude)
ORACLE="$HOME/oracle"               # ไอ้แดง lives here: ~/oracle/CLAUDE.md = identity + ψ vault
REPO="$(git rev-parse --show-toplevel)"   # the code under review
```
**What "ไอ้แดง" means:** a `claude` reviewer IS ไอ้แดง only when launched with **cwd `~/oracle`**
(so it loads `~/oracle/CLAUDE.md` = the oracle persona + ψ memory). Launching `claude`
inside the repo gives you plain Claude Code, NOT the ไอ้แดง oracle. So:
- **codex** reviewer → cwd = `$REPO` (needs to read the code)
- **claude / ไอ้แดง** reviewer → cwd = `$ORACLE`, and the prompt MUST reference the target by
  **absolute path** (`$REPO/...`) since its cwd is the oracle, not the repo.

**Fallback:** if `$CODEX` empty → make ALL reviewers ไอ้แดง (`claude` from `~/oracle`). Tell the user.

Pick a session name from the repo, e.g. `rev-<repo>`. Use it as `SES` below.

## Step 1 — assign angles
Split the review across N reviewers so they don't overlap. Default angle rotation:
1. correctness / logic / math
2. load / bundle / runtime perf
3. security / data-integrity
4. UX edge-cases / mobile / a11y
(wrap around if N > 4). Alternate engine: reviewer `i` → codex if `i` even & `$CODEX` present, else claude.

## Step 2 — spawn each reviewer (separate sessions first)

**codex reviewer** — cwd = repo, proven flags + skip the update/hooks prompts
(bare `codex` hangs on the update screen and never accepts input):
```bash
tmux new-session -d -s "$SES-$i" -c "$REPO" -x 220 -y 50
tmux send-keys -t "$SES-$i" 'codex --dangerously-bypass-approvals-and-sandbox -c model_reasoning_effort="low"' Enter
sleep 11; tmux send-keys -t "$SES-$i" Down Enter        # skip "update available"
sleep 5;  tmux send-keys -t "$SES-$i" Down Down Enter   # "continue without trusting hooks"
```

**claude / ไอ้แดง reviewer** — cwd = `~/oracle` so it boots AS the oracle:
```bash
tmux new-session -d -s "$SES-$i" -c "$ORACLE" -x 220 -y 50
tmux send-keys -t "$SES-$i" 'claude --dangerously-skip-permissions' Enter
```
Wait for ready (poll a marker; never blind-sleep):
```bash
until tmux capture-pane -t "$SES-$i" -p | grep -qiE 'gpt-5|❯|Tip:|bypass permissions'; do sleep 3; done
```

## Step 3 — send the review prompt
Build one prompt per reviewer embedding its angle + target. Rules:
- Assert the persona: codex prompt starts `คุณคือ ไอ้คล็อต (Codex)`, claude/oracle prompt
  starts `คุณคือ ไอ้แดง (Claude Code oracle)`.
- **Reference the target by ABSOLUTE path** (`$REPO/path/file`) — the ไอ้แดง reviewer's cwd is
  `~/oracle`, so relative paths won't resolve.
- Always end with `ตอบ bullet severity-tagged (Critical/High/Medium/Low) file:line. อย่าแก้โค้ด.`

Long/tricky prompt → write to a temp file first (avoids quote breakage):
```bash
printf '%s' "$PROMPT" > /tmp/tc_$i.txt
tmux send-keys -t "$SES-$i" "$(cat /tmp/tc_$i.txt)"
```
**Submit — engine differs:**
- **codex → Enter TWICE** (one won't send): `send-keys Enter; sleep 0.5; send-keys Enter`
- **claude → Enter ONCE**

### Headless alternative (faster, no visual)
If the user doesn't need to watch the panes, skip tmux entirely — one-shot each reviewer:
```bash
codex exec --dangerously-bypass-approvals-and-sandbox -C "$REPO" -c model_reasoning_effort="low" "$PROMPT"
claude -p "$PROMPT"   # run with cwd ~/oracle for ไอ้แดง:  (cd ~/oracle && claude -p "...$REPO/file...")
```
tmux mode = watchable + reusable warm sessions; headless = quicker & more stable. Default to tmux
when the user says "เปิด tmux / ตรวจร่วมกัน", headless when they just want the findings.

## Step 4 — consolidate into one window, N panes
```bash
# move every extra session in as a window of the first, then join as panes
tmux move-window -s "$SES-2:0" -t "$SES-1:1"
tmux move-window -s "$SES-3:0" -t "$SES-1:2"
tmux join-pane   -s "$SES-1:1" -t "$SES-1:0"
tmux join-pane   -s "$SES-1:2" -t "$SES-1:0"
tmux select-layout -t "$SES-1:0" tiled
```
Result: `$SES-1` = 1 window / N panes (NOT "lost windows").
> `can't find window: N` → it was already pulled in by a prior join. Re-check `tmux list-windows`.

## Step 5 — wait for all reviewers (poll, background)
idle = no `esc to interrupt` on screen. Run as a background bash task:
```bash
poll() { ! tmux capture-pane -t "$SES-1:0.$1" -p | grep -qiE 'esc to interrupt'; }
until poll 0 && poll 1 && poll 2; do sleep 8; done; echo "all idle"
```
Optionally also launch ONE Agent-tool subagent (`typescript-reviewer`, `run_in_background`)
as an extra Claude reviewer that returns structured findings directly.

## Step 6 — harvest + merge
```bash
for w in $(seq 0 $((N-1))); do
  echo "==== pane $w ===="
  tmux capture-pane -t "$SES-1:0.$w" -p -S -120 | grep -v '^$' | tail -60
done
```
Then YOU (main agent) merge:
- group findings by consensus (how many reviewers flagged it) — consensus = higher confidence
- dedupe, keep the sharpest file:line
- rank Critical → Low
- note anything a reviewer **verified as NOT a bug**

### Report format (ALWAYS follow — keep it tight)
1. **ปัญหาคืออะไร** — each finding: one line, severity + file:line + how many reviewers flagged it
2. **จะแก้แบบไหน** — one line per finding: the concrete fix
3. **ก่อน → หลัง** — for each proposed fix, ONE line: `อาการตอนนี้ → ผลหลังแก้` in plain words
   (what the user will actually see change). Keep it concrete, no jargon dump.
4. **สรุป** — 1–2 lines: what's serious, what's noise
5. **ให้ผู้ใช้เลือก** — propose a fix batch, then ask: "แก้ชุดนี้ / เฉพาะ HIGH / หรือแนวคิดอื่น?"
   Always leave room for the user's own idea, don't force the batch.
6. **แจ้งคำสั่งดูสด เสมอ** (even if you already merged): `ดูสด: tmux attach -t <SES-1>`
   so they can read the raw panes themselves.

## Step 6.5 — verify after the fix (re-review loop)
After the user picks fixes and YOU implement them, **send the fix diff back to the
SAME warm panes** for a verification pass — don't trust your own fix blindly.
```bash
# reuse the live panes; prompt each: "รอบ verify: เพิ่งแก้ <จุด> ใน <file>.
# ตรวจว่าแก้ถูก + ไม่มี regression. ตอบ PASS หรือเจอปัญหา + file:line. อย่าแก้โค้ด"
tmux send-keys -t "$SES-1:0.$w" "$(cat /tmp/verify.txt)"   # codex: Enter×2, claude: Enter×1
```
Then poll (Step 5) + harvest (Step 6) again. Report back in the same tight format:
- **PASS** จากกี่ตัว / ใครยังติดอะไร
- ถ้ามี regression หรือบั๊กใหม่ → วนแก้อีกรอบ; ถ้า PASS หมด → บอกผู้ใช้ว่าเคลียร์ พร้อม commit
Loop until all reviewers PASS (or the user says stop). Build must be green too.

## Step 7 — how the user views it live
```bash
tmux attach -t "$SES-1"     # all N panes at once
# Ctrl-b + arrows = switch · Ctrl-b z = zoom one · Ctrl-b d = detach
```
(You cannot attach for them — hand them this command.)

## Step 8 — cleanup (only when the user says so)
```bash
tmux kill-session -t "$SES-1"
```

---

## Hard rules
- Reviewers are **read-only** — every prompt must say `อย่าแก้โค้ด`.
- **Never blind-sleep** to wait — always a poll loop (background task), or you block the turn.
- codex needs **double Enter**, claude single.
- Don't `git commit` / start dev servers (global oracle rules still apply).
- If `codex` missing → all-claude (ไอ้แดง), and say so up front.
