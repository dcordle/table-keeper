# Review checks

Deeper checks for reviewing finished prep and auditing a campaign record.
Read this when reviewing a session, a job or a scenario before it is
played, and when campaign-qa audits a record. They add to the original
checks and to `prep-core.md`. The campaign's profile sets every number
and cadence; these checks supply none of their own.

## Causal map

For each major event, route, revelation, clock change and ending in the
material under review, write:

```text
Event:
Needs first:
Happens because:
What the players see:
If prevented or ignored:
What it can lead to, and why:
Clock or place change (scope and cadence, per the profile):
```

Build a because-chain, not a scene order. Every arrow needs a real
cause: a prior event, a prerequisite, a source the players can reach, or
a player action. Keep physical routes apart from the flow of
information. When the only explanation is "the GM scheduled it", give it
a cause inside the fiction, make it optional, move the information to a
plausible source (portable clues only), or cut it. Foes and evidence stay
where they are rather than appear to force a climax. A threat that moves
offscreen needs an action in the fiction behind it, at the cadence the
profile allows. Mark hypothetical paths as hypothetical; they never
become state.

## Clue-loss and wrong-theory tests

Three clues per fact is the floor. For each fact the players must learn:

- Remove each source in turn. The other two still work on their own.
- The sources are independent: three checks at one desk, one NPC or one
  roll count as one.
- Fail the obvious check. A way forward remains, at a cost.
- Destroy the evidence or lose the NPC. Say what remains.
- Let the players guess right early. The job still has play left: how to
  stop it, where, and at what cost.
- Let them hold a wrong theory. Evidence in play can correct it without
  the GM stepping in.
- Try a route the prep did not expect.

A conclusion follows from evidence, never from guessing the GM's
wording. A red herring has a real explanation and a way to resolve it.

## Pacing route test

Walk three runs against the profile's `Session length`:

1. **Normal run:** the likely route at a normal pace.
2. **Slow run:** the players talk long, take the long way, and the fight
   runs two extra rounds.
3. **Late exit:** with 30 minutes left, where are they likely to be?

For each, name the first thing to cut, the safe close, and whether the
time the campaign keeps for its close (a debrief, the way home, a wrap)
still fits. Estimate the likely path, not the sum of every branch. When
the profile sets a `Session pacing split`, compare each run to it as a
target, never a quota, and never add a fight to meet it. Use the
campaign's own pacing targets where the record has them.

## Final grill

End every review of finished prep with these, a line each:

- Would I want to play this opening?
- What could a clever group solve early, and is there play after it?
- What is the most likely dead end?
- What breaks if the roster changes or a player is missing?
- What if nobody fights?
- What does the GM cut with 30 minutes left?
- Is the conclusion earned by the clues?
- Is each clock a real cause or a hidden railroad?
- Which outcome changes the world, and does that change need the GM's
  approval?

Mark each check Pass, Fail, Not applicable or **Not verified**. Use Not
verified whenever the source, stat block, rule or file was not actually
checked, and mark Pass only with evidence. Give a verdict: Ready, Ready
with minor notes, Needs revision, or Provisional (a required source is
unverified).

## Clock double-count check

For each clock in the record:

- Every change traces to a logged session or a written rule event, such
  as a scheduled faction turn, with its session.
- One event fires one tick on one clock, unless a written rule says more.
- A change cascades to a second clock only by a written rule.
- Each change shows where the record says it should: a place state, a
  board card, a news item.

Report double counts and untraced changes as findings, and leave the
value for the GM to fix.

## Spoiler-leak check

A "GM only" label is no lock when player and GM material share a
repository or a Project. In every player-facing doc, check:

- links and anchors that point into GM-only docs or headings;
- file names, headings, image names and alt text that name a hidden
  truth, villain or faction tie;
- metadata, front matter and tags that carry GM fields;
- board cards and handouts that show more than the profile or record
  allows.

Report each leak with its file and line, and the smallest fix.
