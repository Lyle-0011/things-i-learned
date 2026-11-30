# Reset Template Security: How to Bind SMS and Email OTP Expiry

Keep password-reset template ownership in the application, and make the expiry text a projection of the server's challenge policy. The deciding constraint is whether the message and verifier can share one reviewed contract across SMS and email. For a B2B SaaS application, that is a useful place to start before comparing delivery times across US and EU recipients.

TL;DR: choose SMS or email using the required authentication assurance and observed completion time; keep reset templates versioned with their expiry policy. A delivered OTP is not evidence that a second factor was satisfied. The experiment below checks template consistency with a deliberately chosen 120-second lifetime. It reports no delivery benchmark.

## How should SMS and email OTP recovery relate to SaaS 2FA login?

Separate account recovery from ordinary login before selecting a channel. OWASP's Forgot Password guidance calls for consistent responses, securely generated reset credentials, expiry, single use, and protection against excessive requests. A password-reset message belongs to that recovery workflow; receiving it does not automatically establish that the normal login's factor requirements were met.

The assurance boundary matters. NIST SP 800-63B-4 excludes email from out-of-band authentication and treats authentication over the public telephone network as restricted. Its guidance also distinguishes phishing resistance from entering a received secret. These boundaries do not establish a universal ban on recovery email, nor do they make an SMS reset code phishing resistant. They tell the team to document recovery separately and check that its policy matches the account's assurance requirements.

Keep that boundary explicit.

For this experiment, the simple approach would put “expires in two minutes” into independently maintained SMS and email templates. A later policy change could leave one message describing a different lifetime from the verifier. The chosen approach passes a single expiry policy into rendering and records the template revision with the challenge. This is a design comparison, not a claim about a production incident. The acceptance constraint is narrow: both messages must describe the same policy, and verification must reject the challenge at the expiry boundary.

## Step 1: define the template contract

Start with a notebook-sized example that runs using the standard library. The values below are illustrative: 120 seconds is the experiment's policy choice, and the fixed code is a test fixture. Neither is a security recommendation. Run the blocks in order in one interpreter.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class ResetPolicy:
    ttl_seconds: int = 120
    template_revision: str = "reset-v1"

    def __post_init__(self):
        if self.ttl_seconds <= 0:
            raise ValueError("Expiry must be positive")

def render_reset(channel, code, policy):
    if channel not in {"sms", "email"}:
        raise ValueError("Unsupported channel")
    message = (
        f"Your workspace password-reset code is {code}. "
        f"It expires {policy.ttl_seconds} seconds after issue. "
        "If you did not request this reset, ignore this message."
    )
    if channel == "email":
        return "Workspace password reset\n\n" + message
    return message

policy = ResetPolicy()
fixture_code = "482917"
messages = {
    channel: render_reset(channel, fixture_code, policy)
    for channel in ("sms", "email")
}
assert all("120 seconds after issue" in m for m in messages.values())
```

The phrase “after issue” is intentional.

A delayed message must not promise a fresh two-minute window starting at receipt. Both channels get the same reset purpose and expiry semantics, while email can have its own subject. This keeps copy changes reviewable without requiring identical presentation everywhere.

Template ownership has a real trade-off: application-owned rendering ties wording changes to an application release. A separate template editor may be more convenient for content teams, but then the release contract needs to include template revisions and required variables. Choose one authority for the lifetime; don't let a prose editor become a second policy engine.

For an AI application, this is also a sensible prompt-cost boundary. Render transactional reset text deterministically and evaluate it as code. Keep generative copy experiments outside the authentication path so the reset flow does not depend on a model call or a prompt revision.

## Step 2: evaluate the expiry boundary

Now test the contract against a tiny state model. This code is an executable specification for the notebook-to-prod handoff; it deliberately does not implement credential generation, storage, delivery, or concurrent verification. The server-side verifier needs those responsibilities before deployment.

```python
@dataclass
class Challenge:
    issued_at: int
    policy: ResetPolicy
    consumed: bool = False

    def active(self, now):
        return (
            not self.consumed
            and self.issued_at <= now
            and now < self.issued_at + self.policy.ttl_seconds
        )

challenge = Challenge(issued_at=1000, policy=policy)
cases = [(999, False), (1000, True), (1119, True), (1120, False)]
for now, expected in cases:
    assert challenge.active(now) is expected

challenge.consumed = True
assert not challenge.active(1050)

next_policy = ResetPolicy(ttl_seconds=90, template_revision="reset-v2")
for channel in ("sms", "email"):
    revised = render_reset(channel, fixture_code, next_policy)
    assert "90 seconds after issue" in revised
    assert "120 seconds" not in revised
```

The boundary is exclusive: this fixture expires at 1120. Its purpose is to catch an off-by-one disagreement and a stale lifetime in either channel's copy, with no network dependency. The second policy also checks that a wording change follows a lifetime change. These assertions verify design intent; they say nothing about real carrier or mailbox latency.

Production enforcement must remain server side. Follow OWASP's recovery guidance for random credentials, secure storage, expiry, single use, and rate limiting. Treat successful consumption as an atomic operation so parallel submissions cannot both redeem a reset credential. Decide explicitly how repeated sends interact with outstanding challenges, then test that policy under concurrent requests. A mutable Boolean in a notebook is only a model of that requirement. This is where the eval-driven approach pays off: the same policy cases can become integration checks against the deployed verifier. Add cases for the wrong account, wrong purpose, replay, and retry exhaustion. Never infer that a template assertion proves the reset endpoint secure.

## Step 3: measure usable delivery before choosing a channel

For US and EU cohorts, compare time from challenge issue to successful redemption, including failures to complete. A low latency among successful deliveries can hide a large group that never received a usable message. Record the denominator and the expiry policy beside every result. Segment by destination region and channel where the sample supports it; don't manufacture a regional winner from an aggregate.

Email authentication and user behavior answer different questions. DMARC defines domain alignment and policy handling using SPF and DKIM results; it does not promise inbox placement or a delivery deadline. Mail Privacy Protection can download remote content in the background, so an email open is unsuitable as proof that a person read a reset message.

Use verified redemption as the completion event.

Measure the remaining lifetime at redemption, expiry-related retries, and the share of issued challenges that complete within the window. Keep challenge identifiers, channel, policy revision, and template revision in operational events. Exclude reset secrets and message bodies from routine telemetry. If the delivery system reports acceptance, record it as acceptance; retain a separate event for successful verification.

A fallback also needs a policy decision. Sending the same recovery attempt through another channel changes the set of destinations able to recover the account. Check the enrolled destination and the recovery rules before enabling that behavior. Speed alone is an incomplete acceptance criterion.

Before copying this design, measure completion within your chosen expiry, verify replay rejection under concurrency, and check that each deployed template revision describes its challenge's actual policy. Include the support burden of template releases and delivery retries in the decision. That gives the team a concrete choice: a channel and ownership model supported by assurance requirements, completion evidence, and an auditable reset contract.

## References

- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- NIST SP 800-63B-4, Authentication and Authenticator Management: https://pages.nist.gov/800-63-4/sp800-63b.html
- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance: https://datatracker.ietf.org/doc/html/rfc7489
- Mail Privacy Protection guide: https://support.apple.com/guide/iphone/use-mail-privacy-protection-iphf084865c7/ios
