# 07 — AI Agents and the Waffour Assistant

## AI assistant concept

Waffour is the proposed smart savings assistant within WAFFIR. Its intended role is to help users understand offers, compare relevant information, and make sense of possible savings.

## Assistant vs. agent

- **AI assistant:** responds to user questions and provides guidance.
- **AI agent:** may pursue a defined goal through a sequence of steps, use approved tools, observe results, and decide what to do next within explicit boundaries.

An agent should not be described as autonomous or connected to live systems unless those capabilities are implemented and tested.

## Example agent roles (proposed architecture)

| Agent | Potential responsibility | Required tools / data |
|---|---|---|
| Offer Discovery Agent | Find offers matching a user's criteria | Verified offer catalogue |
| Savings Analysis Agent | Explain price differences and potential savings | Reliable prices and calculation rules |
| Group Support Agent | Explain group progress and conditions | Group status service |
| Customer Help Agent | Answer common product questions | Approved product knowledge base |
| Safety / Policy Checker | Check assistant output against product rules | Policies and validation rules |

These are proposed roles for documenting agent design, not a claim that separate agents are currently deployed.

## Example workflow

1. User asks: "Which offer gives me the best saving?"
2. Assistant clarifies product, quantity, and location if needed.
3. Discovery component retrieves eligible, current offers.
4. Calculation component compares like-for-like prices.
5. Assistant explains the result, assumptions, and source freshness.
6. User chooses whether to join a group.

## Agent design requirements

- Clear role and scope.
- Approved tools only.
- Explicit permission before consequential actions.
- Reliable source data and timestamps.
- Validation of calculations.
- Human-readable explanations.
- Safe fallback when information is missing.
- Logging and evaluation without exposing sensitive user data.

## Evaluation ideas

- Factual accuracy.
- Price and savings calculation accuracy.
- Relevance of retrieved offers.
- Correct handling of missing or stale data.
- Refusal to invent availability or discounts.
- User understanding and satisfaction.
