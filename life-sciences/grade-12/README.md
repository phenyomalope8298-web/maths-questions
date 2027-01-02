# Grade 12 Life Sciences — DBE-aligned question bank

Academic reference: [DBE Grade 12 Life Sciences Learner Textbook](https://www.education.gov.za/Portals/0/Documents/Manuals/Digital%20Content/Grade%2010-12%20Life%20Science_2020/Grade%2012%20Life%20Sciences_Learner%20Book.pdf), Chapters 1–3 (printed pages 6–69), and [DBE examination guidelines (2021)](https://www.education.gov.za/Portals/0/CD/2021%20Exam%20Guidelines/Life%20Sciences%20GR%2012%20Exam%20Guidelines%202021%20Eng.pdf). Check subsequent DBE guidance when extending the bank.

The [WCED ePortal textbook listing](https://wcedeportal.westerncape.gov.za/eresource/gr-12-life-sciences-learner-textbook) identifies the textbook as CC BY-NC-ND. Treat it as an academic reference only: all prompts, invented datasets, diagrams and solutions here are newly authored, not extracted or adapted from the textbook exercises. No DBE endorsement is implied.

## Current scope

| Chapter | Questions | Answer fields | Exercise groups | Original diagrams |
|---|---:|---:|---:|---:|
| 1 — DNA: The Code of Life | 43 | 59 | 7 | 2 |
| 2 — Meiosis | 53 | 77 | 7 | 7 |
| 3 — Reproductive Strategies in Vertebrates | 36 | 54 | 6 | 3 |
| Total | 132 | 190 | 20 | 12 |

All questions have matching numeric IDs in questions.json and converted.json, and use text, single-choice, multi-select or numeric answer fields. The website's actual conversion normalizer and marking engine accepted all 132 questions, 190 correct fields and tested answer variants; blank and invalid answers were rejected. All 20 exercise groups were resolved, and marking answers were not exposed in the student payload. Website lint, build, and the Life Sciences unit test passed locally. This does not verify live deployment, live analytics or mobile layout.

## Full textbook chapter map
| Chapter | Topic | Printed start page | Status |
|---|---|---:|---|
| 1 | DNA: The Code of Life | 6 | Included |
| 2 | Meiosis | 33 | Included |
| 3 | Reproductive Strategies in Vertebrates | 61 | Included |
| 4 | Human Reproduction | 70 | Planned |
| 5 | Genetics and Inheritance | 102 | Planned |
| 6 | Human Responses to the Environment | 151 | Planned |
| 7 | The Human Endocrine System and Homeostasis | 198 | Planned |
| 8 | Plant Responses to the Environment | 236 | Planned |
| 9 | Evolution by Natural Selection | 258 | Planned |
| 10 | Human Evolution | 289 | Planned |

## Deployment order
Deploy the companion website update for Chapter 3 exercise metadata and analytics before merging this expansion into main. Chapter 1 and Chapter 2 entries are unchanged. Mathematics and Physical Sciences are unchanged. This is a staged expansion, not a complete Grade 12 question bank.
