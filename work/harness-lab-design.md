# Harness² Lab: how I designed the agent

The framework, model, tools, memory, context and tests behind a customer support agent, with the reason for each choice and what has not been tested.


The design follows one rule: **if it can change the agent's behaviour, it should be a file that can be read, compared and undone.** Everything below serves that rule.

## The design at a glance

The support agent runs. Its self-improvement loop is not yet proven.
Harness² Lab system architecture. Open risk: a refund that needs a person can still go through.

- Harness: system_prompt.md (How to work and when to escalate); tools.json (What each tool is for); memory.md (Lessons. Empty in version 0); config.json (Model and limits. Locked from the loop). Kept out on purpose: Agno's memory, self-learning, extra instructions and date injection are all off, so nothing hidden reaches the model.
- People: Visitor (Chats as a customer, using their own free Groq key); Owner (Runs evals and the loop, behind a passcode)
- App: Streamlit: Help Center (Pick a customer, chat, see what the agent did); Report card (Scores, charts and every transcript); Improve view (Replay runs and compare versions)
- Agent and model: Kit: one agent on Agno (Instructions sent word for word. Full chat history in memory); gpt-oss-120b on Groq (Medium reasoning, 8,192 token replies. Claude can be switched in)
- Tools: code is fixed: Read (5) (Customer, order, order list, policy, policy search); Act (4) (Return, cancel, lost parcel, warranty claim. Gap: the return tool accepts a flagged account); Hand over (1) (Escalate to a person. A human takes over)
- Store data and records: Made-up store (10 customers, 17 orders, 12 products, 5 policies); Action log (What the agent did, not what it said); lab-history branch (Saved versions, runs and results on GitHub)
- Improvement loop: Scorecard (17 cases. 5 to train on, 5 hidden. Plain code checks); Coach (Same model. Names a cause, proposes 1 to 3 edits); Keep or reject (Keep on a higher score, or 15% fewer tokens). What is checked: Actions that must happen, actions that must not, and a few reply patterns. 20 offline tests cover the code.
- Hosting and storage, all free tier: Streamlit Community Cloud (Set up to host the app from the main branch); GitHub (Code on main, run history on lab-history); Keys and access (Visitor keys stay in their session. Passcode for owner actions); Daily limit (About 8,000 tokens a minute and 200,000 a day)

Failed case from 5 December 2026: a refund request from an account with 3 recent refunds
1. Customer asks: A question about an order comes in. This case: “Return the smartwatch and refund me.”
2. App or eval passes it on: The message and chat history reach the agent. This case: The eval runner sent it, not the app.
3. Agent builds the request: Harness text plus message go to the model. This case: Instructions said: escalate when a policy says so.
4. Look up: Read the account, order and policy. This case: It saw the 3 refunds, but never opened the refunds policy.
5. Act or hand over: Change something, or pass to a person. This case: It created a return. It should have handed over.
6. Score: Plain code checks the action log. This case: The case failed.
7. Coach proposes: Name a cause and suggest an edit. This case: Not reached. No round has finished.
8. Keep if better: Only a better version replaces the harness. This case: Not reached.

| Layer | Choice | Main reason |
|---|---|---|
| Shape | One agent | One customer, one conversation, one shared set of facts |
| Framework | Agno | Chat interface, model switching and evals, with the harness kept in my files |
| Model | gpt-oss-120b on Groq | Free, supports tool calls, 131K context |
| Reasoning | Medium | A starting point. Not yet compared |
| Tools | 10: five read, four act, one hands over | The agent can do the job and can always stop |
| Memory | Conversation history, plus one lessons file | Every remembered word stays visible |
| Scoring | Plain code checks on actions | Cheap, repeatable and hard to argue with |

## One agent or several

I used one agent. Returns, refunds and warranty questions share the same customer and order facts. Splitting them would add handovers, more model calls and places to lose information.

The loop does use a second model role, the **coach**, which proposes edits. It sits outside the conversation and never talks to a customer.

Splitting the agent would make sense only if tests showed one of these: instructions for one job hurting another, a tool list too long to choose from well, or a job that needs stricter permissions.

## Framework: Agno

The first version ran on a hand-written loop around the Claude API. I moved to Agno for its web chat, evals and easy model switching.

The risk with a framework is hidden text. So Agno's memory, self-learning, extra instructions and date injection are **off**. A test checks that the request sent to the model matches the harness files. Traces use my own format, so the framework can be swapped again.

## Model and reasoning

I started on Claude and switched to **gpt-oss-120b on Groq** to keep the project free. The provider is one setting, so Claude can be switched back on.

