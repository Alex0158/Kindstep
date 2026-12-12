# Kindstep

![tag:innovationlab](https://img.shields.io/badge/innovationlab-3D8BD3)
![tag:hackathon](https://img.shields.io/badge/hackathon-5F43F1)

**Kindstep runs in ASI:One as White City Support.** After a difficult day, you might want someone to listen, a way to reach a local support worker or a low-cost evening out. Ask in one message. The agent can check both a support service and a theatre listing in the same turn.

Built for Merry Shipmas 2026 in London, on the Fetch.ai track. **Use fictional examples only.** This English-language prototype cannot provide clinical care, contact emergency services or make bookings.

**[Open White City Support in ASI:One](https://asi1.ai/ai/whitecitysupport)** · [Agentverse profile](https://agentverse.ai/agents/details/agent1q27tf0g5anxz56rrc5l2qvnu5fk00s0jkt7hrf6p0pv7dnrhm4gw5td8quf/profile)

> Find rated support and a play in White City.

The agent checks Parkview's contact details, the scope of its independent rating and the Lyric's schedule. It links to the sources and tells you when it cannot verify something.

Sign in to ASI:One and send the example above to **@whitecitysupport**. If the short link fails, [open the same agent by address](https://asi1.ai/ai/agent1q27tf0g5anxz56rrc5l2qvnu5fk00s0jkt7hrf6p0pv7dnrhm4gw5td8quf). No extra account or API key is required. The demo can only reply while the local Agentverse Mailbox receiver is online.

**Public agent address** `agent1q27tf0g5anxz56rrc5l2qvnu5fk00s0jkt7hrf6p0pv7dnrhm4gw5td8quf`

## What happens after you send a message

1. [The Python uAgent](agent.py) acknowledges the incoming message using the Agent Chat Protocol (ACP).
2. [The conversation handler](conversation.py) checks for urgent safety language first. For listening, it can use the ASI:One `asi1` model with the current message, with a local fallback. Rule-based matching selects the lookup tools, so unfamiliar phrasing can be missed.
3. [Support](support.py) and [events](events.py) can run in parallel. If one check fails, the agent can still return the other result. It reserves time to send the reply within a 15-second internal budget.

## Try it locally

Use Python 3.12 and a POSIX shell. The offline tests use simulated messages and web responses. The last three examples read public websites live. None of these commands starts a live Mailbox receiver or reports usage.

```sh
git clone https://github.com/Alex0158/Kindstep.git
cd Kindstep
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
export ENABLE_ASI_COMFORT=0
python -m unittest discover -s tests
python agent.py --local-test "I didn't get the job. I feel like a failure. Please just listen."
python agent.py --local-test "Find local human support in White City with an independent rating and tell me how to contact them."
python agent.py --local-test "Plan a nearby activity for me in White City tonight."
python agent.py --local-test "Find rated support and a play in White City."
```

Each command starts a fresh conversation. The listening example should acknowledge the rejection without suggesting an activity. For the combined request, check both sets of sources and their timestamps. If one source fails, the other result can still appear.

## Coverage and evidence

The English demo recognises White City, Shepherd’s Bush and Hammersmith. It checks a small set of public pages on each lookup. The sites receive requests for those pages without the conversation text.

- **Support** uses [Parkview Practice](https://parkvieww12.co.uk/services/social-prescribing/), [reception](https://parkvieww12.co.uk/contact-us/) and the [Care Quality Commission](https://www.cqc.org.uk/location/1-4445962348). The regulator rates the practice. Individual link workers have no verified rating here. Confirm fees and eligibility with reception.
- **Activity planning** checks the [Lyric Hammersmith Cinderella schedule](https://lyric.co.uk/shows/cinderella-2026/book-now/) and [fees](https://lyric.co.uk/shows/cinderella-2026/) within a 48-hour window, London time. Confirm seats and final prices with the venue. Film requests link to [Vue Westfield](https://www.myvue.com/cinema/westfield/whats-on) because this version cannot verify screening times.

### Live ASI:One check

On 12 December 2026, 14:43–14:46 GMT, a signed-in tester sent fictional English requests to an earlier build. Both links opened White City Support. Each time below runs from clicking Send to seeing the complete reply in the browser. Each request was checked once.

| Request | Observed reply | Time |
| --- | --- | ---: |
| Listen after a job rejection | Acknowledged the setback without suggesting activities | ≤9.183 s¹ |
| Find rated human support | Parkview contact details and the clinic’s “Requires improvement” rating for working-age people | 5.918 s |
| Plan an evening out | Lyric Hammersmith, *Cinderella*, 18:00 that day, from £17 including the levy. Seats unconfirmed | 5.593 s |
| Find support and a play together | Both Parkview and the Lyric performance | 4.419 s |
| Respond to immediate danger | Emergency guidance only | 4.512 s |
| Repeat the support request via the short link | Same Parkview result as the address link | 4.857 s |

¹ The listening reply was already visible at the manual check. This is an upper bound.

The optional conversation model and event usage reporting were off during that first check. With the model enabled at 14:59 GMT, a listening response took 6.636 seconds and a combined lookup took 5.475 seconds. At 15:13–15:15 GMT, the updated build handled a £25 outing request and completed a combined lookup in 6.184 seconds. Four live ACP acknowledgements started within 0.04 ms of handler entry, with SDK delivery confirmation in 192–521 ms. These are individual observations from the owner's account. Independent non-owner access remains unverified.

## Run your own receiver

For a separate live deployment, use [Agentverse](https://agentverse.ai/) and a private, persistent `AGENT_SEED` supplied through your environment. Never commit secrets. Choose your own `AGENT_NAME` and available `AGENT_HANDLE`. The public demo uses `whitecitysupport`.

1. Run `python agent.py --address` to check the derived public address.
2. For initial setup, run `python agent.py --live --stub --inspector`. Open the printed Inspector URL, connect your Agentverse Mailbox and use fictional messages only. This mode gives a fixed test reply.
3. Stop the stub, then run `python agent.py --live` with the same seed. This publishes the ACP manifest and starts the receiver. Keep one process online per identity.

By default each incoming message stands alone. Use `--verified-sessions` only after checking session isolation. Setting `ENABLE_ASI_COMFORT=1` and `ASI_ONE_API_KEY` allows listening turns to send the current text to the ASI:One model, including in local tests. Platform and model providers have their own data policies.

For authorised live use only, `--report-usage` with `MS_PROJECT_ID` and `MS_INGEST_KEY` sends the project ID, channel and a keyed pseudonym to Merry Shipmas. Reporting is adapted from the [Fetch starter](https://github.com/nerdconf/shipmas-starter/blob/main/fetch-agent/fetch_users_ping.py).

## Development notes

Built with [uAgents](https://github.com/fetchai/uAgents), [ASI:One](https://docs.asi1.ai/), HTTPX and Beautiful Soup. [requirements.txt](requirements.txt) pins the dependencies. OpenAI Codex assisted with implementation, tests and documentation. The linked services and libraries retain their own terms and licences.
