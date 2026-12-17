# Product backlog

The 46 user stories of XDOPROC Factor, grouped by sprint. They come from the project's Trello board and are written in French, as in the original backlog.

Priority: **High**, **Medium**, **Low**. *Depends on* names the story that has to be done first.


## Sprint 1 - Contracts & user management (3 weeks)

| ID | User story | Priority | Depends on |
|---|---|---|---|
| US1 | **Inscription utilisateur** - En tant qu’utilisateur, je souhaite m'inscrire pour accéder au service. | High | - |
| US2 | **Paramètres de compte** - En tant qu'Utilisateur, je souhaite consulter et ajuster les paramètres de mon compte. | High | US1 |
| US3 | **Lister adhérents** - En tant que Facteur, je veux consulter la liste des adhérents. | Low | US2 |
| US4 | **Modifier infos adhérents** - En tant que Facteur, je souhaite modifier les informations des adhérents. | Medium | US3 |
| US5 | **Modifier comptes adhérents** - En tant que Facteur, je veux modifier les informations de compte des adhérents. | Medium | US4 |
| US6 | **Ajouter chargé de compte** - En tant que Facteur, je souhaite pouvoir ajouter un chargé de compte. | Medium | US5 |
| US7 | **Lister chargés de compte** - En tant que Facteur, je veux consulter la liste des chargés de compte. | Low | US6 |
| US8 | **Modifier infos chargés** - En tant que Facteur, je souhaite modifier les informations des chargés de compte. | Medium | US7 |
| US9 | **Modifier comptes chargés** - En tant que Facteur, je veux modifier les informations de compte des chargés. | Medium | US8 |
| US10 | **Lister chargés et adhérents** - En tant que Facteur, je souhaite consulter la liste des chargés et des adhérents pertinents. | Low | US9 |
| US11 | **Changer chargé d'un adhérent** - En tant que Facteur, je souhaite changer l’assigne de chargé de compte d'un adhérent. | Low | US10 |
| US12 | **Générer contrats** - En tant que Facteur, je souhaite générer des contrats. | High | US11 |
| US13 | **Lister contrats** - En tant que Facteur, je veux consulter la liste des contrats. | Low | US12 |
| US14 | **Consulter/imprimer contrat** - En tant que Facteur, je souhaite consulter et imprimer un contrat spécifique. | Low | US13 |
| US15 | **Adhérent consulter contrat** - En tant qu'Adhérent, je souhaite consulter et imprimer mon contrat. | Low | US14 |

## Sprint 2 - Buyers, invoices & financial transactions (3 weeks)

| ID | User story | Priority | Depends on |
|---|---|---|---|
| US16 | **Ajouter acheteurs** - En tant qu'adhérent, je souhaite ajouter de nouveaux acheteurs. | Medium | - |
| US17 | **Lister acheteurs** - En tant qu'adhérent, je souhaite consulter une liste d'acheteurs. | Low | US16 |
| US18 | **Modifier acheteur** - En tant qu'adhérent, je souhaite modifier les détails de l'acheteur. | Medium | US17 |
| US19 | **Ajouter factures** - En tant qu'adhérent, je souhaite ajouter les factures associées aux acheteurs. | Medium | US18 |
| US20 | **Modifier facture** - En tant qu'adhérent, je souhaite modifier les détails de la facture. | Medium | US19 |
| US21 | **Supprimer facture** - En tant qu'adhérent, je souhaite supprimer une facture assignée à un acheteur incorrect. | Medium | US20 |
| US22 | **Lister factures** - En tant qu'adhérent, je souhaite consulter la liste des factures. | Low | US21 |
| US23 | **Lister acheteurs + factures** - En tant qu'adhérent, je souhaite consulter la liste des acheteurs et les factures associées. | Low | US22 |
| US24 | **Filtrer acheteurs** - En tant qu'adhérent, je souhaite consulter et filtrer la liste des acheteurs. | Low | US23 |
| US25 | **Consulter agenda** - En tant qu'Adhérent, je souhaite consulter mon agenda. | Low | US24 |
| US26 | **Créer événements agenda** - En tant qu'Adhérent, je souhaite créer des événements dans mon agenda. | Medium | US25 |
| US27 | **Modifier événements agenda** - En tant qu'Adhérent, je souhaite modifier les détails de mes événements. | Medium | US26 |
| US28 | **Supprimer événements agenda** - En tant qu'Adhérent, je souhaite supprimer des événements. | Medium | US27 |

## Sprint 3 - Financial requests & complaints (3 weeks)

| ID | User story | Priority | Depends on |
|---|---|---|---|
| US29 | **Soumettre demande financière** - En tant qu'Adhérent, je souhaite soumettre une demande financière. | Medium | - |
| US30 | **Lister demandes adhérent** - En tant qu'Adhérent, je souhaite consulter la liste de mes demandes financières. | Low | US29 |
| US31 | **Modifier demande financière** - En tant qu'Adhérent, je souhaite modifier une demande financière existante. | High | US30 |
| US32 | **Annuler demande financière** - En tant qu'Adhérent, je souhaite annuler une demande financière. | High | US31 |
| US33 | **Rétablir demande annulée** - En tant qu'Adhérent, je souhaite rétablir une demande financière annulée. | High | US32 |
| US34 | **Consulter réclamations** - En tant qu'adhérent, je souhaite consulter mes réclamations. | Low | US33 |
| US35 | **Déposer réclamation** - En tant qu'Adhérent, je souhaite pouvoir déposer une réclamation. | Medium | US34 |
| US36 | **Chargé répondre réclamation** - En tant que Chargé de compte, je souhaite consulter et répondre à une réclamation. | Medium | US35 |
| US37 | **Consulter notifications** - En tant qu’utilisateur, je souhaite consulter la liste de notifications. | Low | US36 |
| US38 | **Marquer notification lue** - En tant qu’utilisateur, je souhaite marquer une notification comme lue. | Medium | US37 |

## Sprint 4 - Credit-score prediction model (2 weeks)

| ID | User story | Priority | Depends on |
|---|---|---|---|
| US39 | **Implémenter modèle de régression** - En tant que développeur, je vise à implémenter le modèle de régression linéaire multiple. | High | - |

## Sprint 5 - Request handling by account managers (1 week)

| ID | User story | Priority | Depends on |
|---|---|---|---|
| US41 | **Lister demandes (chargé)** - En tant que Chargé de compte, je souhaite consulter la liste de toutes les demandes financières. | Low | - |
| US42 | **Détail demande (chargé)** - En tant que Chargé de compte, je souhaite consulter les détails d'une demande financière. | Low | US41 |
| US43 | **Évaluer demandes par modèle ML** - En tant que Chargé de compte, je souhaite utiliser un modèle d'apprentissage automatique pour évaluer les demandes. | High | US42 |
| US44 | **Rejeter demande (chargé)** - En tant que Chargé de compte, je souhaite rejeter une demande financière. | Medium | US43 |

## Sprint 6 - Real-time dashboards (2 weeks)

| ID | User story | Priority | Depends on |
|---|---|---|---|
| US44B | **Dashboard Facteur** - En tant que Facteur, je souhaite consulter un tableau de bord en temps réel. | High | - |
| US45 | **Dashboard Adhérent** - En tant qu’Adhérent, je souhaite consulter un tableau de bord en temps réel. | High | US44B |
| US46 | **Dashboard Chargé de compte** - En tant qu’Chargé de compte, je souhaite consulter un tableau de bord en temps réel. | High | US45 |
