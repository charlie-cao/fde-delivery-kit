# FDE Delivery Kit

**Forward Deployed Engineer** 交付操作系统：把 Agent / AI 方案从发现问题推到可验收上线的可复制骨架。

> One-line: Checklists and templates for shipping agents into real businesses — not another toy demo.

## Who this is for

- FDE / solutions engineers embedding with customers
- Agent engineers who own production outcomes
- Founders validating AI use-cases with honest scope

## What's inside

| Path | Purpose |
|------|---------|
| [`discovery/`](./discovery/) | 问题发现、成功标准、Non-goals |
| [`poc/`](./poc/) | PoC 范围、时间盒、演示脚本 |
| [`integration/`](./integration/) | 权限、数据、日志、成本、回滚 |
| [`runbooks/`](./runbooks/) | 值班、降级、人工接管 |
| [`handoff/`](./handoff/) | 交接清单、客户可读架构摘要 |
| [`scenarios/`](./scenarios/) | 可复用场景卡片 |

## Infra & cost

Hosting path choice, TCO assumptions, and the VPS Compose reference live in the private sibling  
[`fde-infra-kit`](https://github.com/charlie-cao/fde-infra-kit) (access required).

## Commercial & scope

SOW, RACI, change orders, and acceptance sign-off live in  
[`fde-commercial-kit`](https://github.com/charlie-cao/fde-commercial-kit) (private).

## Case library

Desensitized engagement notes:  
[`fde-case-library`](https://github.com/charlie-cao/fde-case-library) (private).

## Operating procedures

Day-to-day and event-driven SOPs (kickoff, weekly, go-live, incident, handoff, escalation):  
[`fde-sop`](https://github.com/charlie-cao/fde-sop) (private).

This delivery kit stays focused on discovery → acceptance → handoff process templates.

## Quick start

1. Copy `discovery/SUCCESS_CRITERIA.template.md` and fill with the customer.
2. Time-box a PoC with `poc/POC_CHARTER.template.md`.
3. Before go-live, clear `integration/CHECKLIST.md` and attach a runbook.

## Principles

- Acceptance criteria before model choice
- Non-goals are first-class
- Demo ≠ production; kit makes the gap explicit
- No fake social proof in docs

## Status

Public v0 skeleton — templates are intentionally thin so you adapt per engagement.

## License

MIT — see [LICENSE](./LICENSE).