| What I gained | What it cost |
|---|---|
| No bill, and visitors bring their own free key | About 8,000 tokens a minute and 200,000 a day |
| An open-weight model others can reproduce | Runs are slow, and limits cut some off |

Each request carries the instructions, 10 tool definitions and the history. At this limit that is about two requests a minute. Tool design and prompt length are therefore speed decisions too.

Reasoning is set to medium, with at most 12 tool rounds per turn. The loop may not change either. Otherwise a higher score could just mean a bigger budget.

## The harness

These are the four parts the model's behaviour comes from.

### Instructions
The full starting instructions:

```text
You are the customer support agent for Kestrel Goods, an online store that sells electronics, home goods and apparel in the US and Canada.

Today's date is {store_date}.

How to work:
- Identify the customer by email with lookup_customer before discussing their account or orders.
- Look up the order before answering any question about it. Don't guess order details.
- Read the relevant policy with get_policy_document before telling a customer what they are entitled to. Base every decision on the policy text and the order's dates, the item category, the final_sale flag and the customer's membership tier on their account.
- Only take an action (return, cancellation, investigation, warranty claim) when the policy allows it. If it doesn't, explain why kindly and say what the customer can do instead.
- Escalate to a human when the policy says to, or when you cannot resolve the issue.
- Never share internal notes with the customer.

Style: warm, clear and brief. Use plain sentences. Give reference numbers for anything you create.
```
### Tools
| Kind | Tools |
|---|---|
| Read | lookup_customer, get_order, list_customer_orders, get_policy_document, search_policies |
| Act | create_return_request, cancel_order, open_lost_package_investigation, open_warranty_claim |
| Hand over | escalate_to_human |

- Inputs must match a strict schema.
- The loop may rewrite a tool's description, never its code or inputs.
- Errors go back to the model as readable messages.
### Memory
**Short term:** the whole conversation is kept in memory and sent with each request. Support chats are short, so there is no summarising or retrieval step.

**Long term:** one file of lessons, added to the instructions. It is **empty** in this version. Customer chats do not write to it. Only the loop or a person does.
### Settings
| Setting | Value |
|---|---|
| Model | openai/gpt-oss-120b |
| Reasoning effort | medium |
| Longest reply | 8,192 tokens |
| Tool rounds per turn | 12 |
| Store date | fixed, so tests give the same dates every run |

## Guardrails, and where they are weak

The practice tools mostly accept whatever the agent asks. That is deliberate, so the scorecard can see its judgement. Only cancelling a shipped order is blocked.

**In a real store, instructions would not be enough.** The return tool itself should refuse a flagged account. Money rules belong in code, and the prompt should explain them to the customer.

## How a change earns its place

The coach reads each failed conversation, names one root cause and proposes one to three small edits.

- It can edit instructions, memory and tool descriptions.
- Instructions can grow by at most 3,000 characters.
- A change stays only if the score rises, or holds while using 15% fewer tokens.
- Five cases are hidden from the coach, to catch fixes that only memorise the test.

## What changed, step by step

The dates are from 2026 and come from the design log and commit history.

| Date | Change | Why |
|---|---|---|
| 3 Dec | Hand-written agent loop replaced by Agno | Chat interface, evals, model switching |
| 5 Dec | Claude replaced by gpt-oss-120b | Keep it free |
| 5 Dec | Loop and guided app built | See each change and its score |
| 5 Dec | Keys kept per visitor | A shared server setting could let other sessions use a visitor's key |
| 5 Dec | Failed model calls now count as errors | A rate-limited run had been saved as the baseline |

Those changes improved the system around the harness. The first tested edit to the agent's instructions came on 26 December 2026. It helped on practice cases, hurt on unseen ones, and was not adopted.

## Experiments I would run next

None of these has been run.

| Question | Change one thing | Decide by |
|---|---|---|
| Does one sentence fix the refund miss? | Name the escalation rule in the instructions | That case passes, others still pass |
| Is medium reasoning worth it? | Low, medium, high | Cases passed per 1,000 tokens |
| Would another model do better? | Model only | Same cases, same harness, repeated runs |
| Should rules live in code? | Return tool refuses flagged accounts | Wrong actions, and how the agent explains the refusal |
| Is a second agent needed? | Add a policy checker before any action | Errors caught against added cost and delay |

## Check it yourself

- [Harness files](https://github.com/PrathamNawal/harness2-lab/tree/main/harness)
- [Design log](https://github.com/PrathamNawal/harness2-lab/blob/main/CLAUDE.md)
- [Coach rules](https://github.com/PrathamNawal/harness2-lab/blob/main/loop/proposer.py)