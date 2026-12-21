Phase 1: Learn the basics
[ ] Neo4j GraphAcademy: Neo4j Fundamentals and Cypher Fundamentals
[ ] Assertion-node (reification) pattern and hyper-relational graphs (StarE intro)
[ ] Calling an LLM from Python with structured JSON output
[ ] Text-to-Cypher basics (schema in the prompt, few-shot examples, retry on error)
[ ] Dravyaguna basics: Rasa, Guna, Virya, Vipaka, Karma, Prabhava
[ ] Precision, recall, and selective accuracy
Phase 2: One-week pilot (go or no-go check)
[ ] Pick 5 herbs, including some with name ambiguity
[ ] Annotate every fact by hand with species, part, preparation, source and exceptions
[ ] Load them into Neo4j with the assertion schema
[ ] Write the conflict query and check that it finds something real
[ ] Have a local model write 10 Cypher queries against it
[ ] Note how long annotation took per fact, and decide the final scope from that
Phase 3: Data
[ ] Confirm which classical texts you can access in usable digital form
[ ] Choose the final set of herbs, deliberately including ambiguous names and herbs the texts disagree on
[ ] Define the qualifier vocabulary (species, parts, preparations, sources, exception types)
[ ] Annotate the full herb set
[ ] Record the source and verse reference for every assertion
[ ] Ask an Ayurveda practitioner or student to review a sample of annotations
[ ] Check licenses on any dataset you reuse (for example, name lists or seed data)
Phase 4: Build the system
[ ] Finalize the Neo4j schema and load scripts
[ ] Name normalization (vernacular, Sanskrit and botanical names, spelling variants)
[ ] Conflict detection rules (same qualifiers, different claim)
[ ] Exception handling (specific herb rule overrides the general Rasa-Dosha rule)
[ ] Question to structured query translation with qualifier slots
[ ] Retry loop for failed or empty queries
[ ] Four-outcome logic: answer, conflict, clarify, abstain
[ ] Response phrasing with sources and the reason for any abstention
[ ] Comparison arms: a main API model and small local models
Phase 5: Evaluation
[ ] Write the benchmark: answerable, conflicting, underspecified, unanswerable questions (100+ total, balanced across types)
[ ] Build the plain-triple baseline with an LLM
[ ] Run both systems on the benchmark
[ ] Measure accuracy, abstention precision and recall, and over-answer rate
[ ] Analyze the failures by type
[ ] Test whether small local models are good enough
Phase 6: Interface
[ ] Question and answer web page
[ ] Graph visualizer that highlights the path the system used
[ ] Show sources, conflicts and the generated Cypher alongside the answer
[ ] Take a screenshot or GIF for the README
Phase 7: Documentation and submission
[ ] Fill in the README: results, real examples, setup steps
[ ] Write the project report: introduction, problem statement, literature review, methodology, results, limitations, conclusion
[ ] Add a disclaimer in the report that this isn't medical advice and the data isn't clinically validated
[ ] Prepare the presentation or poster
[ ] Prepare for the viva with the expected questions: why qualifiers, why a deterministic layer, how you measured abstention, what happens if sources are wrong
[ ] Tidy the repo: tests, requirements file, instructions to reproduce the results