# Grade 12 Life Sciences — DBE-aligned pilot

Academic reference: [DBE Grade 12 Life Sciences Learner Textbook](https://www.education.gov.za/Portals/0/Documents/Manuals/Digital%20Content/Grade%2010-12%20Life%20Science_2020/Grade%2012%20Life%20Sciences_Learner%20Book.pdf), Chapter 1 (printed pages 6–32), and [DBE examination guidelines (2021)](https://www.education.gov.za/Portals/0/CD/2021%20Exam%20Guidelines/Life%20Sciences%20GR%2012%20Exam%20Guidelines%202021%20Eng.pdf). Check subsequent DBE guidance when extending the bank.

The [WCED ePortal textbook listing](https://wcedeportal.westerncape.gov.za/eresource/gr-12-life-sciences-learner-textbook) identifies the textbook as CC BY-NC-ND. Treat it as an academic reference only: all prompts, invented datasets, diagrams and solutions here are newly authored, not extracted or adapted from the textbook exercises. No DBE endorsement is implied.

## Pilot scope
- 43 original questions in 7 exercise groups
- 59 answer fields: text, single choice, multi-select, numeric
- 2 original diagrams, with text descriptions
- 43 matching numeric IDs in questions.json and converted.json
- The actual website server's strict conversion normalizer accepted every entry and both SVGs in a local test. Live automatic marking, mobile layout, deployment and analytics are not yet verified.

## Full textbook chapter map
| Chapter | Topic | Printed start page | Status |
|---|---|---:|---|
| 1 | DNA: The Code of Life | 6 | Pilot |
| 2 | Meiosis | 33 | Planned |
| 3 | Reproductive Strategies in Vertebrates | 61 | Planned |
| 4 | Human Reproduction | 70 | Planned |
| 5 | Genetics and Inheritance | 102 | Planned |
| 6 | Human Responses to the Environment | 151 | Planned |
| 7 | The Human Endocrine System and Homeostasis | 198 | Planned |
| 8 | Plant Responses to the Environment | 236 | Planned |
| 9 | Evolution by Natural Selection | 258 | Planned |
| 10 | Human Evolution | 289 | Planned |

## Deployment dependency
Do not merge this catalog entry into main until the website has been updated to recognise life-sciences as a separate subject. The previous website catalog reader would incorrectly classify it as Physical Sciences. This PR is a staged pilot, not a deployed or complete Grade 12 bank. Keep Mathematics and Physical Sciences unchanged.
