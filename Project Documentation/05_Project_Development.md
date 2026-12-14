# Phase 5: Project Development

| Field | Details |
|---|---|
| Project Name | FreelanceHub: Connect freelancers with clients seamlessly |
| Team ID | _to be filled_ |
| Team Members | _to be filled_ |
| Mentor / Guide | _to be filled_ |
| Date | _to be filled_ |

## 5.1 Folder Structure
| Folder | Contents |
|---|---|
| `Client/src/pages` | Screens for public, client, freelancer and admin |
| `Client/src/components`, `layouts` | Reusable UI and role layouts |
| `Client/src/slices`, `services`, `hooks` | State, API calls, socket handling |
| `Server/models` | 9 Mongoose models |
| `Server/controllers`, `routes` | Business logic and URL mapping |
| `Server/middleware`, `services`, `utils`, `config` | Auth, errors, payment, admin seeding, database |

## 5.2 Setup and Run
Needs Node.js 20 LTS or newer and MongoDB.

```bash
cd Server
npm install
cp .env.example .env    # Windows: copy .env.example .env
# set JWT_SECRET and ADMIN_PASSWORD in .env
npm run dev             # http://localhost:5000

# in a second terminal
cd Client
npm install
npm run dev             # http://localhost:5173
```

## 5.3 Modules Developed
| Module | Main files | API base |
|---|---|---|
| Authentication | `authController.js`, `authMiddleware.js` | `/api/auth` |
| Projects and applications | `projectController.js` | `/api/projects` |
| Freelancer actions | `freelancerController.js` | `/api/freelancers` |
| Freelancer directory | `userController.js` | `/api/users` |
| Chat and uploads | `chatController.js`, `uploadRoutes.js` | `/api/chats`, `/api/upload` |
| Notifications | `notificationController.js` | `/api/notifications` |
| Transactions | `transactionController.js`, `paymentService.js` | `/api/transactions` |
| Reviews | `reviewController.js` | `/api/reviews` |
| Disputes | `disputeController.js` | `/api/disputes` |
| Administration | `adminController.js` | `/api/admin` |
| Health check | `healthController.js` | `/api/health` |

## 5.4 Key Business Rules
- Public registration is for Client and Freelancer; the admin account is seeded.
- Bids are accepted only while a project is Open, one per freelancer.
- Only the selected freelancer can submit work, and only while In Progress.
- Only the owning client can request a revision or complete, and only after submission.
- Disputes can be raised while In Progress or Submitted, one active dispute per project.
- Reviews are allowed only after completion.
