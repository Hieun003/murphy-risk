# Example: Network Timeout (Yellow Tier)

## Task

```python
def get_user_profile(user_id):
    response = requests.get(f"https://profile-service/api/users/{user_id}")
    return response.json()
```

This function is called from a request handler in `handlers/profile.py`.

## Step 1: Tier Classification

*   **Blast Radius:** Module — called from one handler, not widely imported. Quick search shows 2 callers.
*   **Risk Properties:** External dependency ✅, no other boxes checked.
*   **Confidence:** Medium — similar HTTP calls exist elsewhere in the codebase, but none have explicit timeout handling either (a known but unaddressed gap, not a confident pattern).
*   **Existing Guardrails:** None found — no retry/circuit-breaker wrapper, no monitoring specific to this call.

→ **Tier:** 🟡 Yellow. Module-level blast radius, one risk property. Mini Contract, not full.

## Step 2 & 3: Mini Risk Contract

### ⚠️ API call has no timeout

**Assumption:** `profile-service` always responds promptly.
**Scenario:** `profile-service` becomes slow under load. Every request to `get_user_profile` blocks indefinitely, exhausting the caller's connection/thread pool — which then cascades into unrelated endpoints failing too.

| | Shield | Fix | Accepted Risk |
|---|---|---|---|
| **Approach** | Add `timeout=2` and catch `requests.Timeout`, returning a cached or default profile | Add circuit breaker + retry-with-backoff against `profile-service`, with health checks | Leave as-is |
| **What it solves** | Prevents this caller's threads from blocking forever | Prevents repeated calls to a known-failing service, recovers automatically | Nothing — accepts the cascading-block scenario above |
| **What it doesn't solve** | Doesn't fix `profile-service` being slow, just stops it from taking this caller down too | More moving parts, more to maintain and test | — |

**Question to weigh:** Is `get_user_profile` called rarely (e.g. an admin panel) or on every page load? Found 2 callers via search — worth checking what they are before deciding.

## Outcome

The developer found both callers were low-traffic admin tools, not the main user-facing path. They chose **Shield**: a 2-second timeout with a fallback to a stale cached profile. **Fix** was explicitly deferred as unnecessary for this access pattern.
