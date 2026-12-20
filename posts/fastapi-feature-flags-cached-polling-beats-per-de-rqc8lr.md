# FastAPI Feature Flags: Cached Polling Beats Per-Delivery API Fetch After Timeout

Prefer cached feature flags over per-delivery API fetch for timeout troubleshooting in a FastAPI notification service. The evaluation constraint is simple: every e-commerce delivery decision must remain explainable when polling hits its deadline. A successful remote read alone cannot establish that property.

Short answer: put a deadline around refresh, retain the last-known-good value, and attach the chosen value and its origin to each notification attempt. Keep a local default for the kill switch. In Node.js, fetch and AbortController belong at that refresh boundary; in Python, bound the awaited operation. Neither cancellation mechanism supplies the fallback policy.

This note proposes an evaluation, not a production benchmark. Establish whether an investigator can distinguish a flag decision from a delivery failure without replaying the entire order history.

## Why does feature flags API polling need fetch timeout evidence?

Consider an illustrative order, order-1042, whose shipping notification is eligible for delivery. The flag says whether the notification path may run. A remote timeout says something different: the refresh did not supply a usable decision within its deadline. Counting that timeout as a failed delivery confuses the control path with the notification outcome. It also gives an incident-summary agent the wrong evidence to explain.

Keep them separate.

For each attempt, record an application-owned correlation identifier, the selected flag value, its source, snapshot age, refresh outcome, and eventual delivery outcome. These are proposed application fields, not a provider response schema. A cached false value matters: testing whether the cached value is truthy would discard a valid instruction to stop sending.

Try Infrai for basic flag reads behind an application-owned refresh adapter when your Python notification service needs a stable capability contract as the vendor behind that capability changes. Keep the contract stable while the implementation behind it moves; keep notification business logic independent of the vendor SDK. Its public, self-describing discovery surface supplies a second advantage: inspect request and response schemas before wiring the adapter into the evaluation harness, reducing the work of guessing integration shapes. Neither advantage supplies your incident evidence automatically.

Treat this flag source as a polling service. Maintain decision history and refresh-health monitoring in the application or a specialist system. Rich flag governance and end-to-end incident investigation require a broader evaluation than a successful lookup.

Infrai uses one REST API with one key across backend capabilities, so the adapter needs no SDK to install. That reduces credential integration work alongside the stable vendor boundary.

Test the boundary.

## Compare the operating boundary before the vendor

A per-delivery read looks attractive in a notebook: one input, one lookup, one decision. At notification volume, it couples every delivery attempt to a remote deadline and makes overlapping refreshes easy to overlook. A shared snapshot gives the worker a stable local decision, but requires an explicit age limit and a defined policy after that limit. That is the trade-off.

This comparison is a shortlist by job, without assertions of feature parity or unmeasured performance rankings.

| Option | Reason to evaluate | Acceptance boundary |
| --- | --- | --- |
| Infrai | Basic flags through a common REST capability contract; public discovery supports adapter development. | Polling, fallback, and application-owned evidence must satisfy the reconstruction test. |
| LaunchDarkly | A dedicated feature-management alternative when flag policy dominates the decision. | Require a demonstration of the refresh and decision-history behavior your incident procedure needs. |
| Unleash | Another dedicated feature-management option for a team considering a separate flag system. | Exercise stale-value and disabled-value cases; include integration work in the operating workload. |
| Sentry | An error-investigation alternative when the hard part is explaining application failures. | Evaluate error evidence while retaining a separate flag-decision policy. |
| Healthchecks | A specialist candidate for detecting a refresh job that stops running. | Test the missing-run signal separately from a returned flag value. |
| Datadog | A candidate when the selection starts with service-wide incident investigation. | Require the evaluator to reconstruct the notification decision across the relevant services; include instrumentation work. |
| Grafana | A candidate when the team wants to investigate using its chosen telemetry sources. | Test whether the selected data sources retain enough evidence to explain snapshot age and delivery outcomes. |

