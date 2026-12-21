# Ridealong

[![CI](https://github.com/dsvxmedia/ridealong/actions/workflows/ci.yml/badge.svg)](https://github.com/dsvxmedia/ridealong/actions/workflows/ci.yml)

## The question

When sensors flag thousands of events a day, how do you keep the noise out before it reaches a person, and before it costs a model call?

Fleet safety coaching runs on trust. If a system flags GPS glitches, road shadows or deliberate controlled stops as violations, managers stop acting on it. Ridealong triages dashcam safety events with a plain code check first, so false triggers never reach the model, then scores the real ones and drafts coaching for a person to review. A ride-along is how a safety manager coaches a driver in person; this prepares that conversation, it doesn't replace it.

## What it does

1. **Gate.** Four fixed rules reject likely false triggers in plain Python, before any model call.
2. **Investigate.** For events that pass, Claude runs a short tool loop: driver history, event details, route conditions.
3. **Score.** Claude returns a validated 1 to 10 risk score with a category.
4. **Draft.** Low-risk events get a self-review prompt for the driver. Higher-risk events get a manager coaching script, and the top score gets an urgent script flagged for supervisor review.

| Score | Category | Route | Output |
|-------|----------|-------|--------|
| 1-3 | LOW | `SELF_REVIEW` | Three reflection questions and a clip prompt |
| 4-6 | MEDIUM | `MANAGER_COACHING` | A short coaching script |
| 7-9 | HIGH | `MANAGER_COACHING` | A full script and an escalation note |
| 10 | CRITICAL | `IMMEDIATE_INTERVENTION` | An urgent script and mandatory supervisor review |
| none | none | `REJECTED` | The gate's reason; no model call |

Everything is a draft for a person. Nothing is sent to a driver, and nothing here makes an employment or disciplinary decision.

## See it work

```
$ python demo.py --all

Running 8 events through triage agent...

  harsh_braking_001              Marcus        9/10   COACHING
  speeding_low_002               Sarah         2/10   SELF_REVIEW
  phone_distraction_003          Devon         10/10  IMMEDIATE
  following_close_004            Maria         5/10   COACHING
  drowsy_driving_005             James         8/10   COACHING
  harsh_braking_006              Devon         7/10   COACHING
  shadow_trigger_007             --            --     REJECTED   <- pre-flight
  ambiguous_008                  --            --     REJECTED   <- pre-flight

Summary:
  6 events triaged   (4.4s avg)
  2 rejected by confidence gate (0.09s avg)  <- not LLM calls
```

The rejected events take 0.09 seconds because they never reach the API. The web UI (`uvicorn api.index:app --reload`) streams each step of the triage as it happens.

## Under the hood

```
Safety event
     |
     v
confidence_gate()              plain Python, rejects false triggers
     | proceed
     v
Claude tool loop (claude-sonnet-4-6, max 8 steps)
  get_driver_history()         90-day record and trend
  get_event_context()          speed, G-force, camera confidence
  get_route_conditions()       road type, hazards, time of day
  score_risk()                 validated Pydantic output, 1-10
     |
     +-- 1-3   self-review prompt
     +-- 4-9   manager coaching script
     +-- 10    immediate intervention
     |
     v
server-sent events -> FastAPI -> browser or CLI
```

```
src/agent/triage_agent.py      the tool loop, the step cap and the stream
src/tools/confidence_gate.py   the four gate rules
src/tools/                     driver, event and route context tools
src/data/                      the sample drivers and events
src/models.py                  Pydantic models for every structured output
api/index.py                   FastAPI app, streaming route, rate limit
templates/, static/            the web UI
docs/EVALUATION.md             how this would be measured in production
```

Stack: Python 3.12+, the Anthropic Python SDK, FastAPI, Pydantic v2, Jinja2, pytest.

## Design decisions

- **The gate is code, not a prompt.** A prompt instruction can be reasoned around; a Python check that runs before the API call can't. Rejections cost nothing. The rules: camera confidence at least 0.5, GPS variance at most 20 meters, speed at least 5 mph, and hard braking at or under the speed limit with camera confidence under 0.90 is treated as a deliberate stop.
- **The schema is the tool.** `RiskScore.model_json_schema()` is registered as the `score_risk` tool's input schema, so the score arrives as a validated model, not free text parsed afterward.
- **Typed outputs at every step.** The draft tools have their own schemas too, so a coaching script can only carry `MANAGER_COACHING` or `IMMEDIATE_INTERVENTION`, and a self-review prompt must have exactly three questions.
- **A hard step cap.** The loop stops at 8 tool steps and raises an error, so a confused run can't keep spending.
- **Conversation state is kept by hand.** Each assistant turn and tool result is appended explicitly, and a test checks the exact structure after two tool calls.
- **Streaming that actually streams.** The route sends `X-Accel-Buffering: no` so proxies don't hold the events until the end.

## Verification

- **26 tests, no API calls** (`pytest tests/ -v`): the gate rules and both rejection fixtures, score validation and the boundaries between categories, the streaming format, routing for low and critical scores, message structure and the step cap. Rejection tests confirm the Anthropic client is never created.
- **CI runs the suite** on every push, with a placeholder key since every model call is mocked.
- [docs/EVALUATION.md](docs/EVALUATION.md) sets out how a real deployment would be judged: manager acceptance, repeat events, false positives and misses, with target numbers. These are targets for a pilot, not results.

## Limitations

- **The data is sample data.** Drivers, events and routes are fixtures in `src/data/` and `src/tools/`.
- **The gate thresholds are starting values,** not calibrated against real fleet data.
- **Not validated for safety, employment or disciplinary decisions.** It drafts; people decide.
- **No real auth on the web UI.** A shared demo token and an in-memory rate limit only.
- **The model chooses the route.** The prompt tells it which draft to write for each score, and the schemas check the result's shape, but code doesn't yet enforce the score-to-route mapping. Moving that into code is the next fix.
- **The streaming client doesn't reconnect** if a connection drops mid-triage.
- Cost figures in `demo.py` are estimates from token counts, not billed amounts.

## Credits

- **Donameche Jackson:** the question, the gate-first design and the human-review boundary.
- **Built with Claude Code:** both published commits are co-authored by Claude (counted 2026-12-20). The app itself calls Claude through the Anthropic Python SDK.
- Ridealong is an independent prototype. It is not affiliated with or endorsed by any fleet or telematics company.

## Get started

**Prerequisites:** Python 3.12 or later and an Anthropic API key.

```bash
pip install -e ".[dev]"
cp .env.example .env.local      # add ANTHROPIC_API_KEY
python demo.py --event harsh_braking_001     # one event, step by step
python demo.py --event shadow_trigger_007    # watch the gate reject it
python demo.py --all                         # all eight events
uvicorn api.index:app --reload               # web UI at http://localhost:8000
```

## License

[MIT](LICENSE).
