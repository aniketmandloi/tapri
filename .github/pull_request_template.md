Closes #

<!-- Leave out any section with nothing true to say. Label every claim measured (run and seen), inferred, or a guess. A fix PR adds a "## Root cause" section after Why. -->

## Why
<!-- The goal in one sentence: what the change gives its user. -->

## Summary
<!-- Two to four sentences: what changed, and how it works now. -->

## Changes
| File | Change |
|---|---|
| `<path>` | <!-- what changed in it, in one line --> |

## How it works
<!-- Only when the change crosses components or changes a flow, drawn from the code: a sequenceDiagram for a request or call flow, a flowchart for logic or states, an erDiagram for data.
```mermaid
sequenceDiagram
  participant UI as "Invite form"
  participant API as "POST /invites"
  UI->>API: "email, role"
  API-->>UI: "201, invite id"
```
-->

## Acceptance criteria
- [x] <!-- criterion -->: <!-- evidence, such as a test name or file:line --> (measured)

## Review
Reviewed at `<sha>` by <!-- reviewer --> (<!-- full | delta -->): <!-- verdict -->. Fixed during review: <!-- each finding, with the commit that fixed it -->.

## Risk
<!-- low | medium | high -->, because <!-- reason -->. Blast radius: <!-- what outside the diff depends on this, and why it's safe -->.

## Checks
- `<command>`: <!-- result --> (measured)

## Deslop
<!-- The review rounds with slop findings, and each finding by slop rule number, or "none". -->

## Environments
<!-- New variables and secrets per environment, migrations, and rollout notes. -->

## Check by hand
<!-- What the user must look at, or a link to the "Checks for you" comment. -->