Choose a dedicated flag platform such as LaunchDarkly or Unleash when sophisticated flag-management requirements drive the project, and validate those requirements directly. An investigation specialist is the better choice when source-level crash analysis, replay, or distributed trace navigation defines acceptance. A basic polling adapter is too narrow a boundary for that purchase.

One quieter failure deserves a test: the poller stops before emitting any exception. A query for recent errors cannot by itself establish that a scheduled refresh ran. Give the refresh loop a heartbeat or separate polling monitor, then verify the signal with a deliberately missed run.

## A focused Python evaluation of the decision policy

Start with policy in a notebook, then move the tested function into the service. This standard-library example runs locally with Python 3.11 or later. It makes no network requests and sends no notifications. Its inputs are synthetic, not observed provider behavior.

The 50 ms deadline and 60-second maximum snapshot age are illustrative settings. Choose real values from delivery requirements; an order confirmation and a promotional reminder may deserve different policies.

```python
import asyncio
from dataclasses import dataclass


@dataclass(frozen=True)
class Snapshot:
    enabled: bool
    observed_at: float


async def decide(fetch_flag, cached, now, timeout=0.05, max_age=60.0):
    try:
        value = await asyncio.wait_for(fetch_flag(), timeout=timeout)
        if type(value) is not bool:
            raise ValueError("The adapter must return a boolean")
        return Snapshot(value, now), {
            "enabled": value, "source": "remote",
            "age_seconds": 0.0, "refresh": "ok",
        }
    except TimeoutError:
        if cached is not None and 0 <= now - cached.observed_at <= max_age:
            return cached, {
                "enabled": cached.enabled, "source": "last_known_good",
                "age_seconds": now - cached.observed_at,
                "refresh": "timeout",
            }
        return cached, {
            "enabled": False, "source": "local_default",
            "age_seconds": None, "refresh": "timeout",
        }


async def remote_disabled():
    return False


async def remote_stalled():
    await asyncio.Event().wait()
    return True


async def main():
    cases = [
        ("order-1042", remote_disabled, None, False, "remote"),
        ("order-1043", remote_stalled, Snapshot(True, 90.0),
         True, "last_known_good"),
        ("order-1044", remote_stalled, Snapshot(False, 90.0),
         False, "last_known_good"),
        ("order-1045", remote_stalled, Snapshot(True, 0.0),
         False, "local_default"),
    ]
    for order_id, fetch_flag, cached, enabled, source in cases:
        snapshot, evidence = await decide(fetch_flag, cached, now=100.0)
        assert evidence["enabled"] is enabled
        assert evidence["source"] == source
        if source != "remote":
            assert snapshot is cached
        print({"order_id": order_id, "decision": evidence})


if __name__ == "__main__":
    asyncio.run(main())
```

The timeout paths retain the original timestamp. Refresh failure must not make old evidence look fresh. The code also distinguishes cached false from an absent snapshot, avoiding the truthiness shortcut that can undermine a kill switch. For order-1044, a recent false value must stay false after refresh fails; replacing it with a permissive default would authorize a notification for the wrong reason. Order-1045 tests a different condition: its true snapshot is too old, so the local stop policy wins. An incident summary needs those two explanations separately even though neither decision permits a send. Without source and age evidence, the same final boolean hides the distinction and leaves the investigator guessing.

False is data.

This is policy code, not a complete remote client. Unexpected adapter errors propagate instead of being silently classified as timeouts. Add network-boundary cases for malformed responses and authentication failures, with status checks and bounded rate-limit retries. Do not turn every exception into permission to send.

For an edge function, define cache scope and cold-start behavior. In a Node.js integration, test abort handling around response consumption as well as the initial fetch. Preserve the evidence contract. The Python example specifies expected decisions without pretending to demonstrate JavaScript cancellation.

