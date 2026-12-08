# 02 — Product Strategy and MVP

## Product vision

Make collective purchasing easier to discover, join, coordinate, and understand.

## MVP objective

Demonstrate the core user journey without attempting to build every operational feature at once.

## Core journey (conceptual)

1. Open WAFFIR.
2. Browse available offers.
3. Review price, group target, conditions, and deadline.
4. Join a group or create one.
5. Follow group status.
6. Review the outcome and potential savings.

## MVP scope

### Core experience to prototype
- Offer discovery.
- Offer details.
- Group creation and joining.
- Group list / group status.
- Savings information.
- Basic navigation.

### Supporting concepts
- Map-based discovery.
- Reports.
- Smart assistant (Waffour).

### Important dependencies before real transactions
- Verified seller and offer data.
- User authentication and authorization.
- Secure payment provider integration.
- Order and group state management.
- Cancellation, refund, and failed-group policies.
- Delivery or collection workflows.
- Privacy, security, and consumer-protection review.

## Prioritization framework

Use Must / Should / Could / Later:
- **Must:** essential to demonstrate the core group-buying journey.
- **Should:** improves clarity, trust, or usability.
- **Could:** useful enhancement if time allows.
- **Later:** requires operational, legal, or technical dependencies.

## Product requirements template

| ID | Requirement | Priority | Acceptance criteria | Status |
|---|---|---|---|---|
| PR-01 | User can browse offers | Must | Offer cards show essential information | Verify |
| PR-02 | User can view offer details | Must | Conditions and group target are clear | Verify |
| PR-03 | User can join a group | Must | User receives clear confirmation or error | Verify |
| PR-04 | User can view group progress | Must | Current progress and target are visible | Verify |
| PR-05 | User can view savings information | Should | Calculation and assumptions are explained | Verify |
| PR-06 | User can use map discovery | Could | Map behavior and location permissions are clear | Verify |
| PR-07 | User can use payment flow | Later / dependency | Secure end-to-end payment and refund handling | Not confirmed |

## Non-functional considerations

- Arabic RTL layout and readable typography.
- Responsive mobile-first interface.
- Accessible contrast and touch targets.
- Clear loading, empty, success, and error states.
- Secure handling of user and transaction data.
- Performance on common mobile devices.
