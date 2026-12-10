# gUFO-Accessibility API Mappings

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/aam#`. Turtle prefix `aam`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.


The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Pinned W3C texts stay under the W3C document license (`ci/policy.properties` is `w3c`).

Tracked edition: Core Accessibility API Mappings 1.2, W3C Candidate Recommendation Draft, 5 November 2026 (`references/core-aam-1.2.html`). Also pinned, as members of this ontology: Core AAM 1.1 (Recommendation, 14 December 2017), Accname 1.1 (Recommendation, 18 December 2018), Accname 1.2 (Working Draft, 4 November 2026), HTML-AAM 1.0 (Working Draft, 26 October 2026), SVG-AAM 1.0 (Working Draft, 21 October 2026), Graphics AAM 1.0 (Recommendation, 2 October 2018), DPUB-ARIA 1.1 (Recommendation, 12 June 2025), and ARIA in HTML (Recommendation, 11 August 2026). Reference rows are in `docs/clause-map.md` and in the spine comment. HTML, DOM, and CSS 2.1 are citations of different editions. WAI-ARIA and the platform APIs are citations. The spine imports gUFO and markup only.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.


```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `aam:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.


```
references/                    pinned editions (PDF files are gitignored)
ontology/foundational.ttl      spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl empty spine A-box
ontology/language.ttl          publications' rule-sets, user agent, conformance
ontology/mappings.ttl          tree node, platform object, mapping rules
ontology/computation.ttl       name and description runs, steps, exposure events
ontology/host.ttl              digital-publishing roles and HTML-ARIA constraints
ontology/language-abox.ttl     publication and language individuals
ontology/examples-abox.ttl     one mapping, one name, one description
ontology/rules-abox.ttl        one individual per encoded leaf
ontology/computation-steps.ttl Accname 1.2 step tree
ontology/references.ttl        citation records. Not loaded by the gate
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt
ontology/provisions.tsv
cq/foundational-cq.ttl         competency questions the gate executes
docs/clause-map.md             edition, reference rows, and phases
```

Write the clause map before adding a class. Generation declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.
