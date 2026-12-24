# FlashTicket — AWS Architecture & Acceptance Testing Case Study

**Hsuanhan Wang (王暄菡) · Four-person university team · December 2026**  
[Original team repository](https://github.com/LTsaiYing/flashticket)

FlashTicket is a university team project that simulates a campus concert ticket release on AWS Academy Learner Lab. The system accepts reservations against limited inventory and provides a way to look up orders. My role focused on technical documentation, acceptance-test design, and planning the live demonstration.

## My contributions

- **Technical documentation.** Drafted and consolidated the Statement of Work (SOW), checking consistency across business requirements, the Learner Lab proof of concept, and the proposed production architecture.
- **User acceptance testing.** Defined test scenarios, expected outcomes, and the evidence to collect for concurrent reservations, duplicate submissions, and ticket lookup.
- **Live demonstration planning.** Prepared an eight-minute walkthrough that coordinated the website, AWS Console, and evidence collection. Mapped each demonstration step to its acceptance criterion.

## System context

| Area | Team design |
| --- | --- |
| Web entry point | An Application Load Balancer forwards traffic to a private EC2 instance running Apache and PHP in the Learner Lab baseline. |
| Inventory and orders | The PHP API uses RDS for MySQL. A transaction locks the inventory row before updating stock and creating the order. |
| Poster assets | The application integrates with private S3 for event posters and provides time-limited access through presigned URLs. |
| Proposed production architecture | The proposal expands to two EC2 instances with Auto Scaling and a Multi-AZ database. These are design specifications. |

## Acceptance-test sample

| Test | Scenario | Expected result | Evidence to collect |
| --- | --- | --- | --- |
| Concurrent reservations | Start with four tickets. Submit six requests in parallel from distinct test accounts, requesting one ticket each. | Four reservations succeed, two return sold out, and inventory reaches zero. | Request responses, remaining stock, and exactly four new order records. |
| Duplicate submissions | Keep stock available and submit two requests from the same test account for the same event. | The system issues one reservation and decrements inventory once. | Both responses, inventory before and after, and the account's order records. |
| Ticket lookup | Sign in with an account that successfully reserved a ticket and open its order history. | The order shown matches the reservation. | Account view and corresponding order record. |

The table specifies acceptance criteria. Production throughput, availability, and recovery time require separate measurements.

## 中文摘要

FlashTicket 是四人合作的 AWS 校園演唱會搶票專案。我的工作是彙整 SOW、核對實作與提案規格、設計 UAT 驗收案例，以及規劃 8 分鐘實機展示。以防超賣為例，我把需求轉成可核對的測試條件：4 張票、6 筆並行請求，驗收時對照請求結果、剩餘庫存與新增訂單數。網站程式碼與完整實作由團隊共同交付，原始倉庫連結見頁首。
