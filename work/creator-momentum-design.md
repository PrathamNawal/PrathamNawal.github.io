# Creator Momentum: tools for an assistant, with no language model inside

What is and is not agentic in a YouTube forecasting service with MCP tools, the model behind it, its guardrails and what has not been tested.


This is not an agent. It is a forecasting model with six tools that an AI assistant can call. The design rule: **every number comes from code that can be tested. An assistant can ask for it and explain it, but does not produce it.**

## The design at a glance

The forecast is tested code. How an assistant uses it is not tested.
Creator Momentum architecture. No language model runs inside it. Open risk: nothing checks what an assistant says about a forecast.

- What the assistant reads: Server instructions (What a breakout means. Always mention the data source and warnings); 6 tool descriptions (Taken from the code); Tool results (Numbers, notes and model version). Asked, not enforced: Code cannot make an assistant repeat a warning or a range.
- People: Analyst or product manager (Asks about a video or a channel)
- Calling assistant: not part of this project: Claude or another MCP client (Picks a tool and words the answer. Never evaluated)
- One service: FastAPI and MCP: 6 tools (Video, rising list, channel, raw numbers, history, model info); Forecast card (One MCP App view for four of the tools); Web API (The same functions, without an assistant)
- Forecast model: Gradient boosting (Three models: low, middle, high); Breakout score (Forecast against the channel's usual)
- Data and records: YouTube Data API (Public numbers, titles and channel names. Titles are written by strangers); Snapshots (Rolling 30 days, used for training); Prediction history (Forecasts and day-7 outcomes)
- Release loop: Daily retrain (On the latest 30 days); Gate (Beat the lookup and the live model, stay calibrated, clean data. Does not check breakout calls); Weekly monitor (Live error and input drift). If the gate fails: The live model stays. A person can force a release.
- Hosting and limits, free tiers: Render (Hosts the service. Sleeps when idle); GitHub Actions (Collects, retrains, monitors); Supabase (Keeps the history); Access (Token for YouTube calls. 10,000 units a day)

A saved call from 7 December 2026, replayed in the demo
1. Someone asks: A question about one video. This case: A chess game stream.
2. A tool is chosen: The assistant calls one tool. This case: predict_video. The demo used a stand-in host, so no model chose it.
3. Server reads YouTube: Current views and channel numbers. This case: 2.86 million views after 16.7 hours.
4. Model forecasts: Day-7 views with an 80% range. This case: 3.06 million. Range 2.86 to 4.99 million.
5. Score it: Compare with the channel's usual. This case: 23.9 times usual: a breakout.
6. Show it: A card, or the same data as text. This case: Forecast card.
7. Check later: After day 7, attach the real views. This case: The saved output has no outcome.

| Layer | Choice | Main reason |
|---|---|---|
| Shape | Tools over MCP, no agent of its own | The product is meant to be used inside Claude |
| Server | One FastAPI service for MCP and web API | One free instance covers both |
| Model | Quantile gradient boosting | Table-shaped data, and a range as well as a number |
| Memory | Prediction history in Supabase | Forecasts can be checked against day 7 |
| Screen | One MCP App view | One thing to cache and test |
| Release | Automatic gate | Daily retraining is only safe with one |

## One agent or several

Neither. No language model runs in the server, the training job or the monitor.

The only language model is the one the user brings, such as Claude. It chooses a tool and words the answer. The server does not control it, and it has not been evaluated.

Claude Code, an AI coding agent, wrote the code. That is how the project was built, not how it runs.

A reason to add one: a test showing that assistants fail at a multi-step job, such as comparing several channels, using these tools.

## Framework: no agent framework

The server uses the official MCP Python SDK and FastAPI. The SDK handles the protocol and builds each tool's definition from the code. What the assistant is told stays in one file, in two places: the server instructions and the tool descriptions.

The design log explains the single service. It records no comparison of MCP libraries.

## Model and reasoning

There is no reasoning level to set. The forecast comes from scikit-learn models that predict a low, middle and high growth in views.

| What I gained | What it cost |
|---|---|
| A range that is measured against reality | No understanding of what a video is about |
| No per-call model bill, and no system packages to install | Little to go on in the first hours |

The log rejects two alternatives. Deep sequence models had too little data per video. Language model estimates were not calibrated. Neither was run as a comparison.

Trees are added until a later set of videos stops improving, or at 600. In the 26 December release, two of the three models hit 600. Other settings have not been searched.

In the 26 December release, the average miss on a log scale was 0.78 for videos 1 to 3 hours old. It was 0.11 for videos 2 to 4 days old.

## The harness

With no model inside, the harness is what an outside assistant sees.

### Instructions
The full server instructions:

```text
Forecasts how many views a YouTube video will have 7 days after publishing, focused on India. breakout_score = forecast day-7 views / the channel's usual views: the median day-7 views of its recent uploads of the same format when known (channel_baseline=recent_median), otherwise its lifetime average views per video (channel_baseline=lifetime_average). (>=3 breakout, >=1.5 above usual, 0.67-1.5 typical, <0.67 below usual). range_80pct is an 80% prediction interval. Always mention the model's data_source and any warning to the user. Forecasts are most reliable for videos 6-72 hours old. Every forecast is saved; use prediction_history to review past forecasts against real day-7 outcomes.
```
### Tools
| Tool | What it does |
|---|---|
| predict_video | Forecast one public video |
| rising_videos | Rank recent trending videos by breakout score |
| channel_momentum | Score a channel's latest uploads |
| predict_from_stats | Forecast from numbers you type, with no YouTube call |
| prediction_history | Past forecasts beside what happened |
| model_info | Version, data source and accuracy |

- The first three and the history tool can show the card.
- Expected failures return as readable errors, not crashes.
- Limits such as list length are clamped in code.
### Memory
**Short term:** none. The server is stateless between calls. It caches some YouTube lookups for 10 minutes. The conversation lives in the assistant.

**Long term:** the prediction history. The server writes a row for each forecast when history is set up. It adds the real outcome later. Rows are deleted after 30 days. Training does not read them.
### Settings
| Setting | Value |
|---|---|
| Range | 80% |
| Breakout | 3 times the channel's usual |
| Labelled videos before a real model can ship | 1,000 |
| Better than the lookup, at least | 5% |
| Share of results inside the range | 72% to 88% |
| Segment may get worse by | up to 5% |
| Bad data dropped, at most | 20% |

## Guardrails, and where they are weak

**Held by code:**

- A real-data model is never replaced by a simulated one.
- Forecast views cannot fall as time passes.
- Very young and old videos get a note.
- The tools that call YouTube need a secret token, to protect the quota.

**Only asked of the assistant:** mention the data source and any warning.

**Weak spots:**

- Video titles and channel names are written by strangers. The server passes them to the assistant as they are.
- The gate ignores breakout calls. In the 26 December release, their precision slipped from 95.8% to 95.1% and the model still shipped.
- The scorecard wants the worst segment within 1.15 times the overall result. The gate does not enforce it. It reached 1.38 on 20 December and that model shipped.
- A person can force a release past the gate.

## How a change earns its place

Code changes run the tests. The repository has 42 tests, which use a fake YouTube service.

A new model must pass every check below on the same newest videos as the live one.

| Check | Rule |
|---|---|
| Against the lookup | At least 5% less error |
| Against the live model | Error no higher |
| Segments with 30 or more videos | None more than 5% worse |
| Range | Holds 72% to 88% of results |
| Data | No more than 20% dropped |

The budget is free tiers. Each collection run is capped at 1,500 YouTube units. No test covers whether an assistant picks the right tool.

## What changed, step by step

Dates are from 2026 and come from the commit history and design log.

| Date | Change | Why |
|---|---|---|
| 28 Nov | Model, tools and pipeline, on simulated data | Test the whole product early |
| 29 Nov | Prediction history and the card | Check forecasts later |
| 30 Nov | Splits by video and time, better ranges, champion gate | The first tests flattered the model |
| 6 Dec | Training split fixed, first real-data model | The retrain crashed, and the launch model was untested |
| 7 Dec | Outside scheduler added; long gaps lasted until 16 December | Scheduled runs were not starting |
| 9 to 26 Dec | The daily job released 15 more models | Each passed the gate |

## Experiments I would run next

None of these has been run.

| Question | Change one thing | Decide by |
|---|---|---|
| Do assistants pick the right tool? | A fixed set of questions | Right tool and inputs |
| Do they keep the warning and range? | Server instructions wording | Share of answers that keep both |
| Can a title steer an assistant? | Plant an instruction in a test title | Whether it is followed |
| Should breakout calls be gated? | Add precision to the gate | Releases blocked, and accuracy after |
| Should the worst segment be gated? | Enforce 1.15 | Releases blocked, and segment error |
| Is an agent of my own needed? | Add one for channel comparisons | Errors caught against cost and delay |

## Check it yourself

- [Server, tools and instructions](https://github.com/PrathamNawal/ML-projects/blob/master/ML%20projects/creator-momentum/app/server.py)
- [Training and release gate](https://github.com/PrathamNawal/ML-projects/blob/master/ML%20projects/creator-momentum/cm/train.py)
- [Design log](https://github.com/PrathamNawal/ML-projects/blob/master/ML%20projects/creator-momentum/docs/DECISIONS.md)
- [Current model record](https://github.com/PrathamNawal/ML-projects/blob/master/ML%20projects/creator-momentum/models/current/metadata.json)
- [Tests](https://github.com/PrathamNawal/ML-projects/tree/master/ML%20projects/creator-momentum/tests)