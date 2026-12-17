# Agile process (Scrum)

The project used **Scrum**. The team had a Product Owner (the professional supervisor), a Scrum Master, and a development team. A **Sprint 0** covered requirements, technical choices and architecture. Six development sprints followed, about 14 weeks in total. Tasks were tracked on **Trello**, and progress was measured with burndown charts.

## Scrum team

![The Scrum team](images/slides/scrum-team.png)

| Role | Who | Responsibility |
|---|---|---|
| **Product Owner** | The host company | Defines the product vision and prioritizes the backlog |
| **Scrum Master** | The professional and academic supervisors | Guide the process and remove obstacles |
| **Development team** | Houssem Eddine Chaouch | Designs, builds and tests each increment |

## Scrum process

![How Scrum was applied](images/slides/scrum-process.png)

Each sprint followed the same cycle: the **product backlog** is refined, a **sprint planning meeting** selects the stories for the **sprint backlog**, the team works through the sprint with a **daily scrum** every 24 hours, and the sprint ends with a **sprint review** and **retrospective** that deliver the **finished work**.

## Sprint planning

![Sprint planning](images/slides/sprint-planning.png)

## Sprint plan

| Sprint | Goal | User stories | Length |
|---|---|---|---|
| 0 | Requirements, actors, global use case, product backlog, architecture | - | - |
| 1 | Contracts & user management | US1 - US15 | 3 weeks |
| 2 | Buyers, invoices & financial transactions | US16 - US28 | 3 weeks |
| 3 | Financial requests & complaints | US29 - US38 | 3 weeks |
| 4 | Credit-score prediction model (ML) | US39 | 2 weeks |
| 5 | Request handling by account managers | US41 - US44 | 1 week |
| 6 | Real-time dashboards for each role | US44B - US46 | 2 weeks |

The full list of stories is in the [product backlog](product-backlog.md).

## Scrum boards and burndown charts

| Sprint | Scrum board | Burndown |
|---|---|---|
| 1 | ![](images/scrum/board-sprint1.jpg) | ![](images/scrum/burndown-sprint1.jpg) |
| 2 | ![](images/scrum/board-sprint2.jpg) | ![](images/scrum/burndown-sprint2.jpg) |
| 3 | ![](images/scrum/board-sprint3.jpg) | ![](images/scrum/burndown-sprint3.jpg) |
| 4 | ![](images/scrum/board-sprint4.jpg) | ![](images/scrum/burndown-sprint4.jpg) |
| 5 | ![](images/scrum/board-sprint5.jpg) | ![](images/scrum/burndown-sprint5.jpg) |
| 6 | ![](images/scrum/board-sprint6.jpg) | ![](images/scrum/burndown-sprint6.jpg) |

## Example: tracking Sprint 5

| Scrum board (Trello) | Burndown chart |
|---|---|
| ![Scrum board, Sprint 5](images/slides/scrum-board-sprint5.png) | ![Burndown chart, Sprint 5](images/slides/burndown-sprint5.png) |

The burndown shows the estimated effort (blue) and the real effort (orange) over the 7 days of the sprint. The two lines stay close, and all the work was finished on day 7.

## UML design for each sprint

| Sprint | Use-case diagram | Class diagram |
|---|---|---|
| 1 | ![](images/diagrams/use-case-sprint1.png) | ![](images/diagrams/class-diagram-sprint1.png) |
| 2 | ![](images/diagrams/use-case-sprint2.png) | ![](images/diagrams/class-diagram-sprint2.png) |
| 3 | ![](images/diagrams/use-case-sprint3.png) | ![](images/diagrams/class-diagram-sprint3.png) |
| 5 | ![](images/diagrams/use-case-sprint5.png) | ![](images/diagrams/class-diagram-final.png) |

The full final report (available on request) also has the textual use-case descriptions, sequence diagrams and test cases for each sprint.
