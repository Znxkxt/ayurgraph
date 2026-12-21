<div align="center">

# 🌿 AyurGraph

### Beyond Triples: a qualifier-rich knowledge graph for trustworthy Ayurvedic question answering

**It knows which plant, which part, which preparation, which text. And it knows when it doesn't know.**

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Neo4j](https://img.shields.io/badge/graph-Neo4j-008CC1)

</div>

---

## The problem

Ayurvedic knowledge is conditional. "Brahmi reduces Pitta" is not a complete fact:

- 🌱 **Which plant?** One vernacular name can refer to more than one species.
- 🍃 **Which part?** Root, leaf and bark can act differently (*Prayojyanga*).
- 🧪 **Which preparation?** Powder, decoction and oil are not interchangeable (*Kalpana*).
- 📜 **Which text?** Classical texts (*Samhita*, *Nighantu*) sometimes disagree.
- ⚡ **Which exceptions?** General Rasa-Dosha rules have herbs that break them (*Prabhava*).

Standard knowledge graphs flatten all of this into `Herb → treats → Disease`. Language models then answer fluently anyway, even when the evidence is missing, ambiguous or contradictory.

## The idea

AyurGraph stores every fact as an **assertion with qualifiers**, and reasons over those qualifiers with **deterministic rules**. The language model never decides what is true. It only translates questions into queries and phrases the result.

Every question ends in one of four outcomes:

| Outcome | When | What the user gets |
|---|---|---|
| ✅ **Answer** | Evidence found, no disagreement | The answer with its sources |
| ⚔️ **Conflict** | Sources disagree on the *same* qualifiers | Both positions, each with its source |
| ❓ **Clarify** | A needed qualifier is missing or ambiguous | A question back (e.g. which species?) |
| 🛑 **Abstain** | No evidence in the graph | "I don't know", with the reason |

A key design rule: **two statements only conflict if their qualifiers match.** If one text says *root* and another says *leaf*, that is two different facts, not a contradiction.

## Illustrative example

> These examples show intended behavior. Herb facts here are placeholders, not verified Ayurvedic claims.

```text
Q: Does Brahmi pacify Pitta?
→ ❓ CLARIFY
  "Brahmi" maps to more than one species in the graph.
  Which plant do you mean?  [Bacopa monnieri]  [Centella asiatica]

Q: Effect of <herb>, <part>, as <preparation> on <dosha>?
→ ⚔️ CONFLICT
  Text A (verse ref): <effect A>
  Text B (verse ref): <effect B>
  Same species, part and preparation. These sources disagree.

Q: What does <herb> do when taken as an oil?
→ 🛑 ABSTAIN
  No assertion for this preparation exists in the graph.
```

## Architecture

```mermaid
flowchart LR
    U[User question] --> P[LLM: question → structured query<br/>with qualifier slots]
    P --> C{Qualifiers<br/>sufficient?}
    C -- No --> CL[❓ Clarify]
    C -- Yes --> G[(Neo4j graph<br/>assertion nodes)]
    G --> R[Deterministic reasoner<br/>conflict + exception rules]
    R --> D{Outcome}
    D --> A[✅ Answer]
    D --> F[⚔️ Conflict]
    D --> X[🛑 Abstain]
    A & F & X & CL --> V[LLM: phrase the response<br/>+ graph path visualizer]
```

## Data model

Facts are stored as **assertion nodes** rather than plain edges, because Neo4j relationships cannot point to other relationships. This makes qualifiers first-class and conflict detection a simple query.

```text
(:Herb)-[:HAS_ASSERTION]->(:Assertion {direction})
(:Assertion)-[:FOR_SPECIES]->(:Species)
(:Assertion)-[:USES_PART]->(:PlantPart)
(:Assertion)-[:PREPARED_AS]->(:Preparation)
(:Assertion)-[:ON_DOSHA]->(:Dosha)
(:Assertion)-[:STATED_IN]->(:Source {text, verse})
(:Assertion)-[:EXCEPTION_TO]->(:Rule)
```

Conflict detection: same qualifiers, different claim.

```cypher
MATCH (a1:Assertion)-[:FOR_SPECIES]->(sp:Species)<-[:FOR_SPECIES]-(a2:Assertion),
      (a1)-[:USES_PART]->(pt:PlantPart)<-[:USES_PART]-(a2),
      (a1)-[:PREPARED_AS]->(pr:Preparation)<-[:PREPARED_AS]-(a2),
      (a1)-[:ON_DOSHA]->(d:Dosha)<-[:ON_DOSHA]-(a2)
WHERE a1.direction <> a2.direction
  AND elementId(a1) < elementId(a2)
RETURN sp, pt, pr, d, a1, a2
```

## Evaluation

AyurGraph is evaluated on a hand-built benchmark with four question types, matching the four outcomes:

- **Answerable**: the graph holds a single consistent answer
- **Conflicting**: sources disagree under identical qualifiers
- **Underspecified**: a qualifier is missing or ambiguous
- **Unanswerable**: the graph has no relevant evidence

Compared against a **plain-triple graph + LLM baseline** using:

- Accuracy on answerable questions
- Abstention precision and recall
- Over-answer rate (answering when the correct behavior is to conflict, clarify or abstain)

*Results will be added here as experiments finish.*

## Tech stack

| Layer | Tools |
|---|---|
| Graph database | Neo4j |
| Backend and reasoning | Python, Neo4j Python driver |
| LLM (query + phrasing only) | API model as main agent, small local models via Ollama as a comparison |
| Interface | HTML, CSS, JavaScript, graph visualization showing the traversed path |

## Roadmap

- [ ] Pilot: 5 herbs annotated by hand, loaded into Neo4j
- [ ] Finalize schema and qualifier vocabulary
- [ ] Annotate the full herb set from classical texts
- [ ] Conflict and exception rules
- [ ] Question → structured query translation, with retry on failed queries
- [ ] Four-outcome response logic
- [ ] Benchmark of the four question types
- [ ] Baseline comparison and results
- [ ] Web interface with path visualization
- [ ] Expert review of a sample of annotations

## Related work

AyurGraph builds on existing Ayurvedic knowledge graphs (AyurKOSH, GRAYU, IMPPAT-KG), qualifier-based (hyper-relational) graph research such as StarE, and work on knowledge conflicts and abstention in LLMs. To the best of the author's literature review, no existing system combines qualifier-aware reasoning, source-conflict detection and abstention for Ayurveda. This review was not exhaustive.

## Who is this for?

Students, researchers and developers working with Ayurvedic knowledge, and anyone who wants answers traceable to a source. A reusable design for other traditional medicine domains is a longer-term aim.

## ⚠️ Disclaimer

AyurGraph is a **research and educational project**. It is not a medical device and does not provide medical advice, diagnosis or treatment. Annotations are drawn from classical texts and have not been clinically validated. Always consult a qualified practitioner.

## Authors

1. **Gairik Chakraborty**, B.Tech CSBS, Meghnad Saha Institute of Technology
2. **Aniket Biswas**, B.Tech CSBS, Meghnad Saha Institute of Technology
3. **Akash Sardar**, B.Tech CSBS, Meghnad Saha Institute of Technology
4. **Rishab Bir**, B.Tech CSBS, Meghnad Saha Institute of Technology
5. **Ashmita Patra**, B.Tech CSBS, Meghnad Saha Institute of Technology
6. **Debanjana Roy Chowdhury**, B.Tech CSBS, Meghnad Saha Institute of Technology

Guide: **Mr. Biplab Mandal**
