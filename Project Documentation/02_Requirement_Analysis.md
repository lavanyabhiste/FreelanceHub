# Phase 2: Requirement Analysis

| Field | Details |
|---|---|
| Project Name | FreelanceHub: Connect freelancers with clients seamlessly |
| Team ID | _to be filled_ |
| Team Members | _to be filled_ |
| Mentor / Guide | _to be filled_ |
| Date | _to be filled_ |

## 2.1 Customer Journey
| Stage | Client | Freelancer |
|---|---|---|
| Join | Registers as Client | Registers as Freelancer, builds profile |
| Discover | Posts a project | Browses and filters open projects |
| Engage | Reviews bids, approves one | Submits a proposal |
| Work | Chats, reviews submission, asks for revision | Chats, submits and resubmits work |
| Close | Marks completed, payment released, reviews | Receives payment status, reviews |

## 2.2 Functional Requirements
| ID | Requirement | Sub-requirements |
|---|---|---|
| FR-1 | Authentication | Register, login, logout, JWT, role-based access |
| FR-2 | Freelancer profile | Skills, experience, bio, portfolio |
| FR-3 | Project management | Create, view, update, delete, search, filter |
| FR-4 | Applications | Bid, prevent duplicates, approve or reject |
| FR-5 | Work lifecycle | Submit, request revision, mark completed |
| FR-6 | Transactions | Create escrow on approval, release, refund, fail |
| FR-7 | Communication | Chat, attachments, read status, notifications |
| FR-8 | Reviews | 1 to 5 stars with comment, one per user per project |
| FR-9 | Disputes | Raise, review, resolve, close, history |
| FR-10 | Administration | Statistics, verify and deactivate users, moderate projects |

## 2.3 Non-Functional Requirements
| ID | Area | Requirement as implemented |
|---|---|---|
| NFR-1 | Security | bcrypt password hashing, JWT, role checks, secrets in `.env` |
| NFR-2 | Usability | Responsive layout with loading, error and empty states |
| NFR-3 | Performance | Database indexes and paginated lists |
| NFR-4 | Reliability | Central error handler, guarded status changes |
| NFR-5 | Maintainability | Separate models, controllers, routes and UI components |
| NFR-6 | Upload safety | 10 MB limit and allowed file types |

## 2.4 Data Flow Diagram (Level 1)
```mermaid
flowchart LR
  C[Client] -->|project, approval| API((Express API))
  F[Freelancer] -->|profile, bid, work| API
  A[Admin] -->|verify, moderate, resolve| API
  API <--> DB[(MongoDB)]
  API -->|chat, notifications| S((Socket.IO))
  S --> C
  S --> F
```

## 2.5 User Stories
| ID | As a | I want to | Acceptance criteria | Priority |
|---|---|---|---|---|
| US-1 | user | register and log in | I reach the dashboard for my role | High |
| US-2 | client | post a project | It appears with status Open | High |
| US-3 | freelancer | bid on a project | A second bid on it is rejected | High |
| US-4 | client | approve one bid | Project becomes In Progress and chat is created | High |
| US-5 | freelancer | submit work | Project becomes Submitted | High |
| US-6 | client | request a revision or complete | Status updates and freelancer is notified | High |
| US-7 | participant | chat and share files | Messages arrive in real time | Medium |
| US-8 | participant | rate the other party | Average rating updates | Medium |
| US-9 | participant | raise a dispute | Admin is notified | Medium |
| US-10 | admin | manage users and disputes | Changes are saved and enforced | High |

## 2.6 Technology Stack
| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Redux Toolkit, React Router, Bootstrap 5, MUI, Axios |
| Backend | Node.js, Express 5, Socket.IO, Multer |
| Database | MongoDB with Mongoose |
| Security | jsonwebtoken, bcryptjs |
