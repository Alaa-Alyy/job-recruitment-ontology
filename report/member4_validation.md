# Member 4 Validation Report

## Reasoner

HermiT was started on `ontology/recruitment_v3.owl` in Protégé 5.6.9. The class hierarchy showed no unsatisfiable (red) classes; the ontology is consistent.

## DL Queries

Three DL Queries were run from the DL Query tab with Instances checked, HermiT active.

| Query | Expression | Result | Notes |
|---|---|---|---|
| A | `:hasSkill value :Programming` | Ahmed_Hassan, Sara_Ali, Omar_Khaled | Fully inferred: none of these three has an asserted `hasSkill Programming` triple. The result comes from the `hasSkill` property chain (`hasSkill ∘ isSubSkillOf → hasSkill`) combined with the Transitive `isSubSkillOf` hierarchy (Django→Python→Programming, Java→Programming). |
| B | `:ExperiencedCandidate` (Instances) | Ahmed_Hassan, Omar_Khaled | Defined class: the reasoner classifies these from `yearsOfExperience >= 5`, nobody asserted the type directly. |
| C | `:HighPayingJob` (Instances) | Job_BackendDev, Job_DataScientist | Defined class: the reasoner classifies these from `salary >= 30000`. |

All three results match the expected results documented in `PROJECT_PLAN.md` section 3.6.

## SPARQL Query 2

Query: jobs with salary ≥ 20000, with the posting company, ordered highest salary first. Saved in `queries/q2_high_salary_jobs.rq`.

### Environment issue and how it was verified

The in-Protégé SPARQL Query tab failed to render any content (an empty panel, no query box, no results area) for both DL Query evidence and the SPARQL tab. Checking `C:\Users\Malak\.Protege\logs\protege.log` first showed the same root cause documented by Member 3 in `member3_validation.md`: the `rdf-library-3.0.1.jar` OSGi bundle (`plugins/rdf-library-3.0.1.jar`) is missing an `Import-Package` entry for `com.google.common.base`, so the SPARQL view threw `NoClassDefFoundError: com/google/common/base/Optional` on first use. The manifest was patched the same way Member 3 did (added `com.google.common.base` to `Import-Package`; original jar kept as `rdf-library-3.0.1.jar.backup-original`).

After the patch, the `NoClassDefFoundError` no longer appeared in the log, but the SPARQL Query panel still rendered blank (a separate Swing layout issue, not a classpath error). Rather than spend more time on the UI bug, Query 2 was instead executed directly against the same RDF engine Protégé uses internally:

1. Loaded `ontology/recruitment_v3.owl` into an in-memory Sesame/OpenRDF `MemoryStore` (the same `org.openrdf.*` classes bundled inside `rdf-library-3.0.1.jar`), using the bundled `RDFXMLParser`.
2. Parsed and evaluated the SPARQL text from `queries/q2_high_salary_jobs.rq` with the bundled `org.openrdf.query.parser.sparql.SPARQLParserFactory` (extracted from the embedded `sesame-queryparser-sparql-2.7.16.jar`) via `RepositoryConnection.prepareTupleQuery`.
3. Confirmed 353 RDF statements loaded (consistent with the ontology's axiom/assertion count) before running the query.

This is the same query engine the SPARQL Query tab calls internally; only the broken GUI panel was bypassed.

### Result

| jobTitle | salary | companyName |
|---|---|---|
| Data Scientist | 40000 | CairoData |
| Backend Developer | 35000 | NileTech |
| Java Developer | 28000 | DeltaSoft |

Matches the expected result in `PROJECT_PLAN.md` section 7 exactly (Data Scientist, Backend Developer, Java Developer, in that order).

## Known limitation

The SPARQL Query tab's blank-panel issue was not resolved and should be noted if anyone else reruns this ontology in Protégé in the same environment; the Guava `NoClassDefFoundError` fix is confirmed working and should be kept in `plugins/rdf-library-3.0.1.jar`. Re-downloading or re-extracting the Protégé folder will undo the manifest patch and reintroduce the original crash.
