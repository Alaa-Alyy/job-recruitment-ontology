# Member 3 Study Guide: Recruitment Ontology

This guide explains the part of the project covering individuals, property characteristics, reasoning, and the candidate skill query. The authoritative ontology is `ontology/recruitment_v3.owl`.

## 1. What the ontology represents

An ontology is a machine-readable model of a domain. This one represents recruitment: people (Candidates and Recruiters), companies, jobs, interviews, applications, and skills. Classes describe categories. Individuals are specific examples, such as Ahmed_Hassan or a particular job.

Object properties connect one individual to another: for example, a candidate `:hasSkill` a skill, a person `:submitted` an application, or a job is `:postedBy` a recruiter. Data properties connect an individual to a literal value: `:fullName` to text, `:age` to a number, and `:email` to an email string. The project file contains 26 individuals.

## 2. Three property characteristics

### Transitive — `:isSubSkillOf`

Transitivity lets a relation pass through a chain. If Django is a sub-skill of Python, and Python is a sub-skill of Programming, then HermiT can infer that Django is a sub-skill of Programming. The assertion to Programming is inferred; it does not need to be entered manually. See `../screenshots/10a_transitive.png`.

### Symmetric — `:isColleagueOf`

Symmetry means direction is interchangeable. If Ahmed is asserted to be Sara's colleague, HermiT also infers that Sara is Ahmed's colleague. See `../screenshots/10b_symmetric.png`.

### Functional — single value per subject

A functional property can have at most one distinct value for a given subject. For example, if `:nationalID` is functional, an individual cannot have two different national IDs in a consistent OWL interpretation. OWL uses the open-world assumption and does not assume that two differently named things must be different unless that difference is stated; for literal values such as different ID strings, two distinct values conflict directly with functionality. The saved project contains one asserted value per subject for each functional property.

Properties declared functional here are `:nationalID`, `:age`, `:yearsOfExperience`, `:salary`, `:postedBy`, and `:forJob`.

## 3. Why the reasoner matters

HermiT checks whether the ontology's axioms and assertions can all hold together and computes logical consequences. In Protégé, inferred assertions are shown with the reasoner's inferred view or highlighted in the assertions panel. Examples verified in the current GUI include Django → Programming under `:isSubSkillOf`, Sara → Ahmed under `:isColleagueOf`, and candidate-to-skill links under the declared property chain.

The current saved ontology is consistent in the open Protégé session. A different temporary nationalID was added to Ahmed, HermiT reported inconsistency, then the temporary assertion was removed and HermiT returned to a consistent state. See `../screenshots/10c_functional.png`.

## 4. SPARQL Query 1, explained

Saved query: `../queries/q1_candidates_by_skill.rq`.

`SELECT DISTINCT` returns each candidate/skill pair once. The `WHERE` clause first restricts the person to class `:Candidate`, then follows `:hasSkill` to a skill. The path `:isSubSkillOf* :Python` accepts Python itself (zero steps) and any descendant whose chain reaches Python (one or more steps). Finally, `:skillName` provides a readable skill label.

Checked results:

| Candidate | Skill | Why it matches |
|---|---|---|
| Ahmed_Hassan | Django | Django → Python, so it is in the Python skill branch. |
| Sara_Ali | Python | Python matches itself through the zero-length path. |

The query was executed successfully in Protégé 5.6.9 after repairing the RDF plugin dependency. It returned Ahmed_Hassan — Django and Sara_Ali — Python, as shown in `../screenshots/11_sparql_q1.jpg`. The query text is saved at `../queries/q1_candidates_by_skill.rq`.

## 5. Files to open

- Open `ontology/recruitment_v3.owl` in Protégé.
- The query text is in `queries/q1_candidates_by_skill.rq`.
- GUI verification notes and screenshot status are in `report/member3_validation.md`.
- Screenshots are in `../screenshots/`.

When presenting: define each characteristic, show the inferred triple in Protégé, explain that inferred facts come from axioms plus assertions, then walk through `*` in the query and its two checked results.

