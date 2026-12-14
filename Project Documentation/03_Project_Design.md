# Phase 3: Project Design

| Field | Details |
|---|---|
| Project Name | FreelanceHub: Connect freelancers with clients seamlessly |
| Team ID | _to be filled_ |
| Team Members | _to be filled_ |
| Mentor / Guide | _to be filled_ |
| Date | _to be filled_ |

## 3.1 Problem-Solution Fit
| Customer problem | Solution in FreelanceHub |
|---|---|
| Hard to trust strangers | Profiles, ratings, admin verification |
| Scattered communication | Built-in project chat and notifications |
| Payment risk | Escrow-style transaction (simulated) |
| Unclear progress | Open, In Progress, Submitted, Completed statuses |
| Conflicts | Admin-managed disputes |

## 3.2 Proposed Solution
| Item | Description |
|---|---|
| Solution | A MERN marketplace covering posting, bidding, chat, submission, payment status and reviews |
| Uniqueness | Revision loop, escrow record and dispute history in one workflow |
| Social impact | Gives freelancers a way to build a visible reputation |
| Possible revenue model | Commission or featured listings (not implemented) |
| Scalability | REST API with indexed queries and a replaceable payment provider |

## 3.3 Solution Architecture
![Technical Architecture](../Project%20Architecture/Technical%20Architecture/Architecture.png)

![MVC Diagram](../Project%20Architecture/MVC%20diagram/MVC.png)

Request flow: `React page → Axios → route → auth middleware → controller → Mongoose model → MongoDB`

## 3.4 Database Design
![Project diagram](../Project%20Architecture/Er%20Diagram/user%20flow.png)

```mermaid
erDiagram
  USER ||--o{ PROJECT : posts
  USER ||--o{ APPLICATION : submits
  PROJECT ||--o{ APPLICATION : receives
  PROJECT ||--o{ CHAT : has
  CHAT ||--o{ MESSAGE : contains
  PROJECT ||--o{ TRANSACTION : records
  PROJECT ||--o{ DISPUTE : may_have
  PROJECT ||--o{ REVIEW : receives
  USER ||--o{ NOTIFICATION : gets
```

## 3.5 Status Design
| Entity | Statuses |
|---|---|
| Project | Open, In Progress, Submitted, Completed, Cancelled |
| Application | Pending, Approved, Rejected |
| Transaction | Pending, Completed, Failed, Refunded |
| Dispute | Open, Under Review, Resolved, Closed (in this order only) |

## 3.6 User Interface Design
| Role | Screens |
|---|---|
| Public | Home, Browse Projects, Login, Register |
| Client | Dashboard, My Projects, Project Detail, Applications, Freelancers, Chat, Reviews |
| Freelancer | Dashboard, Browse Projects, Project Detail, Applications, My Projects, Profile, Chat |
| Admin | Dashboard, Analytics, Users, Projects, Applications, Transactions, Disputes |
