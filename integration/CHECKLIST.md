# Integration checklist

Clear before production traffic.

## Identity & access

- [ ] IdP / SSO path agreed
- [ ] Service account / least privilege documented
- [ ] Secret storage (no secrets in repo)

## Data

- [ ] Source systems + refresh cadence
- [ ] PII / retention rules
- [ ] Eval / logging redaction

## Reliability

- [ ] Timeouts, retries, idempotency
- [ ] Rate limits / cost caps
- [ ] Rollback / feature flag

## Observability

- [ ] Traces or request IDs
- [ ] Error budget / alert owner
- [ ] Human escalation path

## Legal / ops

- [ ] Data processing notes
- [ ] On-call named
