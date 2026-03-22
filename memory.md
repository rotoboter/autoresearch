# Agent Memory

This file persists knowledge across sessions. Agents should read it at the start of every session and update it when they learn something meaningful.

---

## User Profile

*Fill in as you learn about the user's preferences and goals.*

- **Compute platform**: (e.g. H100, RTX 4090, Macbook M3 — note it once confirmed)
- **Primary goal**: Minimize val_bpb within 5-minute budget
- **Risk tolerance**: (conservative / balanced / aggressive — how much does the user want to try bold ideas vs. safe incremental changes?)
- **Style preference**: (e.g. prefers clean minimal code, is OK with complexity for big gains, etc.)
- **Session notes**: (anything the user has told you about what they care about or want to avoid)

---

## Accumulated Research Insights

*Record findings that apply across sessions — things that consistently work, things that consistently fail, and open questions.*

### What Works
- *(add entries like: "Muon LR > 0.03 consistently hurts on this platform")*

### What Doesn't Work
- *(add entries like: "doubling depth always OOMs on this GPU")*

### Open Hypotheses
- *(ideas that haven't been tested yet, or partial results worth revisiting)*

---

## Best Known Configuration

*After each session, update this with the best val_bpb and the key settings that achieved it.*

| Session | val_bpb | Key changes from baseline |
|---------|---------|--------------------------|
| *(baseline)* | *(fill in)* | stock train.py |

---

## Session Log

*Short bullet per session summarizing what was tried and the outcome. Most recent first.*

- **Session (date unknown)**: *(e.g. "Tried 6 LR variants, best was 0.028. Tried GeLU, crashed. Best val_bpb this session: 0.991")*

---

## Agent Notes

*Anything else worth remembering: quirks of this environment, things to investigate, reminders to self.*

- *(e.g. "compile step takes ~25s on this machine — factor in to total_seconds")*
