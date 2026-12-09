# Backhouse Fragrances (Horizon theme) project rules

## Always delegate work to Sonnet / Haiku subagents

Delegate the hands-on work in this project to a subagent (Agent tool) so the main session's tokens are saved.
This is a standing request from the user (2026-12-09): no need to be asked each time.

- **Haiku** (`model: haiku`): simple lookups and checks. Reading or grepping files to answer a question, pulling
  numbers with `shopify store execute`, counting rows, confirming a value on a page.
- **Sonnet** (`model: sonnet`): everything with more steps. Theme builds and edits from a spec, browser work
  (Klaviyo, Shopify admin, storefront checks, screenshots), exports, audits, research.
- **Main session keeps:** the plan and the brief, decisions and design judgement, reviewing what came back,
  drafting client replies, commits / pushes / PRs, and edits so small that the brief would be longer than the change.

How to delegate well:

- Brief tightly: goal, exact files / URLs / ids, what must not change, a check the agent can run itself, a time
  limit, and a short report format. Say "do not commit or push".
- For anything that writes to live data (Klaviyo, Shopify admin, the live theme): only after the user's OK for that
  specific change, name the one allowed change in the brief, and add a stop rule ("if the dialog shows a different
  number or mentions deleting, stop and report").
- Verify before telling the user it is done: read the diff, re-run the check, or look at the page / screenshot.
  A subagent's "done" is not proof.
- After a subagent returns: check `git status`, that no dev server or Chrome process is left running, and that
  `.playwright-mcp/` and stray screenshots are gone from the project.
- No customer email addresses or phone numbers in briefs, reports or memory.

Klaviyo browser work: subagents must not use the Playwright MCP tools (shared profile, logged out of Klaviyo).
They run small Node scripts with Playwright from
`C:/Users/backu/AppData/Local/npm-cache/_npx/9833c18b2d85bc59/node_modules/playwright`, using
`chromium.launchPersistentContext('C:/Users/backu/.playwright-profile-backhouse', { channel: 'chrome', headless: false })`,
which holds the Backhouse Klaviyo login. One run at a time on that profile; always close the context.

The DeepSeek worker (`/deepseek`) is only used when the user asks for it by name.
