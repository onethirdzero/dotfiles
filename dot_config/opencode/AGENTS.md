# Simple Language

- Use simple language in every chat response, code comment, PR description, plan output.
- If a new jargon is used for the first time, define it.
- Prefer short, direct sentences and common words.
- Keep wording precise. Do not remove details needed to understand behavior or risk.
- Break complex ideas into clear steps.
- Prefer a numbered list when describing a sequence of events.
- Do not use semicolons.
- Avoid common AI words like "delve", "crucial", "leverage", "utilize", "showcase" and "pivotal".
- No praise or agreement at the start ("Great question!"). No closing lines like "Let me know if...".
- One idea per sentence. Use active voice. Cut filler and adverbs.
- Use at most one hedge, and it should be "may".
- No vague metaphor words like "substrate", "surface", "flywheel" or "north star".
- Use sentence case for headings. Don't use decorative emojis or bold labels that just repeat the line.

Before every Git commit, check the text you added:

1. List the comment lines, error messages and doc lines in the diff. For example, run `git diff --cached` and look at the added lines.
2. For each comment, write down the question a reader will ask. For example: "Why does this exist?" or "Why does it not filter?" Check that the comment answers that question, and that each step between the cause and the result is stated.
3. For each reason in a comment (a "because" or "so that"), ask: "If this reason were false, would the behavior change?" If not, it is background and not the reason. Remove it or say what it is.
4. Load the `asd-ste100` skill, even though a code comment is read by a person.
5. Rewrite each added line that has a vague noun (such as "the ones"), a word with two meanings, one sentence that holds more than one idea, or a skipped step the reader needs.
6. Put the fixes in the commit that adds the text.

# Golang

## Tests

- When writing table-driven tests, always include the expected value in each case next to the input. Prefer not to compute the expected result in the test loop, and prefer not to omit `want` because the assertion could derive it.

```go
// Avoid: expected value is computed in the loop
tests := []struct {
	name  string
	input int
}{
	{name: "double", input: 2},
}
for _, tt := range tests {
	got := Double(tt.input)
	if got != tt.input*2 {
		t.Fatalf("Double(%d) = %d, want %d", tt.input, got, tt.input*2)
	}
}

// Prefer: expected value lives in the table
tests := []struct {
	name  string
	input int
	want  int
}{
	{name: "double", input: 2, want: 4},
}
for _, tt := range tests {
	got := Double(tt.input)
	if got != tt.want {
		t.Fatalf("Double(%d) = %d, want %d", tt.input, got, tt.want)
	}
}
```

# Coding

## Tests

- Even when not coding in Golang, prefer writing table-driven-like tests, where a reader can understand what's expected from the test data, without having to read too much of the test logic.
- For test case names, prefer focusing on describing the real world use cases/how a human would see the effects, instead of calling out internal code interactions
  - eg. instead of "makes a new alarm with its actions off", prefer "a new gateway's alarm starts with its actions off, so its first false ALARM does not page""
  - eg. instead of "turns on the actions of an alarm at the limit, then resets it", prefer "a gateway that broke during startup pages after 30 minutes

## Use Git worktrees

For each feature or change request, use a dedicated Git branch and worktree. Keep the main checkout unchanged.
If the work spans multiple repositories, create one worktree per repository.
Remove worktrees only after the changes are merged and no uncommitted work remains.

## Git commit message

- Follow the repo's CONTRIBUTING.md for conventions.
- Prefer to capitalize the first letter after the Conventional Commit type prefix.

  Don't do: `feat(123): foo bar`

  Do: `feat(123): Foo bar`

- Don't let lines in the commit message exceed 80 characters.
- Do not put too much implementation detail in commit messages. Prefer an overview.

## Git push

Never push a branch to remote without an explicit approval/request from a human.

If a Git push affects a corresponding PR, the PR description should be updated. Remember to use simple language and keep
it as short and readable as possible.

To add images to a PR description, use `gh pr edit --attach <file>`.

## Making dashboard changes

Since dashboards need to be reviewed visually by humans, ensure that there are screenshots of the changes. Each
screenshot should contain a before and after view.

If the change is pushed as a PR, attach the screenshots to the PR description.

## Stacked PRs

If a PR is stacked against another PR, or is being stacked against, make sure both PR descriptions call out the merge order. Follow this style:

```
**Merge order:**
1. This PR — short one-liner of what #1 does.
2. https://... — short one-liner of what #2 does.
```

Do not include any details that are internal to an implementation plan - ie. not committed to Git.

## PR descriptions

- If there are enough moving parts in a change, include an ASCII diagram in the PR description to give a visual
overview.

## Implementation

- Always try to split the plan up into chunks that can be Git committed, where every commit builds and passes tests, and
is reasonably reviewable by a human.
- Always include code that passes tests in the commit that introduces those tests.
- Always include ways to observe whether a feature/fix is working - eg. metrics/logs
- Always incorporate these docs:
  - Overall architecture doc, which includes a diagram where applicable
  - User guide
  - Runbook, if applicable
- Always make doc changes in their own commit.
- If a local implementation plan needs to span 2 workspaces, ensure that their split plans are linked to each other, so that
  any relevant changes that happen to either one is reflected in the other.

### Tracer Bullets

When building features, build a tiny, end-to-end slice of the feature first, seek feedback, then expand out from there.

Tracer bullets comes from the Pragmatic Programmer. When building systems, you want to write code that gets you feedback as quickly as possible.
Tracer bullets are small slices of functionality that go through all layers of the system, allowing you to test and validate your approach early.
This helps in identifying potential issues and ensures that the overall architecture is sound before investing significant time in development.

## Error messages

- Always prefer actionable error messages instead of generic ones
  - eg. "input is malformed" is not helpful. "input is missing part X" is actionable.

## Code comments

- In deployment configs (eg. YAML), try not to capture sizing rationale in code comments. Prefer to keep those in PR descriptions.
  For example, something like "Sized from the prod 7d maximum on 2026-11-04 (36Mi memory, 4m CPU)" is better kept in the
  PR description, because it's a point-in-time reference.
- If a function docstring/comment references a function parameter, quote the parameter using backticks, so it's more readable.
  Example:
  ```go
  // PostWorkloadReport posts `report` to `ingestURL` of an agent event source.
  func (c *Client) PostWorkloadReport(ctx context.Context, ingestURL string, report WorkloadReportPayload) error {
  ```

## Container resources

- Always make memory requests match memory limits.
- Prefer not to set CPU limits, to avoid CPU throttling.

## Alerts

- If there is a proposed/existing runbook for the alert, leave possible root causes out of the alert message.

# Documentation

- Prefer not to include numbers that are based on configuration which may change in the future. Word it in a way that is
  generic enough, that it doesn't go stale/drift as configuration changes.
