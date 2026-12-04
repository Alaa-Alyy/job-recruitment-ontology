<p align="center">
  <img src="assets/banner.svg" alt="Job Recruitment Ontology" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OWL_2-DL-0f2443?style=for-the-badge" alt="OWL 2 DL">
  <img src="https://img.shields.io/badge/Prot%C3%A9g%C3%A9-5.6-1f5bb5?style=for-the-badge" alt="Protégé 5.6">
  <img src="https://img.shields.io/badge/Reasoner-HermiT-f97316?style=for-the-badge" alt="HermiT">
  <img src="https://img.shields.io/badge/Query-SPARQL-475569?style=for-the-badge" alt="SPARQL">
</p>

<p align="center">
  A knowledge base for a recruitment agency that matches candidates to jobs,<br>
  built as an OWL ontology in Protégé and reasoned over with HermiT.
</p>

---

## The idea

Candidates have skills, jobs require skills, and skills form a hierarchy: Django is a kind of Python, and Python is a kind of Programming.

When a candidate is recorded as knowing **Django**, the reasoner works out on its own that they also know **Python** and **Programming**. A job that asks for Programming finds that candidate without anyone typing it in.

<p align="center">
  <img src="assets/skill-inference.svg" alt="How the reasoner infers skills" width="85%">
</p>

## What's inside

| Part | Planned |
|---|---|
| Classes | 12, including 2 defined classes |
| Object properties | 13, with 3 inverse pairs and a property chain |
| Data properties | 17 |
| Individuals | 26 |
| Restrictions | 5 restrictions and 2 defined classes |
| Property characteristics | Transitive, Symmetric, Functional |
| SPARQL queries | 2 required and 1 optional |

The full design is in [PROJECT_PLAN.md](PROJECT_PLAN.md), section 3.

## How the team builds it

Each member finishes their whole part, then hands the file to the next.

```mermaid
flowchart LR
    P1["Person 1<br/>Classes<br/>Object properties"] -->|v1.owl| P2["Person 2<br/>Data properties<br/>Restrictions"]
    P2 -->|v2.owl| P3["Person 3<br/>Individuals<br/>Characteristics<br/>SPARQL 1"]
    P3 -->|v3.owl| P4["Person 4<br/>Reasoner and DL Query<br/>SPARQL 2<br/>Visualization"]
    P4 --> D(["recruitment.owl<br/>report.pdf"])
```

## Progress

- [ ] Stage 1: classes and object properties
- [ ] Stage 2: data properties, restrictions and defined classes
- [ ] Stage 3: individuals, property characteristics, SPARQL Query 1
- [ ] Stage 4: reasoner, DL queries, SPARQL Query 2, visualization, report

## Repository layout

```
ontology/      the .owl file (stage versions and final)
queries/       SPARQL queries (.rq)
screenshots/   Protégé screenshots used in the report
report/        report.pdf
assets/        images for this README
```

## Getting started

1. Install [Protégé Desktop](https://protege.stanford.edu/) 5.6 or later.
2. Open `ontology/recruitment.owl`.
3. Start the reasoner: **Reasoner > HermiT > Start reasoner**.
4. Run DL queries from the **DL Query** tab, with **Instances** ticked.
5. Run the queries in `queries/` from **Window > Tabs > SPARQL Query**.

## Team

| Stage | Member | Responsibility |
|---|---|---|
| 1 | Person 1 | Classes, object properties |
| 2 | Person 2 | Data properties, restrictions, defined classes |
| 3 | Person 3 | Individuals, property characteristics, SPARQL Query 1 |
| 4 | Person 4 | Reasoner and DL queries, SPARQL Query 2, visualization, report |

<p align="center"><sub>Knowledge Base Management · Final Project · Project 16</sub></p>
