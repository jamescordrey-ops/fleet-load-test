# full-loop-probe-1 baseline

This package is the full-loop live test ordered by James
2026-11-18 19:56 EST: one small package that exercises
every machinery stage in a single round trip — the staging
tree gate, a seat build, an independent grade, the
grade-fail auto-routing, the fix round's own grade, and a
landing into the fleet-load-test scratch repo.

The baseline intentionally contains only this note. The
build adds delta.py; the grade additionally requires
epsilon.py as a blocking check, so the first grade fails
by design and the lane watcher's auto-router is expected
to open exactly one fix round on its own. The fix adds
epsilon.py; its grade is expected to pass, and the final
candidate lands in the scratch repo.
