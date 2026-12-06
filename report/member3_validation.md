# Member 3 Validation Report

## Final ontology checked

File: `ontology/recruitment_v3.owl`

- 26 named individuals, each with a class assertion and at least one property assertion.
- 73 data property assertions and 33 object property assertions. Object-property targets resolve to declared individuals.
- HermiT is active in Protégé and no inconsistency is currently reported.
- `isSubSkillOf` is Transitive; `isColleagueOf` is Symmetric.
- Functional properties: `nationalID`, `age`, `yearsOfExperience`, `salary`, `postedBy`, and `forJob`. No subject currently has multiple asserted values for any of these.

## HermiT evidence captured

- `../screenshots/10a_transitive.png`: selecting Django shows the asserted parent Python and the inferred parent Programming.
- `../screenshots/10b_symmetric.png`: selecting Sara Ali shows `isColleagueOf Ahmed_Hassan`, the inferred reverse of the asserted colleague relation.
- `../screenshots/09_individuals.png` and `../screenshots/09_individual_detail.png`: Candidate individuals and a candidate's types, skills, submitted applications, and data assertions.
- `../screenshots/09_programming_inferred.png`: Programming's inferred `isSkillOf` links to Ahmed, Omar, and Sara via the property chain.

## SPARQL Query 1

The query is in `../queries/q1_candidates_by_skill.rq`. Its path `:isSubSkillOf* :Python` matches Python and any descendant skills. The query also requires the subject to be a Candidate and have the matching skill through `:hasSkill`.

| Candidate | Matching skill |
|---|---|
| Ahmed_Hassan | Django |
| Sara_Ali | Python |

The query was executed successfully in Protégé 5.6.9 using the SPARQL Query tab. The tab originally failed to initialize because the `rdf-library` OSGi bundle did not import Guava's `com.google.common.base` package, producing `NoClassDefFoundError: com/google/common/base/Optional`. The bundle manifest was corrected to import that package; the original JAR was retained as a `.codex-backup-*` file. After restarting Protégé, the query returned exactly the two rows shown above. See `../screenshots/11_sparql_q1.jpg`.

## Functional-property verification

The ontology's current assertions satisfy the declared functional-property constraints; no conflicting second values were left in the saved file. The functional semantics are documented in `member3_study_guide.md`. A temporary second nationalID was added to Ahmed_Hassan. HermiT reported the ontology inconsistent. The temporary value was then removed, the reasoner was synchronized again, and the ontology returned to a consistent state. See `../screenshots/10c_functional.png`.

## Submitted evidence

Available Stage 3 images are listed above. `10c_functional.png` documents the temporary conflicting nationalID and HermiT inconsistency; that value was removed, HermiT was synchronized again, and the clean ontology was restored. `11_sparql_q1.jpg` documents successful in-Protégé execution of Query 1 against the saved ontology.


