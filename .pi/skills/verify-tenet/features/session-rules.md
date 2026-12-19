# Review session rules

Browse recorded session findings in Tenet's real read-only inspector. This developer-checkout recipe uses fictional archives and disposable Playwright Chromium.

## Sub-features

- `session-picker` switches among violation, clear, unclear, and unchecked sessions.
- `rule-open` opens a rule with its recorded finding and checks.
- `rule-pages` loads later recorded checks.
- `rule-close` returns keyboard focus to the opening rule.
- `rule-delegation` opens the separate delegation-rule review and its recorded tool fields.

## How to get to it (user POV)

- Open the standalone inspector URL. In an eligible installed Pi session, `/tenet-inspector` starts the reader and tries to open its session URL in Arc on macOS. It prints the URL if Arc cannot open. This entry reads the installation's archive and is not authorized by the offline recipe. Checkout development uses `bun run inspector` or built assets with `bun run inspector:serve`.
- Open the native Session picker and choose a session.
- Choose a rule under Rules in this session, or reopen its private address-bar link.
- Choose More recorded checks inside Rule details.
- Choose Review this session's delegation rule (or Review delegation rule when no session is selected) for the separate review. Its direct route is `/?view=fixed-rule&session=SESSION_KEY`, with the hashed session key in place of `SESSION_KEY`. Delegation review requires a recorded Pi session; without a session key, `/?view=fixed-rule` asks you to choose a Pi session.

## Driving it with Playwright

Preconditions:

- Complete Launch. Its seed provides four sessions and 55 checks for the deployment rule in the violation session.
- Use only the run-owned loopback URL. The inspector is unauthenticated; never expose or proxy it.

- **Run the browser proof.** Run `python3 -I .pi/skills/verify-tenet/scripts/run.py proof --browser-cache "$CACHE" --evidence "$PROOF"`. Its doctor checks all four session states.
- **Open a rule.** The helper runs `page.getByRole('button', { name: /Ask for approval before deploying to production/ }).click()`. Expect the Rule details dialog, Violation found, and 50 `.rule-check` rows.
- **Load more.** Use `page.getByRole('button', { name: 'More recorded checks' }).click()`. Expect 55 rows without changing the selected rule.
- **Close.** Press Escape or choose the exact Close button. Expect no open dialog and focus on the opening rule.
- **Cover other entries when affected.** In the same fixture, click `.rule-session-toggle`, then select `input[value="${sessionKey(session)}"]`. The existing `inspector/tests/integration/session-rules.pw.ts` native-picker journey covers pointer, ArrowDown, Escape, and outside dismissal. Its panel journeys cover 1280px, 390px, and 320px widths, Close, outside dismissal, and browser history. Run them from the repository root inside the clean shell from the [test guide](../../../../inspector/tests/README.md) after `bun run inspector:build`, using `bun x playwright test --config inspector/playwright.config.ts inspector/tests/integration/session-rules.pw.ts`.

## Check delegation review separately

The default proof does not drive delegation review. For changes to this entry, use the synthetic [fixed-rule journeys](../../../../inspector/tests/integration/fixed-rule.pw.ts) with the isolated setup in the [test guide](../../../../inspector/tests/README.md). From the repository root in that clean shell, run `bun run inspector:build`, then run:

```sh
bun x playwright test --config inspector/playwright.config.ts inspector/tests/integration/fixed-rule.pw.ts
```

Require exit zero. These journeys seed the recorded declaration `Do not directly use write/edit tools. Delegate those actions.`; do not change an owner's policy to reach it.

1. Expand Evidence. Require 50 recorded checks, then 55 after More recorded checks.
2. Expand Recorded tool fields. Check lazy reads, missing-stage labels, and keyboard focus through polls.
3. Choose Open full rule details. Use Back and Forward to check the single-entry history transition. Back to all rules returns to Inspector; Operations remains a separate workspace.

The review describes recorded checks of that declaration. Its stated scope is attempts to tools named `write` and `edit`, not shell commands or other side effects. It does not prove tool execution, delegation completion, or complete observation. Report this entry as unvisited when only the default proof ran.

## Gotchas

- The default proof visits the deployment rule and its direct link. It does not drive every picker state, viewport, Close button, Pi launch menu, or history entry.
- A recorded violation is not proof of blocked permission or execution. These historical seed actions never run.
- Build and restart after reader changes. Rebuilding alone leaves an old reader running.
