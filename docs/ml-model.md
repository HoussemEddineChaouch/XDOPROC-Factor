# Credit-scoring model

## The problem

A factoring company takes on credit risk every time it finances a member's invoices. Traditional assessments often rely on subjective judgment or simple rules. XDOPROC Factor gives account managers an **objective credit score**, computed from the member's actual activity on the platform at the moment a financing request is submitted.

## Choice of algorithm

The target (a credit score, roughly 350-850) is a **continuous** value, and labelled examples were available. That makes this a supervised regression problem, so a **multiple linear regression** (`sklearn.linear_model.LinearRegression`) was chosen. It is simple and fast, and each coefficient can be explained to a business user.

$$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \dots + \beta_{16} X_{16} + \varepsilon$$

## Features and their influence

The model uses 16 indicators, computed from the member's history on the platform when a request is submitted:

| Group | Indicators | Effect on the score |
|---|---|---|
| **Invoices** | Invoices paid · unpaid · paid late · total number · total amount | Paid invoices raise the score. Unpaid and, above all, **late** invoices lower it. |
| **Financing history** | Requests accepted · rejected · total · total amount accepted | A longer financing history slightly raises the score. |
| **Buyers** | Active buyers · inactive buyers · total buyers | Active buyers raise the score, inactive ones lower it. |
| **Company profile** | Years in business · contract type · business sector | Each year in business raises the score. A contract **with recourse** gives a clear bonus, because the factor can turn back to the member if a buyer defaults. |
| **Current request** | Amount requested | Larger amounts slightly lower the score. |

**Strongest drivers:** late payments have the biggest negative effect. A contract with recourse and the company's age have the biggest positive effects.

## Evaluation

The model was evaluated on a held-out test split (`train_test_split`):

| Metric | Value | Meaning |
|---|---|---|
| **R²** | **0.976** | The model explains 97.6 % of the variance in credit scores |
| **MAE** | **8.75** | On average, predictions are off by 8.75 points, about **1.75 %** of the 350-850 range |
| RMSE | 10.46 | Gives more weight to large errors |
| MSE | 109.32 | |

When predicted values are plotted against actual ones, the points sit tightly along the diagonal. That plot is on page 11 of the [presentation highlights](presentation/XDOPROC-Factor-Presentation-Highlights.pdf).

![Model evaluation: correlation chart and performance](images/slides/model-evaluation.png)

## Worked example

| X1 | X2 | X3 | X4 | X5 | X6 | X7 | X8 | X9 | X10 | X11 | X12 | X13 | X14 | X15 | X16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 80 | 30 | 5 | 80000 | 30 | 10 | 55000 | 40 | 40 | 7 | 1 | 5 | 120 | 40 | 80 | 4000 |

The model predicts **718.06**, which falls in the **Bien (Good)** band (670-739), so the suggested decision is to **accept**.

## Score bands and decision

| Score | Category | Suggested decision |
|---|---|---|
| < 580 | Mauvais (Poor) | ❌ Rejected |
| 580 - 669 | Équitable (Fair) | ✅ Accepted |
| 670 - 739 | Bien (Good) | ✅ Accepted |
| 740 - 798 | Très bon (Very good) | ✅ Accepted |
| ≥ 799 | Exceptionnel | ✅ Accepted |

The model only *suggests* a decision. The account manager always makes the final call.

## Integration

![Model integration architecture](images/slides/model-integration.png)

The model runs in its own **Flask server**, next to the **Node.js (Express) server** that holds the business logic and the **SQL Server** database. The numbered flows in the diagram follow one evaluation from the React frontend to the database, the ML model and back.

1. The account manager opens a request and clicks **Évaluer la solvabilité**.
2. The Node.js API loads the member's buyers, invoices, past requests and contract, then computes the 16 indicators.
3. The API sends them to the Flask ML service, which returns the score, its category and a suggested decision.
4. The score is saved, the request moves to *under evaluation*, and the member is notified in real time.

## Application interfaces

**Solvency evaluation screen.** The account manager sees the member's information, the request details, a credit-score gauge, the score details (score, category, suggested decision) and the buttons to evaluate, reject or approve.

![Solvency evaluation interface](images/slides/solvency-evaluation-interface.png)

| Requests to evaluate | Request details |
|---|---|
| ![Requests to evaluate](images/screenshots/sprint5-account-manager-requests.jpg) | ![Request details](images/screenshots/sprint3-request-details.png) |
| **Real-time notifications** | **Account manager dashboard** |
| ![Notifications](images/screenshots/sprint3-notifications.png) | ![Account manager dashboard](images/screenshots/dashboard-account-manager-2.jpg) |

## Data

The model was built on 5,000 **synthetic** member profiles. They were generated for the project, because real credit data from factoring clients is confidential. Scores produced by this model are for demonstration only.
