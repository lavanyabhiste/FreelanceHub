# Phase 6: Testing

| Field | Details |
|---|---|
| Project Name | FreelanceHub: Connect freelancers with clients seamlessly |
| Team ID | _to be filled_ |
| Team Members | _to be filled_ |
| Mentor / Guide | _to be filled_ |
| Date | _to be filled_ |

## 6.1 Test Strategy
API end-to-end scripts in `Server/`, a page render check and lint and build checks in `Client/`.

## 6.2 Checks Run While Preparing This Document (14 December 2026)
| Check | Command | Result |
|---|---|---|
| UI render check | `npm run test:ui` | Passed, 30/30 |
| Lint | `npm run lint` | 0 errors, 69 warnings |
| Production build | `npm run build` | Passed, with a large bundle size warning |

## 6.3 API Test Scripts
These need a running server and MongoDB. They were **not re-run** for this document; the numbers are those reported in the project README.

| Script | Reported result |
|---|---|
| `e2e-full-test.js` | 118/118 |
| `e2e-workflow-test.js` | 20/20 |
| `e2e-admin-test.js` | 43/43 |
| `e2e-txn-paths-test.js` | 11/11 |
| `e2e-ui-apis-test.js` | 14/14 |

## 6.4 Manual Test Cases
| ID | Scenario | Expected result | Actual result | Status |
|---|---|---|---|---|
| TC-01 | Register a client with valid data | Account created, token returned | | |
| TC-02 | Log in with a wrong password | Error shown | | |
| TC-03 | Freelancer opens a client page | Redirected to Home | | |
| TC-04 | Client posts a project | Status Open | | |
| TC-05 | Freelancer bids twice | Second bid rejected | | |
| TC-06 | Client approves a bid | In Progress, chat and Pending transaction created | | |
| TC-07 | Freelancer submits work | Status Submitted | | |
| TC-08 | Client requests revision | Back to In Progress | | |
| TC-09 | Client completes project | Completed, payment released | | |
| TC-10 | Review the same project twice | Rejected | | |
| TC-11 | Upload a file over 10 MB | Rejected | | |
| TC-12 | Admin moves a dispute from Open to Closed | Rejected | | |
| TC-13 | Deactivated user calls the API | Access denied | | |

## 6.5 Known Limitations
- Payments use a mock provider; no real money moves.
- The review API blocks self-review but does not verify that the reviewed user is the other person on the project.
- Uploaded files are stored on the server's local disk.