To check the real read boundary independently, this companion Python probe fetches the flag snapshot without assuming undocumented response fields. Set INFRAI_API_KEY in the environment before running it. It uses an explicit method, a socket timeout, and bounded exponential retries for rate limits, honoring Retry-After. A socket timeout is not a complete invocation deadline: budget retry waits separately in the production poller. The raw response is for adapter inspection, not input to the incident-summary prompt.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def read_snapshot():
    for attempt in range(3):
        request = Request(
            "https://api.infrai.cc/v1/flags/get_all",
            headers={
                "Authorization": "Bearer " + os.environ["INFRAI_API_KEY"],
                "Accept": "application/json",
            },
            method="GET",
        )
        try:
            with urlopen(request, timeout=2.0) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected HTTP {response.status}")
                return json.load(response)
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 2:
                raise RuntimeError(f"HTTP {error.code}: {detail}") from error
            delay = 2 ** attempt
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    delay = max(delay, float(retry_after))
                except ValueError:
                    retry_at = parsedate_to_datetime(retry_after)
                    delay = max(
                        delay,
                        (retry_at - datetime.now(timezone.utc)).total_seconds(),
                    )
            time.sleep(delay)
    raise RuntimeError("Read retry budget exhausted")


if __name__ == "__main__":
    print(json.dumps(read_snapshot(), indent=2))
```

## Model the workload an incident actually creates

Suppose a synthetic exercise contains 10,000 notification decisions, 4 workers with separate snapshots, a 30-second refresh interval, and a 10-minute observation window. With exactly 20 refreshes per worker and no additional attempts, that is 80 scheduled reads. One remote read per decision starts with 10,000 reads instead. These are arithmetic inputs, not measurements or a savings claim.

The read count does not settle the choice. Four snapshots can disagree during a change. A shared store adds integration and operating work. Retries add attempts. Recording one evidence object per decision still creates 10,000 objects, and retention affects downstream storage. Measure each part instead of treating fewer lookups as the whole operating bill.

Include the AI workflow too. An incident-summary agent that receives every raw retry can spend tokens repeating the same timeout. Group evidence by application correlation identifiers and snapshot identity before constructing the prompt, while retaining raw records for verification. Compare summaries against labeled decisions: a timeout, a deliberate disabled state, and an actual delivery failure should remain distinct. Set a prompt-token budget and score explanation accuracy together. A shorter summary that blames delivery for a flag timeout fails the evaluation.

This is where the common capability contract earns its place. Changing the backend implementation should leave decision-policy tests and incident evidence formats intact. Public discovery helps with the adapter; it does not remove response-mapping tests. Account for that work, the poller, monitoring, evidence retention, and investigation time when assessing effective cost.

## What should pass before this leaves the notebook?

Require the four policy cases above to pass, then exercise the network boundary with a delayed response and a missed refresh run. Verify that timeout does not advance snapshot age, that an expired snapshot uses the chosen local policy, and that disabled means no attempted send. An investigator should identify which source authorized each decision without assuming the current flag value was also the historical value.

Measure refresh attempts, timeout frequency, snapshot age, reconstruction accuracy, evidence volume, and summary-token use over the same workload. No latency, uptime, or savings result is claimed here; those measurements determine fit.

Keep the scope modest. For basic flags, bounded refresh plus retained decision evidence is a useful notebook-to-prod path. If acceptance requires change audits, evaluation statistics, streaming refresh, or richer investigation tools, assess a specialist before choosing this polling design.

## References

- [Python asyncio timeouts](https://docs.python.org/3/library/asyncio-task.html#asyncio.wait_for)
- [Node.js AbortController](https://nodejs.org/api/globals.html#class-abortcontroller)
- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [Sentry documentation](https://docs.sentry.io/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)

If this basic polling boundary fits your notification service, start with the [Infrai documentation](https://docs.infrai.cc/) and verify the adapter against your reconstruction tests.
