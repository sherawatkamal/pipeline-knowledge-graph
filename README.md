# Knowledge Graph for Genomic Pipeline Development

**[Open the interactive graph](https://sherawatkamal.github.io/pipeline-knowledge-graph/)**

This repo hosts an interactive knowledge graph (KG) of bioinformatics **tools, pipeline
steps, parameters, databases and limitations**. The graph is built from the highlighted
passages of student pipeline plans in ALS 5224. It is a Team 1
prototype.

**The goal:** give an AI agent a compact, ordered view of a pipeline instead of having
it read whole documents. A graph-assisted agent can then be compared with a
publications-only agent on **token usage**, **pipeline accuracy** and **efficiency**.

---

## Contents

- [What you are looking at](#what-you-are-looking-at)
- [How the graph is built](#how-the-graph-is-built)
- [Schema](#schema)
- [KG snippet: one pipeline in the graph](#kg-snippet-one-pipeline-in-the-graph)
- [From graph to agent context](#from-graph-to-agent-context)
- [First results](#first-results)
- [Known limitations](#known-limitations)
- [Next steps](#next-steps)

---

## What you are looking at

The [live page](https://sherawatkamal.github.io/pipeline-knowledge-graph/) is a
[vis-network](https://visjs.github.io/vis-network/) graph made with pyvis. It currently
covers three plans:

| Plan | Pipeline |
|---|---|
| Yuwen | Bulk RNA-seq time course (chestnut blight) |
| Shuang | 16S full-length PacBio amplicons (crabmeat shelf life) |
| Orlando | 16S Illumina V3–V4 (soybean rhizosphere community assembly) |

**How to read it**

| Visual | Meaning |
|---|---|
| ★ purple star | **Approach**: an overall strategy in a plan |
| 🔵 blue dot | **Step**: a pipeline stage |
| 🟠 orange dot | **Tool**: a software package |
| ⚪ grey dot | **Parameter**: a mode or setting |
| 🟩 green box | **DataFormat**: data passed between steps |
| 🟨 gold cylinder | **Database**: a reference database |
| 🔺 red triangle | **Constraint**: a limitation or resource need |
| Thick border, larger node | Shared by more than one plan (e.g. **DADA2**, used by Shuang and Orlando) |
| Dashed edge | Alternative / chosen-over relation |

**Hover** over any node or edge to see its **provenance**: which plan it came from and
the exact sentence that supports it. **Drag** nodes to rearrange, and **scroll** to zoom.

---

## How the graph is built

```mermaid
flowchart TD
    A["📄 Student plans<br/>(.docx / .pdf)"] --> P
    H["🖍️ highlights.md<br/>highlighted passages"] --> P
    P["<b>prepare_data.py</b><br/>convert to plain text"] --> T["data/plans/*.txt<br/>data/highlights.md"]
    T --> E["<b>extract.py</b><br/>LLM (gpt-oss-120b on Groq)<br/>strict JSON-schema output"]
    S["<b>schema.py</b><br/>node & edge types"] -.-> E
    E --> C{"Grounding checks"}
    C -- "evidence quoted verbatim,<br/>edge types valid" --> X["data/extracted.json"]
    C -- "fails a check" --> D["'dropped' list<br/>(kept for review)"]
    X --> B["<b>build_graph.py</b><br/>merge duplicates across plans<br/>attach provenance"]
    B --> G[("data/graph.json<br/>data/graph.graphml")]
    G --> V["<b>visualize.py</b><br/>→ index.html (this site)"]
    G --> Q["<b>query.py</b><br/>task → ordered pipeline context"]
    Q --> K["<b>token_demo.py</b><br/>tokens: full plan vs graph"]
    Q --> L["--answer<br/>LLM answers from graph context"]
```

**Step by step**

1. **Prepare.** The plans and their highlighted passages are converted to plain text.
2. **Extract.** One LLM call per plan turns the highlighted passage into nodes and edges.
   Groq's strict JSON-schema mode forces the output to match `schema.py`, and responses
   are cached so re-runs cost nothing.
3. **Ground.** The code checks every model claim before keeping it:
   - each node and edge must include a **verbatim quote** from the plan;
   - Tools, Steps, Parameters, DataFormats and Databases must come from the
     **highlighted** text;
   - edges must connect allowed node types (for example `PRECEDES` must be Step → Step).

   Anything that fails is dropped and logged, not silently kept.
4. **Merge.** Nodes with the same type and normalized name are merged across plans, so
   DADA2 from Shuang and DADA2 from Orlando become **one node** with two provenance records.
5. **Use.** The graph is drawn as this web page, and it is queried to give an agent a
   short pipeline context.

---

## Schema

```mermaid
flowchart LR
    AP(["Approach"]) -- USES --> ST["Step"]
    AP -- USES --> TO["Tool"]
    ST -- PRECEDES --> ST
    ST -- USES --> TO
    ST -- USES --> DB[("Database")]
    ST -- USES --> PA["Parameter"]
    TO -- USES --> PA
    TO -- USES --> DB
    ST -- REQUIRES_INPUT --> DF[/"DataFormat"/]
    ST -- PRODUCES --> DF
    AP -- HAS_LIMITATION --> CO{{"Constraint"}}
    TO -. "ALTERNATIVE_TO /<br/>CHOSEN_OVER" .-> TO
    AP -. "ALTERNATIVE_TO /<br/>CHOSEN_OVER" .-> AP
```

| Node type | Meaning | Examples |
|---|---|---|
| Tool | Software package | DADA2, DESeq2, maSigPro, iCAMP |
| Step | Pipeline stage | remove chimeras, assign taxonomy |
| Parameter | Mode or setting of a tool or step | PacBio mode, likelihood ratio tests |
| DataFormat | Data passed between steps | reads, ASVs |
| Database | Reference database | SILVA |
| Approach | Overall strategy in a plan | Approach A (ASV-based) |
| Constraint | Limitation or resource need | needs HPC, V3–V4 limits species names |

| Edge type | Connects |
|---|---|
| `PRECEDES` | Step → Step (only where the text gives an order) |
| `USES` | Approach → Step/Tool; Step → Tool/Database/Parameter; Tool → Database/Parameter |
| `REQUIRES_INPUT` / `PRODUCES` | Step or Tool → DataFormat |
| `ALTERNATIVE_TO` | Tool ↔ Tool, Approach ↔ Approach |
| `CHOSEN_OVER` | Approach/Tool → the option the plan rejected |
| `HAS_LIMITATION` | Approach/Tool/Step → Constraint |

Every node and edge carries **provenance**: `{plan, passage_id, source_text, from_highlight}`.
This is added by the code, never by the model.

---

## KG snippet: one pipeline in the graph

This is the part of the graph extracted from **Shuang's** 16S PacBio plan. Orlando's
approach is included where the two plans **share the DADA2 node**.

```mermaid
flowchart LR
    classDef approach fill:#7b4fd6,color:#fff,stroke:#5a35a8
    classDef step fill:#2a7de1,color:#fff,stroke:#1c5aa6
    classDef tool fill:#e8743b,color:#fff,stroke:#b5541f
    classDef param fill:#9e9e9e,color:#fff,stroke:#6e6e6e
    classDef data fill:#19a979,color:#fff,stroke:#0f7a56
    classDef db fill:#c9a227,color:#fff,stroke:#957716
    classDef shared fill:#e8743b,color:#fff,stroke:#000,stroke-width:4px

    AA(["Approach A<br/>(Shuang)"]):::approach
    AO(["ASV + compositional +<br/>bin-level null model<br/>(Orlando)"]):::approach

    R[/"reads"/]:::data
    S1["Remove primers<br/>and orient reads"]:::step
    S2["quality-filter"]:::step
    S3["learn PacBio-specific<br/>error rates"]:::step
    S4["infer exact ASVs"]:::step
    S5["remove chimeras"]:::step
    S6["assign taxonomy"]:::step
    ASV[/"ASVs"/]:::data

    DADA2["DADA2"]:::shared
    PB["PacBio mode"]:::param
    SILVA[("SILVA")]:::db
    PHY["phyloseq"]:::tool
    VEG["vegan"]:::tool

    S1 -- REQUIRES_INPUT --> R
    S1 -- PRECEDES --> S2 -- PRECEDES --> S3 -- PRECEDES --> S4 -- PRECEDES --> S5 -- PRECEDES --> S6
    S4 -- PRODUCES --> ASV
    S6 -- USES --> SILVA

    AA -- USES --> DADA2
    AA -- USES --> SILVA
    AA -- USES --> PHY
    AA -- USES --> VEG
    DADA2 -- USES --> PB
    AO -- USES --> DADA2
```

<sub>DADA2 has a thick black border because it is shared by two plans. In the live page
the same node is drawn larger, with a thicker border.</sub>

### The same snippet as data (`data/graph.json`)

The shared **DADA2** node keeps a provenance record from each plan:

```json
{
  "id": "Tool:dada2",
  "name": "DADA2",
  "type": "Tool",
  "description": "Software for amplicon sequence processing.",
  "plans": ["Orlando", "Shuang"],
  "provenance": [
    { "plan": "Shuang",  "passage_id": "Shuang-1",  "source_text": "DADA2 (PacBio mode)", "from_highlight": true },
    { "plan": "Orlando", "passage_id": "Orlando-1", "source_text": "DADA2 ASVs",          "from_highlight": true }
  ]
}
```

An ordering edge, with the sentence that justifies it:

```json
{
  "source": "Step:removeprimersandorientreads",
  "target": "Step:qualityfilter",
  "type": "PRECEDES",
  "plans": ["Shuang"],
  "provenance": [
    {
      "plan": "Shuang",
      "passage_id": "Shuang-1",
      "source_text": "Remove primers and orient reads, quality-filter, learn PacBio-specific error rates, infer exact amplicon sequence variants (ASVs), remove chimeras, assign taxonomy with the naive Bayesian classifier against SILVA, then analyze in phyloseq/vegan.",
      "from_highlight": true
    }
  ]
}
```

---

## From graph to agent context

Instead of pasting whole plans into a prompt, `query.py` finds the relevant plan(s) for
a task and prints a short, ordered pipeline from the graph:

```mermaid
flowchart LR
    U["Task:<br/>'16S full length PacBio<br/>amplicon taxonomy'"] --> M["Match plans<br/>(keywords + synonyms,<br/>relevance floor)"]
    M --> W["Walk the subgraph<br/>PRECEDES order,<br/>tools, inputs/outputs"]
    W --> O["Compact context<br/>+ verbatim evidence"]
    O --> AG["🤖 Agent / LLM"]
```

```text
$ python query.py "16S full length PacBio amplicon taxonomy"

TASK: 16S full length PacBio amplicon taxonomy
PIPELINE CONTEXT FROM KNOWLEDGE GRAPH (student plans, highlighted passages only)

== Plan: Shuang -- 16S full length PacBio, crabmeat shelf life (relevance score 84)
Approach: Approach A
Pipeline steps (in order):
  1. Remove primers and orient reads; input: reads
  2. quality-filter
  3. learn PacBio-specific error rates
  4. infer exact amplicon sequence variants (ASVs); output: ASVs
  5. remove chimeras
  6. assign taxonomy -- uses: SILVA (database)
Tools/databases in this approach (not tied to a specific step):
  - DADA2 [PacBio mode]  (also used in: Orlando)
  - phyloseq
  - vegan
Evidence (verbatim from plan highlights):
  - "Remove primers and orient reads, quality-filter, learn PacBio-specific error rates, ..."
  - "Approach A – ASV-based: DADA2 (PacBio mode) + SILVA, downstream in R."
```

With `--answer`, this context is sent to the LLM, which must answer only from it and
cite evidence. `--baseline` also runs the same question with the full plan text, so the
two token costs can be compared.

---

## First results

Run on 30 Nov 2026 with `openai/gpt-oss-120b`.

**Graph:** 28 nodes and 26 edges. DADA2 is merged across two plans. 2 edges were
dropped for connecting the wrong node types, and no nodes were dropped as ungrounded.

**Context size** (exact gpt-oss-120b token counts):

| Task | All 3 plans | Matching plan | Graph context | Matching ÷ graph |
|---|---:|---:|---:|---:|
| time course differential expression for bulk RNA seq | 5,254 | 1,196 (Yuwen) | 206 | **5.8×** |
| 16S full length PacBio amplicon taxonomy | 5,254 | 2,183 (Shuang) | 277 | **7.9×** |
| 16S Illumina community assembly | 5,254 | 4,057 (Orlando + Shuang) | 556 | **7.3×** |

The graph context is **about 6–8× smaller** than the matching plan text. Whether an
agent can still build a *correct* pipeline from that smaller context has **not been
tested yet**. See [Next steps](#next-steps).

---

## Known limitations

- **The highlights decide what the graph contains.** Yuwen's highlight covers only the
  time-course approach, so there are no QC or alignment steps for bulk RNA-seq.
  Orlando's highlight lists tools without an order, so it has no `PRECEDES` edges.
- **The model skipped some relations the plans state.** For example, no `CHOSEN_OVER`
  edges were created, so rejected options such as Shuang's Emu are missing.
- **Retrieval is keyword-based**, with no embeddings. A task phrased very differently
  from the plan titles can miss.
- **Entity merging is string-based.** For example, "SILVA 138" and "SILVA SSU r138" are
  not merged unless an alias is added.
- **Three plans is a demonstration, not an evaluation.** The token ratios above are not
  yet a measured result.

---

## Next steps

1. Hand-label a small gold set to measure extraction precision and recall.
2. Add the remaining plans (Kushal: GWAS; Elowen: genome reproduction; Vinny: virome
   discovery).
3. Run the agent comparison on 5–10 pipeline tasks with reference answers, scoring
   token use, wall-clock time and pipeline accuracy (step/tool overlap and order).
4. Expose the graph to the agent as tools (for example `get_steps(task)` or
   `get_alternatives(tool)`) and add embedding-based retrieval.
5. Link nodes to standard ontologies (EDAM, bio.tools).

---

## About this repo

This repo contains only the published page (`index.html`). The pipeline code
(`prepare_data.py`, `extract.py`, `build_graph.py`, `visualize.py`, `query.py`,
`token_demo.py`) lives in the Team 1 project folder. To update the site, regenerate
`graph.html` with `visualize.py`, copy it here as `index.html`, and push. GitHub Pages
redeploys within a minute or two.
