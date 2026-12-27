# CCA-F practice questions

30 practice questions for **Claude Certified Architect - Foundations** (CCA-F), written for this repo and spread across the exam's five domains by their official weights. Each question has one correct answer, as on the exam.

The first 8 questions are grouped under two practice scenarios written for this repo, the way the real exam groups its questions; the exam itself presents four of the six scenarios in its official guide, picked at random.

Choose your answer before you open the explanation.

**Want a timed run?** The [CCA-F page on Preporato](https://preporato.com/certificates/claude-certified-architect) has free sample questions and full-length timed practice tests in the exam's format, with a score for every domain.

| Domain | Exam weight | Questions here |
|---|---|---|
| Agentic Architecture & Orchestration | 27% | 8 |
| Tool Design & MCP Integration | 18% | 5 |
| Claude Code Configuration & Workflows | 20% | 6 |
| Prompt Engineering & Structured Output | 20% | 6 |
| Context Management & Reliability | 15% | 5 |

---

## Scenario 1: Retail support coordinator

> A retailer's support system uses a coordinator agent that receives each customer conversation and delegates to three subagents: an order-lookup agent with read-only order tools, a refund agent that can issue refunds, and a policy agent that searches the returns-policy knowledge base. Company policy: refunds above \$250 need a human's approval, and customers can come back to an open conversation within 7 days.

### Question 1

*Agentic Architecture & Orchestration*

The refund agent needs the order total, the purchase date and the customer's stated reason to decide eligibility. What should the coordinator include when it delegates the task?

- **A.** An instruction for the refund agent to ask the customer to repeat the details of the order
- **B.** The full raw transcript plus every earlier tool output, so that the refund agent misses nothing at all in its decision
- **C.** The specific facts it needs, written into the delegation prompt: order id, total, purchase date, stated reason
- **D.** Nothing extra, because subagents can read the coordinator's conversation history directly

<details>
<summary>Answer</summary>

**C.** Subagents in a hub-and-spoke design start with their own context window and see only what the coordinator passes to them, so C is the working design: the minimum necessary context, stated explicitly. D assumes an inheritance that doesn't exist. B spends tokens and attention on material the decision doesn't need, which is where lost-in-the-middle errors start. A makes the customer pay for a gap the coordinator could close with facts it already has.

</details>

### Question 2

*Context Management & Reliability*

The agent is working through its open conversations. Which of these situations requires a handoff to a human agent?

- **A.** A customer's question needs three tool calls and two policy lookups before it can be answered
- **B.** A customer asks for a \$400 refund on an order, and the returns policy clearly covers it
- **C.** The model reports a confidence score of 0.62 on its decision about a covered \$120 refund
- **D.** A customer writes in capital letters and says they are furious about a covered \$90 refund

<details>
<summary>Answer</summary>

**B.** The \$400 refund crosses the \$250 approval threshold, so the handoff is mandatory even though the policy covers the return (B). Sentiment alone (D) is no trigger when the request sits inside clear policy; the agent can acknowledge the frustration and resolve it. Self-reported confidence (C) is poorly calibrated and makes an unreliable trigger. Extra lookups (A) are the agent's job. The other standing trigger is an explicit request for a person, which the agent honors at once.

</details>

### Question 3

*Tool Design & MCP Integration*

The policy agent's knowledge-base search sometimes fails because the search service times out, and sometimes finds nothing because no policy covers the case. Both situations currently return an empty list. How should the tool respond instead?

- **A.** Raise an exception in both cases, so that the coordinator ends the conversation and a person follows up
- **B.** Keep returning an empty list in both cases, and let the agent keep retrying the search until a result finally comes back
- **C.** Return the closest-matching policy in both cases, so that the agent always has something it can cite
- **D.** A structured error for the timeout (type, retryable: true, what was tried), and a successful empty result for no match

<details>
<summary>Answer</summary>

**D.** D separates a transient failure from a valid empty result, and the two need different recovery: retry the search, or tell the customer no policy applies. With B, the agent can't tell an outage from a real answer and may report that no policy covers the case during an outage. A ends conversations over a recoverable timeout. C invents relevance, which leads the agent to cite a policy that doesn't apply.

</details>

### Question 4

*Agentic Architecture & Orchestration*

A customer returns four days later to continue a conversation about a pending refund. Separately, a supervisor wants to test a different resolution on a copy of that conversation without changing what the customer sees. Which pairing fits?

- **A.** Resume the customer's session to restore the full history, and fork a separate copy for the supervisor
- **B.** Fork the session for the customer, and resume the original session for the supervisor's experiment
- **C.** Start fresh sessions for both, and paste the last assistant message into each one's system prompt to carry the context
- **D.** Resume the same session for both, so that the customer and the supervisor see the same history

<details>
<summary>Answer</summary>

**A.** Resuming continues a session with its history intact, which is what the returning customer needs. Forking creates an independent branch from the same history, and changes in the fork never flow back, which is what the supervisor needs. A matches both. B swaps the two. D lets the supervisor's experiment change the customer's conversation. C throws away most of the context and relies on one message to carry it.

</details>

## Scenario 2: Nightly multi-repository audit

> A security team runs a nightly audit across 40 repositories. A coordinator spawns one scanner subagent per repository. Each scanner has `Read`, `Grep` and `Glob` plus a dependency-check tool. The coordinator merges the findings into one report for the morning stand-up and opens tickets for new critical issues.

### Question 5

*Agentic Architecture & Orchestration*

Which execution pattern fits the scanning stage and the report stage?

- **A.** Scan sequentially so each scanner can learn from the previous one's findings, then write the report in parallel sections
- **B.** Run the scans in parallel, then several report writers in parallel, and concatenate their outputs
- **C.** Fan out the 40 independent scans in parallel, then one merge step builds the report from normalized results
- **D.** Use one agent that scans all 40 repositories in a single context so it can spot cross-repository patterns

<details>
<summary>Answer</summary>

**C.** Independent work runs in parallel and dependent work runs in sequence, so the hybrid in C matches the data dependencies: the scans don't need each other, and the report needs all of them. A serializes independent work and slows the audit for no gain. D pushes 40 repositories into one context, which degrades attention and turns one failure into a total failure. B produces a report with no single view of the findings, which is what the merge step exists for.

</details>

### Question 6

*Context Management & Reliability*

Last night the audit crashed at repository 27. The rerun started again from repository 1 and opened duplicate tickets for findings already reported. Which change fixes both problems?

- **A.** Resume from a manifest of finished repositories, and key each ticket by repository and finding id
- **B.** Rerun all 40 repositories after a crash, and have someone close the duplicate tickets in the morning
- **C.** Ask the coordinator at startup which repositories it had already finished before last night's crash
- **D.** Give the coordinator a larger context window, so that it still knows which repositories it finished

<details>
<summary>Answer</summary>

**A.** A manifest lets the restarted coordinator continue from repository 27, and a key per finding makes ticket creation safe to repeat, so a replayed step can't open a duplicate (A). A context window (D) doesn't survive a process crash, whatever its size. The coordinator has no memory of the previous run to ask about (C), because the API is stateless. Cleaning up by hand (B) accepts both problems and pays for the scans twice.

</details>

### Question 7

*Tool Design & MCP Integration*

An engineer proposes giving every scanner the full tool set, including `Write`, `Bash` and the ticketing tool, 'in case they need it.' What is the best response?

- **A.** Accept the proposal, because more tools make the scanners more capable of handling unusual repositories
- **B.** Give the scanners every tool, and add a system-prompt rule that forbids them from writing anything
- **C.** Replace the scanner tools with Bash alone, since Bash can do everything the other tools do
- **D.** Keep each scanner on the read-only tools its job needs, and let only the coordinator open tickets

<details>
<summary>Answer</summary>

**D.** Least privilege scopes each agent to what its responsibility requires. D also keeps tool selection accurate and stops a misbehaving scanner from changing code or opening tickets. A widens the blast radius and adds selection noise for capabilities nobody uses. B relies on a probabilistic instruction to restrain a capability that should never be there. C hands the scanners the broadest tool of all.

</details>

### Question 8

*Context Management & Reliability*

The morning report said 'No critical issues found across all repositories.' The team later learns that six scanners hit their token budgets and skipped their largest files. What should the report format have required?

- **A.** A confidence score from each scanner, shown next to its findings in the merged report
- **B.** A coverage annotation from every scanner (files reviewed, files skipped and why) carried into the report
- **C.** Nothing in the report; the scanners needed a more capable model to finish within their budgets
- **D.** A longer narrative summary from each scanner, describing in detail what it looked at and what it concluded

<details>
<summary>Answer</summary>

**B.** Without explicit coverage, 'no issues found' can't be told apart from 'no issues found in the part that ran.' B makes the gap visible so the skipped files can be queued for a focused pass. Self-reported confidence (A) is poorly calibrated and says nothing about what was skipped. A longer summary (D) adds words without the counts. A stronger model (C) can still hit a budget, and the report would still hide it.

</details>

## Standalone questions

### Question 9

*Agentic Architecture & Orchestration*

After the first tool call, every follow-up request in your agent loop fails with a 400 error. Here is how the loop builds the next request. What is wrong?

```python
response = client.messages.create(model=MODEL, max_tokens=1024,
                                  tools=tools, messages=messages)
if response.stop_reason == "tool_use":
    call = next(b for b in response.content if b.type == "tool_use")
    result = run_tool(call.name, call.input)
    messages.append({"role": "user", "content": [{
        "type": "tool_result",
        "tool_use_id": call.id,
        "content": result,
    }]})
```

- **A.** `tool_result` blocks belong in the system prompt, where the model reads them before it reads any of the messages
- **B.** The assistant turn with the `tool_use` block is never appended, so the `tool_result` has no matching call
- **C.** The loop should set `tool_choice` to `any` after the first call, so the model keeps using tools
- **D.** `max_tokens` is too low for a tool loop, so the second request runs out of room for its result

<details>
<summary>Answer</summary>

**B.** The API is stateless, so each request must carry the whole exchange: the assistant message with the `tool_use` block comes first, then the user message with the matching `tool_result` (B). Without it, the `tool_use_id` points at nothing. A misplaces tool results, which go in a user turn. D and C change settings that have nothing to do with a malformed history.

</details>

### Question 10

*Agentic Architecture & Orchestration*

Your research agent uses the server-side web search tool. Some responses come back with `stop_reason` `pause_turn`, and the loop treats them as finished, returning half-done research. What is the correct handling?

- **A.** Run the web search locally and return a `tool_result` for it, so the loop can move to the next step
- **B.** Treat `pause_turn` the same as `end_turn`, since the paused response already contains the search results it found
- **C.** Raise `max_tokens` and send the original request again, so the search finishes in one response
- **D.** Send a follow-up request with the paused response appended as-is, so Claude continues the server-side work

<details>
<summary>Answer</summary>

**D.** `pause_turn` means a server-side tool loop reached its iteration limit mid-task. The documented handling is D: return the response as the latest assistant turn, and Claude picks up where it stopped. B is the bug in the question. A treats a server tool like a client tool; there is no `tool_use` for your code to answer. C restarts the work and pays for it twice.

</details>

### Question 11

*Agentic Architecture & Orchestration*

A team answers one-line FAQ questions from a two-page policy with a six-subagent pipeline: retriever, reader, drafter, tone checker, fact checker and formatter. Answers take 25 seconds and cost far more than expected. What is the best change?

- **A.** Collapse it to one model call with the policy in context, plus a light validation step if needed
- **B.** Cache each subagent's output, so that repeated questions skip the whole pipeline
- **C.** Run the six subagents in parallel under a coordinator, so that the steps no longer wait on each other
- **D.** Move every subagent to the most capable model, to cut the retries that slow the pipeline down

<details>
<summary>Answer</summary>

**A.** This is over-decomposition: the task is small, single-domain and fits in one context, so the subagents add orchestration cost without any isolation benefit, and A removes the overhead. Parallelizing (C) doesn't fit a chain where each step needs the previous step's output. D raises the cost of a design that shouldn't exist. B helps only with repeated identical questions and leaves the latency of the chain in place.

</details>

### Question 12

*Agentic Architecture & Orchestration*

A payments service's error rate spiked. The cause could be in code, configuration, infrastructure or a third-party API, and what to check next depends on what each check finds. How should the coordinator decompose the investigation?

- **A.** Run every conceivable check in parallel, with no coordinator, so that nothing is missed
- **B.** A fixed pipeline that runs the four checks in a set order, from the code through to the third-party API at the end
- **C.** Dynamic decomposition: plan next steps from each finding, with a token budget and iteration cap in code
- **D.** One prompt asking Claude for the root cause, with the error-rate graph attached

<details>
<summary>Answer</summary>

**C.** Open-ended investigations, where the next step depends on what you just learned, call for dynamic decomposition. Because that pattern costs more and can wander, C pairs it with limits enforced outside the model. A fixed pipeline (B) suits workflows that are known in advance. A wastes effort and leaves nobody to connect the findings. D asks for an answer without giving the model any way to gather evidence.

</details>

### Question 13

*Agentic Architecture & Orchestration*

Long research tasks sometimes use ten times the expected tokens, and nobody notices until the invoice arrives. Which design keeps each task within its budget?

- **A.** Set `max_tokens` to 50 on every call in the loop, so that no single response can become expensive
- **B.** Add up the tokens from each response's usage field, warn the model at 80%, and end the loop in code at 100%
- **C.** Put the limit in the system prompt: 'Keep each research task under 50,000 tokens, tool results and thinking included'
- **D.** Ask Claude after every turn how many tokens it has used so far, and stop when its answer passes the limit

<details>
<summary>Answer</summary>

**B.** Budgets are measured and enforced outside the model: the usage field gives the real count, the warning gives Claude a chance to wrap up, and the check in code always stops the loop (B). An instruction (C) has no enforcement behind it, and the model's own estimate (D) isn't a measurement. A tiny `max_tokens` (A) cuts off every response and does nothing about the input tokens that grow with each turn.

</details>

### Question 14

*Tool Design & MCP Integration*

A team's MCP server should (1) let Claude create Jira tickets, (2) expose the team's API schema files so a user can attach them as context, and (3) provide a reusable 'triage this incident' template with the team's severity rubric. Which MCP primitives fit, in that order?

- **A.** Resource, tool, prompt
- **B.** Prompt, resource, tool
- **C.** Tool, resource, prompt
- **D.** Tool, tool, tool

<details>
<summary>Answer</summary>

**C.** Creating a ticket is an action, so it's a tool. Schema files are read-only data for the client to browse and attach, so they're a resource. The packaged triage template is a prompt. C matches action, data and know-how in that order. D turns data and a template into callable functions. A and B put the action in the wrong primitive.

</details>

### Question 15

*Tool Design & MCP Integration*

Every developer on a team should get the same internal MCP server in Claude Code, and the server needs an API token. What is the right setup?

- **A.** A committed `.mcp.json` that defines the server and reads `${INTERNAL_API_TOKEN}` from the environment
- **B.** A wiki page with the command that each developer runs to add the server at local scope with their own token
- **C.** A committed `.mcp.json` with the token written into it, so that setup is a single step for every developer on the team
- **D.** The server in a committed `.mcp.json` and the token in `CLAUDE.md`, so that Claude can pass it to the server

<details>
<summary>Answer</summary>

**A.** Project scope reaches the whole team through version control, and environment variable expansion keeps the secret out of the repository (A). Each developer sets the variable once; without it, Claude Code warns and the server can't authenticate. C commits a credential. B relies on every developer repeating a manual step, and local scope never propagates. D puts a secret into the model's context, where it can leak through outputs or logs.

</details>

### Question 16

*Tool Design & MCP Integration*

When users ask to change their email address, Claude often calls `get_customer` instead of `update_customer`, then tells the user the change is done. Both tools exist. What is the first fix?

- **A.** Rename `get_customer` to `fetch_customer`, so that its name no longer sounds like it could change a customer record
- **B.** Add a system-prompt line telling Claude to use `update_customer` whenever a user asks for an update
- **C.** Remove `get_customer` from the agent, so that `update_customer` is the only customer tool left
- **D.** Rewrite both descriptions: what each does, when to use it, when to use the other, with `get_customer` read-only

<details>
<summary>Answer</summary>

**D.** Claude selects tools mainly from their descriptions, so overlapping or vague descriptions are the first thing to fix (D), and the boundary statements ('to change a record, use `update_customer`') are what resolve this confusion. A rename (A) changes little while the descriptions stay vague. A system-prompt patch (B) is weaker than fixing the routing signal itself. Removing the read tool (C) breaks every legitimate lookup.

</details>

### Question 17

*Claude Code Configuration & Workflows*

Your team has three requirements for everyone who uses Claude Code in the repository: prefer small functions, never read the `secrets/` folder, and format every file right after Claude edits it. Where does each one belong?

- **A.** The preference in a `PreToolUse` hook, the ban in `CLAUDE.md`, and the formatting as an allow rule in project settings
- **B.** All three as `PreToolUse` hooks in each developer's own `~/.claude/settings.json`, so that nothing is left to Claude
- **C.** All three in the committed `CLAUDE.md`, marked IMPORTANT, so that Claude reads them at the start of every session
- **D.** The preference in `CLAUDE.md`, the ban as a deny rule in project settings, the formatting in a `PostToolUse` hook

<details>
<summary>Answer</summary>

**D.** Match the mechanism to the requirement: a preference is guidance, a prohibition is a deny rule that Claude Code enforces, and something that must happen after every edit is a `PostToolUse` hook (D). Capital letters (C) leave the ban and the formatting to the model's judgment. A puts the ban, the one rule that must never fail, in the only place that isn't enforced, and an allow rule approves actions without running any. B lives on single machines, and a `PreToolUse` hook fires before there is an edit to format.

</details>

### Question 18

*Claude Code Configuration & Workflows*

A nightly `claude -p` job repairs flaky tests. When a test can't be repaired, the run keeps trying until the pipeline's 6-hour timeout kills it, and last week one run cost \$180. Which change makes Claude Code end such a run itself?

- **A.** Add `--max-turns` and `--max-budget-usd` to the command, and have the job report which limit it reached
- **B.** Shorten the pipeline's timeout from six hours to one, so that each run has less time to spend money
- **C.** Use `--append-system-prompt` to tell Claude to give up after five attempts and to keep an eye on its spending
- **D.** Switch the job to `--output-format json`, so that a script can read the cost from the result after each run

<details>
<summary>Answer</summary>

**A.** The two flags cap the agentic turns and the spend of a print-mode run. Neither has a default, so without them nothing inside Claude Code ends the loop, and the result says which limit was reached, so the test can go to a person (A). A shorter timeout (B) still kills the run from outside, without a usable result. An instruction (C) is a request the model may not follow. Reading the cost afterwards (D) reports the bill without limiting it.

</details>

### Question 19

*Claude Code Configuration & Workflows*

A `PostToolUse` hook on `Write` scans each file Claude writes. It finds an API key in a file Claude just wrote and exits with code 2. What happens?

- **A.** Nothing happens, because exit code 2 is ignored for `PostToolUse` hooks on `Write`
- **B.** The write is cancelled and the file is never created, and Claude receives the hook's message
- **C.** The file is already written; Claude receives the hook's stderr message and can act on it
- **D.** Claude Code shuts down the session, because a secret was written to the repository

<details>
<summary>Answer</summary>

**C.** `PostToolUse` fires after the tool has run, so it can't undo the write; exit code 2 shows its stderr to Claude (C). To stop the write itself, the check belongs in a `PreToolUse` hook, where exit code 2 blocks the call, which is the behavior B describes. D and A describe behaviors that don't exist.

</details>

### Question 20

*Claude Code Configuration & Workflows*

A developer asks Claude Code to migrate 40 files from a callback-based API client to async/await. The change touches shared types, and there are two reasonable migration strategies. What is the best way to start?

- **A.** A `CLAUDE.md` rule saying 'use async/await', so Claude converts each file it touches
- **B.** Plan Mode: Claude explores the codebase and proposes a migration plan to review before any change
- **C.** One prompt for the whole change, then a careful review of the final diff across all 40 files
- **D.** Direct execution, file by file, fixing each problem as it appears and running the tests as it goes

<details>
<summary>Answer</summary>

**B.** Multi-file, cross-cutting changes with more than one valid approach are Plan Mode's case (B): the strategy gets agreed before 40 files move. D and C commit to an approach before anyone has compared the options, and a wrong choice is expensive to unwind. A states a preference without planning the migration.

</details>

### Question 21

*Claude Code Configuration & Workflows*

A team's dependency-audit skill prints thousands of lines of output, and teammates complain it floods the main conversation. Which frontmatter change fixes this?

- **A.** `allowed-tools: Read`, so the skill can only read files while it runs
- **B.** `disable-model-invocation: true`, so the skill only runs when someone calls it
- **C.** `context: fork`, so the skill runs in an isolated subagent and returns its result
- **D.** `model: haiku`, so the skill's work is done by a faster, cheaper model

<details>
<summary>Answer</summary>

**C.** `context: fork` (C) runs the skill in its own subagent context, so the verbose work stays out of the main conversation. B only stops Claude from invoking the skill automatically; the output still floods the conversation whenever someone runs it. A changes which tools are pre-approved and D changes the model, and neither moves the output.

</details>

### Question 22

*Claude Code Configuration & Workflows*

A monorepo has `*.test.tsx` files in 60 component folders. The team wants its testing conventions in context whenever Claude works on a test file, and left out the rest of the time. What should it use?

- **A.** A section with the title 'For test files only' near the top of the root `CLAUDE.md`
- **B.** A file in `.claude/rules/` with `paths: ["**/*.test.tsx"]` in its frontmatter
- **C.** A `CLAUDE.md` file with the testing conventions in each of the 60 component folders
- **D.** A skill with the testing conventions, which developers call before they edit a test

<details>
<summary>Answer</summary>

**B.** A glob rule follows the file type wherever the files sit, and it loads only when Claude works with a matching file (B). Sixty copies (C) drift apart, and each one loads for every file in its folder, tests or not. The root `CLAUDE.md` (A) loads in every session, whatever the section is called. A skill that somebody has to call (D) depends on people remembering it.

</details>

### Question 23

*Prompt Engineering & Structured Output*

A code-review prompt says 'Be thorough but avoid nitpicks.' Reviews flag style issues inconsistently and miss SQL injection. Which rewrite fixes the cause?

- **A.** 'Report only SQL injection, XSS, authentication bypass and secrets in code, at high or critical severity; skip formatting and naming.'
- **B.** 'Be conservative with your comments, and only raise issues that a senior reviewer would raise.'
- **C.** 'You are a world-class senior security engineer reviewing production code for a large bank.'
- **D.** 'Be extremely thorough, never miss anything, and comment on every issue you see, however small it seems.'

<details>
<summary>Answer</summary>

**A.** Vague instructions produce inconsistent behavior because the model has to guess the threshold. A names the categories, the severity floor and the exclusions, and anyone reading a review can check whether it followed them. D and B push the same vague guidance in two directions. A role line (C) without criteria leaves the same guesswork.

</details>

### Question 24

*Prompt Engineering & Structured Output*

A classifier should flag support tickets that mention a physical safety risk. In testing it flags every ticket containing the word 'fire', including 'firewall rules reset after update.' What is the best few-shot improvement?

- **A.** Twenty examples of genuine safety tickets, so the model sees many cases of what to flag
- **B.** A higher effort level, so the model thinks harder about each ticket before labeling it
- **C.** An instruction in the prompt: 'Don't be fooled by keywords; read the whole ticket and judge the actual risk first.'
- **D.** Two to four examples: the firewall ticket labeled not-safety with a reason, a real safety ticket, an ambiguous one

<details>
<summary>Answer</summary>

**D.** Few-shot examples teach reasoning and edge cases best when they include something the model should leave alone, so the tricky negative in D is the example that matters. A piles on positives and teaches nothing about the false positives. C is vague guidance. More effort (B) leaves the misunderstanding in place, because nothing shows the model where the boundary is.

</details>

### Question 25

*Prompt Engineering & Structured Output*

An invoice pipeline uses structured outputs, with a JSON schema in `output_config.format`, so its responses parse cleanly. A teammate wants to delete the remaining checks before the data goes to accounting. Which check does the pipeline still need?

- **A.** None, because a response that matches the schema is also correct for the document it came from
- **B.** One that repairs missing commas and brackets, because the schema doesn't guarantee valid JSON syntax
- **C.** One that asks Claude whether its answer followed the schema, and retries whenever Claude says no
- **D.** One that confirms `stop_reason` is `end_turn` and that the line items add up to the stated total

<details>
<summary>Answer</summary>

**D.** Structured outputs guarantee the format of a completed response. A refusal or a `max_tokens` cutoff can still break the schema, so the stop reason comes first, and only your own code can tell whether the numbers are right (D). Syntax repair (B) solves a problem that constrained decoding already removed. Asking the model to grade its own compliance (C) adds a probabilistic step where a check in code is available. A confuses a valid format with correct values.

</details>

### Question 26

*Prompt Engineering & Structured Output*

An extraction fails validation because `invoice_date` came back as 2026-04-31, a date that doesn't exist. What should the retry request contain?

- **A.** The original document, the failed output, and the specific error, with an instruction to correct only that field
- **B.** The failed output and the words 'try again', so the model knows its first answer was rejected
- **C.** The original document again with no other changes, since the model gets the date right on most of its other attempts
- **D.** The same request sent to a more capable model, which is less likely to produce an invalid date

<details>
<summary>Answer</summary>

**A.** A useful retry tells the model exactly what failed ('`invoice_date` 2026-04-31 is not a valid date') and gives it the source to fix it against (A). C repeats the conditions that produced the error. B removes the source the model needs to correct the date. D changes the model without telling it what went wrong.

</details>

### Question 27

*Prompt Engineering & Structured Output*

A product team wants to move its live chat assistant to the Message Batches API to cut costs in half. What is the right assessment?

- **A.** Approve it, provided the app polls for results every second so replies appear without delay
- **B.** Reject it: batches have no latency guarantee (up to 24 hours), so cut costs with caching or a cheaper tier
- **C.** Approve it: users get the same quality at half the price, and the savings fund other features
- **D.** Reject it, because batch requests can't include a system prompt or the conversation history

<details>
<summary>Answer</summary>

**B.** The batch discount comes with asynchronous processing and no latency guarantee, which rules it out for anyone waiting on an answer: most batches finish within an hour, but some take up to 24 (B). C ignores the latency. Polling (A) doesn't speed up processing. D is false: batch requests take the same parameters as regular Messages requests.

</details>

### Question 28

*Prompt Engineering & Structured Output*

One prompt asks Claude to extract 30 fields from a contract, normalize every currency, classify the risk clauses and write an executive summary. Results vary from run to run, and errors are hard to trace. What is the best restructuring?

- **A.** The same single prompt on a more capable model, which can hold all four jobs in mind at once
- **B.** Ask for the executive summary first, then the fields, so the summary frames the extraction
- **C.** A chain of focused prompts (extract, validate, normalize, classify, summarize), each with its own checks
- **D.** The same single prompt with each requirement marked IMPORTANT in capitals, so that none of the four jobs is skipped

<details>
<summary>Answer</summary>

**C.** Prompt chaining gives each stage one job and a validation point, so a failure shows up in the stage that caused it (C). Emphasis (D) doesn't reduce the number of jobs in one prompt. A stronger model (A) may help a little and leaves errors untraceable. Reordering (B) builds the summary on fields nobody has checked yet.

</details>

### Question 29

*Context Management & Reliability*

To control cost, a support chat sends only the last 15 turns with each request. In long conversations the agent asks again for the order number and quotes the wrong refund amount, although the customer gave both at the start. What is the best fix?

- **A.** Tell the agent in the system prompt to remember every order number and amount that the customer mentions
- **B.** Widen the window from 15 turns to 30, so that the details stay visible for longer in most conversations
- **C.** Summarize the older turns in one short sentence, so that the agent knows what the customer wrote about
- **D.** Keep order numbers, amounts and dates in a case-facts block that goes into every request with the window

<details>
<summary>Answer</summary>

**D.** A sliding window drops whatever leaves it, so exact facts need a place outside the window: extract them into a structured block and send it every time (D). A wider window (B) moves the moment the facts disappear and raises the cost of every request. A one-sentence summary (C) is where exact values get blurred. The model can't remember what isn't in the request (A), because the API is stateless.

</details>

### Question 30

*Context Management & Reliability*

Two internal documents disagree about the warranty period: a 2024 policy says 12 months and a 2026 update says 24 months. What should the agent's answer do?

- **A.** Decline to answer until someone in the policy team fixes the conflicting documents
- **B.** Average the two values and state 18 months, so the answer reflects both of the documents
- **C.** Answer with attribution: both values, their documents and dates, the newer one as likely current, and a flag
- **D.** State 24 months without mentioning the conflict, because the newer document always takes precedence over the older one

<details>
<summary>Answer</summary>

**C.** Provenance keeps each claim tied to its source and flags the conflict for review instead of settling it silently (C). Silently picking one value (D) is the tested anti-pattern even when the choice happens to be right, because nobody learns that the documents disagree. B produces a number neither source supports. A withholds an answer the agent can give with a caveat.

</details>

---

## Where to go next

- **Review by domain.** If your misses cluster, re-read those domains in Part II of the [CCA-F study guide](./guide.md):
  - [Agentic Architecture & Orchestration](./guide.md#domain-1-agentic-architecture--orchestration-27)
  - [Tool Design & MCP Integration](./guide.md#domain-2-tool-design--mcp-integration-18)
  - [Claude Code Configuration & Workflows](./guide.md#domain-3-claude-code-configuration--workflows-20)
  - [Prompt Engineering & Structured Output](./guide.md#domain-4-prompt-engineering--structured-output-20)
  - [Context Management & Reliability](./guide.md#domain-5-context-management--reliability-15)
- **Practice at full length.** The [CCA-F page on Preporato](https://preporato.com/certificates/claude-certified-architect) has free sample questions and full-length timed practice tests (paid) in the exam's format, with a score for every domain.

Found a mistake in a question? [Open an issue](https://github.com/preporato/claude-certification-guide/issues/new?template=outdated-fact.yml) and we'll fix it.

*These questions were written for this repo and are not taken from the exam. Not affiliated with Anthropic.*
