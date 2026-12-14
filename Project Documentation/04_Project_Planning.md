# Phase 4: Project Planning

| Field | Details |
|---|---|
| Project Name | FreelanceHub: Connect freelancers with clients seamlessly |
| Team ID | _to be filled_ |
| Team Members | _to be filled_ |
| Mentor / Guide | _to be filled_ |
| Date | _to be filled_ |

Story points and sprint grouping below are a proposed plan. Replace them, and fill the dates, to match how your team actually worked.

## 4.1 Product Backlog and Sprint Plan
| Sprint | Epic | Stories | Story points | Priority | Assigned to | Start | End |
|---|---|---|---|---|---|---|---|
| 1 | Setup and authentication | US-1 | 8 | High | | | |
| 2 | Projects and bidding | US-2, US-3, US-4 | 13 | High | | | |
| 3 | Work lifecycle and transactions | US-5, US-6 | 13 | High | | | |
| 4 | Chat, notifications, reviews | US-7, US-8 | 13 | Medium | | | |
| 5 | Admin and disputes | US-9, US-10 | 13 | High | | | |
| 6 | Testing and documentation | All | 8 | Medium | | | |

Total: 68 story points. Average velocity: 68 / 6 = about 11 points per sprint.

## 4.2 Milestones
| Milestone | Deliverable | Target date |
|---|---|---|
| M1 | Design approved | |
| M2 | Core workflow working | |
| M3 | All modules integrated | |
| M4 | Testing and final submission | |

## 4.3 Risks
| Risk | Effect | Mitigation |
|---|---|---|
| Simulated payment mistaken for real | Wrong expectations | State clearly that the provider is a mock |
| Database unavailable | App cannot work | Check connection string and MongoDB service |
| Leaked secrets | Account compromise | Keep `.env` out of Git |
| Local file storage lost on redeploy | Attachments disappear | Move to cloud storage in future |
