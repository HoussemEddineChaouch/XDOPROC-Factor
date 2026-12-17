# Business process

This page explains how factoring works on XDOPROC Factor: who takes part, what they handle, and how a financing request moves from submission to decision.

## How factoring works

![The factoring cycle](images/slides/factoring-cycle.png)

1. The **buyer** places an order with the **member**.
2. The member invoices and delivers.
3. The member sends a cash-flow request to the **factor**.
4. The factor finances the member's invoices.
5. The member transfers (assigns) the invoices to the factor.
6. The factor notifies the buyer of the payment arrangement.
7. The buyer settles the invoice with the factor.

## The actors

![Actors of the system](images/slides/actors.png)

The **main actors** are the factor, the account manager and the member. The **secondary actors** are the printing system (for contracts) and the email server (for notifications).


| Actor | Role in factoring | On the platform |
|---|---|---|
| **Factor** | The financial institution that buys the member's invoices and advances the money | The administrator. Onboards members, signs contracts, manages the account managers and oversees the whole portfolio. |
| **Account manager** | The factor's employee who follows a group of members | Evaluates financing requests with the help of the credit score, takes the decision and answers complaints. |
| **Member** (*adhérent*) | The company that sells its unpaid invoices to get cash quickly | Manages its buyers and invoices, submits financing requests, files complaints and follows key dates. |
| **Buyer** (*acheteur*) | The member's customer, who owes the invoices | Recorded by the member. The invoices issued to buyers are the basis of every financing request. |

## The main concepts

```mermaid
flowchart LR
    F[Factor] -->|signs| CT[Factoring contract]
    CT -->|binds| M[Member]
    F -->|employs| AM[Account manager]
    AM -->|follows| M
    M -->|sells to| B[Buyers]
    B -->|owe| I[Invoices]
    M -->|submits| R[Financing request]
    R -->|evaluated by| AM
    R -->|scored by| S[Credit score]
    M -->|files| C[Complaint]
    C -->|answered by| AM
```

- **Factoring contract:** defines the commercial terms between the factor and the member, such as recourse type, currency, commission, payment terms, credit limit, insurance and duration. It is signed electronically and can be printed.
- **Invoices:** each one is *paid*, *unpaid* or *paid late*. Their history feeds the member's credit score.
- **Financing request:** the member asks the factor to advance an amount and gives a reason.
- **Credit score:** a number between 350 and 850, computed from the member's activity on the platform. It places the member in a risk category (Poor, Fair, Good, Very good, Exceptional).
- **Complaint:** a message from the member, for example about a delay, that the account manager answers on the platform.

## From onboarding to financing

The BPMN diagram below shows the whole process across the actors, from registering a member to the decision on a financing request:

![BPMN: from onboarding to the financing decision](images/overview/bpmn-financing-process.png)


1. **Onboarding:** the factor registers the member in three steps (personal, business and legal information, then account setup). The member gets their login details by email.
2. **Contract:** the factor generates the factoring contract, the member signs it electronically, and the account becomes active.
3. **Daily activity:** the member records buyers and invoices and keeps track of due dates in the calendar.
4. **Financing request:** the member submits a request. The assigned account manager is notified right away.
5. **Evaluation:** the account manager runs the solvency evaluation. The platform computes the member's credit score and suggests a decision.
6. **Decision:** the account manager accepts or rejects the request. The member is notified on the platform and by email.
7. **Contract expiry:** every night, the platform closes expired contracts and turns off the accounts of members who no longer have an active contract.

## Life of a financing request

```mermaid
stateDiagram-v2
    [*] --> Pending: member submits
    Pending --> Pending: member edits
    Pending --> Cancelled: member cancels
    Cancelled --> Pending: member restores
    Pending --> UnderEvaluation: account manager runs the credit score
    UnderEvaluation --> Accepted: account manager accepts
    UnderEvaluation --> Rejected: account manager rejects
    Accepted --> [*]
    Rejected --> [*]
```

At each step, the people concerned get a real-time notification. Decisions are also sent by email.

## What each role sees on their dashboard

| Factor | Account manager | Member |
|---|---|---|
| Signed and active contracts, members, account managers, contracts expiring today, with-recourse vs without-recourse split, contract timeline | Requests received, accepted and rejected amounts per month, solvent vs insolvent members, distribution of credit-score categories | Paid, unpaid and late invoices, active vs inactive buyers, new buyers and invoices per month, upcoming events |
