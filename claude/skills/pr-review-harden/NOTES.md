# Plan for scheduled runs

You start `/pr-review-harden` by hand today. After a few runs, if the
escalation and regression behavior looks right, run it weekly with the
`schedule` skill:

1. Use the `schedule` skill to create a weekly routine, for example
   Mondays at 9am, that runs `/pr-review-harden`.
2. Send the run report's summary line somewhere you will read it. The
   routine's notification text works: "N escalated / N plateaued / N
   drift alarms / N pending patches". Pending patches need your approval
   before they change any `pr-review/factors/<slug>.md` file.
3. Never let the schedule apply pending patches. Keep that approval
   manual permanently. The design spec explains why this skill never
   edits `pr-review` on its own.

Status: the first live run was on 2026-09-06 and caught 10 of 10 cases at
level 1 (see `runs/2026-09-06.md`). That run confirms the basic loop
works. Move it to a schedule after a few more runs look right. At least
one of those runs should include a real miss, so the regression-case and
pending-patch paths get exercised.
