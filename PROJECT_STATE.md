# Lunar Explorer · Project state

Reviewed 2026-12-28 against `a0deb9fb7be92a60f99dc157f4358f0e6f92ca7c` on main.

## Goal and scope
Compare lunar south-pole landing sites and dates using terrain and lighting. The geometric ice index does not establish that water ice is present. The terrain data end at 80°S.

## Current baseline
The reference commit covers anonymous usage measurement for hosted visits. Access to the tool and demo must remain independent of analytics. Preserve offline behavior and privacy controls. Review the actual entry point before relying on any description of a redirect.

- `index.html` and `app/index.html` are the public entry points.
- `src/tool/` contains the tool and build logic. `src/data-prep/` contains data preparation.
- `validation/` holds the 300-point comparison against the NASA map. See `README.md` for assumptions, limitations and attribution.

## Next verification
Compare changes with the reference commit. Check direct access, the demo and offline behavior. For model changes rerun the documented comparison, record units and residuals, and distinguish assumptions from measurements. Verify the hosted build separately.

## Milestones
- 2026-12-28 — Established this record from repository metadata, the README and change history. No new runtime or science validation performed.

After each major feature, release, migration or material fix, update the baseline, decisions, checks actually run, unresolved risks and next step. Do not record private information or count documentation-only commits as new milestones.
