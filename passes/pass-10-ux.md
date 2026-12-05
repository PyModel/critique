---
id: pass-10-ux
name: UX
triggers:
  - a user-facing interface, workflow, or interaction surface exists in the submission
phase: attack
---

## Pass 10 — UX

Review the system from the user's perspective. For every user action trace: what the user sees → what the system actually did → what happens if it fails midway, is repeated, or is abandoned → how the user recovers.

Attack:

* states: loading, empty, error, retry, partial success, permission denied, offline, stale — each designed, or each a finding
* double submission; back button, refresh, or second tab mid-flow
* **Optimistic UI:** follow a locally displayed edit through acceptance, rejection and a late reply after a newer edit. Does the display converge on server truth without discarding newer intent?
* irreversible actions: weak confirmation, destructive defaults, no undo or grace period
* **Information scent:** start with a user's task and only the labels or cues visible at each choice. Which route would they predict, and where does it actually lead?
* **Progressive disclosure:** walk the default path and reveal the advanced options. Are costs, prerequisites and irreversible effects visible before commitment? Optional detail behind a findable control is not a defect.
* excessive steps, modal chains, duplicate controls, cognitive load
* inaccessible interactions: keyboard, screen reader, contrast, focus order, motion
* **Perceived latency:** trace input → first meaningful visible feedback → confirmed result. Measure the two intervals separately with a frame capture or event trace; a slow acknowledgement alone does not establish a sluggish interaction.
* data loss on navigation; small-viewport breakage

For games and other frame-timed interactions, test the intended feel against the input and render timelines. Absence of an effect alone is not a finding.

* **Coyote time:** when a late jump is meant to count after leaving a ledge, compare inputs just inside and outside the grace window at supported tick/display rates. Check that one jump consumes it and landing rearms it.
* **Hitstop:** when contact deliberately pauses motion, trace what freezes, what still samples input and which clock ends the pause. Does play resume on time with the intended buffered action?
* **Impact frame:** step through the displayed frames bracketing contact. Does the intended pose or cue actually reach the screen on the hit, or is it overwritten or frozen on the preceding frame?

Ask:

> What does the user believe happened?

Then compare that belief to actual system state. That gap is a UX bug.

Dedupe: server-side enforcement of what the UI prevents belongs to Pass 5; the failure semantics behind a retry control to Pass 3.
