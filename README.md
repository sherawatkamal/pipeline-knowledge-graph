# Knowledge Graph for Genomic Pipeline Development

**[Open the interactive graph](https://sherawatkamal.github.io/pipeline-knowledge-graph/)** · ALS 5224 · Team 1 prototype

This project builds a knowledge graph (KG) of bioinformatics **tools, pipeline steps,
parameters, databases and limitations** from the highlighted passages of student pipeline
plans. An AI agent can then get a short, ordered pipeline from the graph instead of
reading whole documents.

---

# 🧭 Peer Review Guide

> **In short:** you start from **`data/extracted.json`** (already in this repo), run
> **`build_graph.py`** to build the graph, then run **`query.py`** to pull a pipeline out of
> it. You need **no API key and no internet access** after installing three Python packages.
> The whole review takes about 10 minutes.

## 1. The pipeline in brief

The full pipeline has five stages. The first two read the student plans and call an LLM,
so **we have already run them for you** and saved their result as `data/extracted.json`.
**Your review starts at stage 3.**

```mermaid
flowchart LR
    classDef done fill:#eeeeee,stroke:#9e9e9e,color:#555
    classDef input fill:#fff4cc,stroke:#c9a227,color:#222,stroke-width:3px
    classDef run fill:#d9f2e6,stroke:#19a979,color:#111,stroke-width:2px
    classDef out fill:#dbe9fb,stroke:#2a7de1,color:#111

    A["Student plans<br/>.docx / .pdf"]:::done --> B["① prepare_data.py<br/>plans → plain text"]:::done
    B --> C["② extract.py<br/>LLM extracts nodes & edges<br/>(needs Groq API key)"]:::done
    C --> D[["📥 data/extracted.json<br/><b>YOUR INPUT</b>"]]:::input
    D --> E["③ build_graph.py"]:::run
    E --> F[("data/graph.json<br/>data/graph.graphml")]:::out
    F --> G["④ query.py &quot;task&quot;"]:::run
    G --> H["📤 Ordered pipeline<br/>context (text)"]:::out
    F -. optional .-> I["⑤ visualize.py"]:::run
    I -.-> J["graph.html"]:::out
```

<sub>Grey = already done by us · Yellow = your starting input · Green = scripts you run · Blue = outputs you get</sub>

### What each script does

| # | Script | Purpose | Input → Output | Peer runs it? |
|---|---|---|---|---|
| ① | `prepare_data.py` | Turns the student `.docx`/`.pdf` plans and their highlighted passages into plain text | plans → `data/plans/*.txt` | ❌ Already done (not in this repo) |
| ② | `extract.py` | Sends each highlighted passage to an LLM (gpt-oss-120b on Groq), which returns typed nodes and edges. The code then **drops anything not backed by a verbatim quote** | text → `data/extracted.json` | ❌ Already done (needs an API key) |
| — | `schema.py` | Defines the 7 node types and 7 edge types, plus which edge connects which node types | used by the other scripts | Imported automatically |
| ③ | **`build_graph.py`** | Builds one graph from all plans. **Merges duplicates** (e.g. DADA2 from two plans becomes one node) and keeps provenance for every node and edge | `data/extracted.json` → `data/graph.json`, `data/graph.graphml` | ✅ **Yes** |
| ④ | **`query.py`** | Given a task in plain English, finds the matching plan(s) and prints the pipeline **in order**, with tools, inputs/outputs, limitations and evidence quotes | `data/graph.json` + task → text | ✅ **Yes** |
| ⑤ | `visualize.py` | Draws the graph as an interactive web page (the one linked at the top) | `data/graph.json` → `graph.html` | Optional |
| — | `token_demo.py` | Compares token counts: full plan text vs graph context | needs `data/plans/`, not in this repo | ❌ No (results are in [First results](#first-results)) |

## 2. Your input: `data/extracted.json`

This file is the saved LLM output for **3 plans** (Yuwen, Shuang, Orlando). It is a list
with one record per plan. Each record holds the passage that was read, plus the nodes and
edges the model found in it. Every node and edge carries the `evidence` quote that supports it.

```json
[
  {
    "plan": "Yuwen",
    "title": "Bulk RNA seq, chestnut blight time course (Castanea mollissima, C. dentata, F1)",
    "passage_id": "Yuwen-1",
    "passage": "Approach 2: Time-course analysis. This approach uses DESeq2 likelihood ratio tests (LRT) and maSigPro ...",
    "model": "openai/gpt-oss-120b",
    "usage": { "input_tokens": 2356, "output_tokens": 1374 },
    "nodes": [
      {
        "name": "DESeq2",
        "type": "Tool",
        "description": "Differential expression analysis tool used with likelihood ratio tests (LRT).",
        "evidence": "This approach uses DESeq2 likelihood ratio tests (LRT) and maSigPro",
        "from_highlight": true
      }
    ],
    "edges": [
      {
        "source": "Approach 2",
        "target": "DESeq2",
        "type": "USES",
        "evidence": "This approach uses DESeq2 likelihood ratio tests (LRT) and maSigPro",
        "from_highlight": true
      }
    ],
    "dropped": []
  },
  { "plan": "Shuang",  "...": "..." },
  { "plan": "Orlando", "...": "..." }
]
```

| Field | Meaning |
|---|---|
| `plan`, `title`, `passage_id` | Which student plan and which highlighted passage the record comes from |
| `passage` | The exact text the LLM read |
| `nodes[]` | Entities: `name`, `type` (Tool, Step, Parameter, DataFormat, Database, Approach, Constraint), a one-line `description`, and the verbatim `evidence` quote |
| `edges[]` | Relations between node names (`USES`, `PRECEDES`, `PRODUCES`, …), each with its own `evidence` quote |
| `from_highlight` | `true` if the quote is from the highlighted passage, `false` if it is from elsewhere in the plan |
| `dropped[]` | Anything the model returned that failed the grounding checks. It is kept here so you can see what was removed |

## 3. Setup (one time)

You need Python 3.9 or newer.

```bash
git clone https://github.com/sherawatkamal/pipeline-knowledge-graph.git
cd pipeline-knowledge-graph

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt    # networkx, pydantic, pyvis
```

## 4. Step ③: build the graph

```bash
python build_graph.py
```

<sub>Defaults: `--input data/extracted.json --outdir data`</sub>

**Expected console output:**

```text
28 nodes, 26 edges
node types: {'Approach': 3, 'Constraint': 4, 'DataFormat': 2, 'Database': 1, 'Parameter': 4, 'Step': 6, 'Tool': 8}
edge types: {'HAS_LIMITATION': 4, 'PRECEDES': 5, 'PRODUCES': 1, 'REQUIRES_INPUT': 1, 'USES': 15}
merged across plans: [('DADA2', 'Tool', ['Orlando', 'Shuang'])]
wrote data/graph.json and data/graph.graphml
```

**What it produced:** two new files in `data/`.

| Output file | What it is | Open it with |
|---|---|---|
| `data/graph.json` | The graph in NetworkX node-link JSON. This is what `query.py` and `visualize.py` read | Any text editor, or Python |
| `data/graph.graphml` | The same graph in GraphML | [Cytoscape](https://cytoscape.org/), [Gephi](https://gephi.org/), yEd |

This is the graph you just built:

![The knowledge graph built from data/extracted.json, grouped by plan](docs/kg_full_graph.png)

Note that the three plans are separate except for **DADA2** (thick black border). It is
merged into one node because both Shuang and Orlando use it.

**Snippet of `data/graph.json`:** this is the merged DADA2 node, with one provenance record per plan.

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

Edges are listed under `"links"`, for example this ordering edge in Shuang's pipeline:

```json
{
  "source": "Step:removeprimersandorientreads",
  "target": "Step:qualityfilter",
  "type": "PRECEDES",
  "plans": ["Shuang"],
  "provenance": [{ "plan": "Shuang", "passage_id": "Shuang-1",
                   "source_text": "Remove primers and orient reads, quality-filter, learn PacBio-specific error rates, ...",
                   "from_highlight": true }]
}
```

## 5. Step ④: query the graph

`query.py` takes a task written in plain English. It scores every plan against the task,
keeps the best match(es), and walks that part of the graph to print the steps **in order**.

```mermaid
flowchart LR
    T["Task<br/>'16S full length PacBio<br/>amplicon taxonomy'"] --> S["Score each plan<br/>keywords + synonyms"]
    S --> K{"Score ≥ 10?"}
    K -- yes --> W["Walk that plan's subgraph<br/>sort steps by PRECEDES<br/>attach tools, data, limits"]
    K -- no --> N["'No plan is relevant enough'<br/>→ fall back to publications"]
    W --> O["📤 Ordered pipeline<br/>+ verbatim evidence"]
```

**Try these three tasks** (one per plan), plus one that should **not** match:

```bash
python query.py "16S full length PacBio amplicon taxonomy"
python query.py "time course differential expression for bulk RNA seq"
python query.py "16S Illumina community assembly"
python query.py "single cell clustering"
```

The first task pulls out only Shuang's part of the graph (coloured below):

![Subgraph retrieved by query.py for the PacBio task](docs/kg_query_subgraph.png)

**Expected output:** `python query.py "16S full length PacBio amplicon taxonomy"`

```text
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
  - "Remove primers and orient reads, quality-filter, learn PacBio-specific error rates, infer exact amplicon sequence variants (ASVs), remove chimeras, assign taxonomy with the naive Bayesian classifier against SILVA, then analyze in phyloseq/vegan."
  - "Approach A – ASV-based: DADA2 (PacBio mode) + SILVA, downstream in R."
```

**Expected output:** `python query.py "time course differential expression for bulk RNA seq"`

```text
== Plan: Yuwen -- Bulk RNA seq, chestnut blight time course (Castanea mollissima, C. dentata, F1) (relevance score 90)
Approach: Approach 2
Pipeline steps: none named in the highlighted text
Tools/databases in this approach (not tied to a specific step):
  - DESeq2 [likelihood ratio tests (LRT)]
  - maSigPro
Limitations / constraints:
  - unevenly spaced sampling times and limited replication (affects Approach 2)
Evidence (verbatim from plan highlights):
  - "Approach 2: Time-course analysis. This approach uses DESeq2 likelihood ratio tests (LRT) and maSigPro ..."
  - "the unevenly spaced sampling times and limited replication in some conditions may affect the reliability of temporal patterns."
```

**Expected output:** `python query.py "16S Illumina community assembly"` returns **two** plans.
Orlando's scores 55 and Shuang's scores 34. Shuang's is kept because it is within 60% of the
top score.

**Expected output:** `python query.py "single cell clustering"` matches nothing:

```text
TASK: single cell clustering
No plan in the graph is relevant enough (best score 0 < 10); fall back to publications.
```

## 6. Optional: draw the graph yourself

```bash
python visualize.py          # writes graph.html; open it in a browser
```

This is the same page as the [live graph](https://sherawatkamal.github.io/pipeline-knowledge-graph/).
Hover over any node or edge to see the plan and the exact sentence it came from.

## 7. What we would like you to check

- [ ] `build_graph.py` runs and prints **28 nodes, 26 edges**, with DADA2 merged.
- [ ] Each `query.py` task returns the right plan, and Shuang's steps come out in the
      order the plan gives.
- [ ] Pick a few nodes or edges and check the `evidence` quote against the `passage`
      in `data/extracted.json`. Does the quote really support the claim?
- [ ] Is anything **missing** that the passage clearly states? (See
      [Known limitations](#known-limitations) for gaps we already know about.)
- [ ] Is the query output something an agent could follow to build the pipeline?
- [ ] Try your own task wording. Does retrieval still find the right plan?

<details>
<summary><b>Optional: ask an LLM to answer from the graph (needs a Groq API key)</b></summary>

```bash
export GROQ_API_KEY=...      # free key from console.groq.com
python query.py "16S full length PacBio amplicon taxonomy" --answer
```

This sends the graph context and the task to `openai/gpt-oss-120b` and prints the answer
with its token usage. The key is read from the environment only and is never printed or
saved. `--baseline` (full plan text) is not available from this repo because the plan
texts are not included.

</details>

---

# About the project

## The idea

An agent that designs a bioinformatics pipeline usually reads whole papers or plans. That
costs many tokens, and the useful facts (which tools, in which order, with which
settings) are buried in prose. A knowledge graph stores just those facts, each linked to
the sentence that supports it. We compare two kinds of agent:

| Agent | Context it gets |
|---|---|
| Publications-only | Full plan or paper text |
| Graph-assisted | The subgraph returned by `query.py` |

They are compared on **token usage**, **pipeline accuracy** and **efficiency**.

## How `extract.py` keeps the graph grounded

```mermaid
flowchart TD
    P["Highlighted passage"] --> L["LLM, strict JSON-schema mode<br/>(schema.py)"]
    L --> C{"Checks in code"}
    C -->|"evidence is a verbatim quote"| K["kept"]
    C -->|"Tool / Step / Parameter / DataFormat / Database<br/>quoted from the highlight"| K
    C -->|"edge joins allowed node types<br/>(e.g. PRECEDES = Step → Step)"| K
    C -->|"fails any check"| X["dropped[] (logged for review)"]
    K --> J["data/extracted.json"]
```

## Schema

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

Every node and edge carries **provenance** (`plan`, `passage_id`, `source_text`,
`from_highlight`). This is added by our code, never by the model.

## First results

Run on 30 Nov 2026 with `openai/gpt-oss-120b`.

**Graph:** 28 nodes and 26 edges. DADA2 is merged across two plans. 2 edges were dropped
for connecting the wrong node types, and no nodes were dropped as ungrounded.

**Context size** (exact gpt-oss-120b token counts, from `token_demo.py`):

| Task | All 3 plans | Matching plan | Graph context | Matching ÷ graph |
|---|---:|---:|---:|---:|
| time course differential expression for bulk RNA seq | 5,254 | 1,196 (Yuwen) | 206 | **5.8×** |
| 16S full length PacBio amplicon taxonomy | 5,254 | 2,183 (Shuang) | 277 | **7.9×** |
| 16S Illumina community assembly | 5,254 | 4,057 (Orlando + Shuang) | 556 | **7.3×** |

The graph context is **about 6–8× smaller** than the matching plan text. Whether an agent
can still build a *correct* pipeline from it has **not been tested yet**.

## Known limitations

- **The highlights decide what the graph contains.** Yuwen's highlight covers only the
  time-course approach, so there are no QC or alignment steps for bulk RNA-seq. Orlando's
  highlight lists tools without an order, so it has no `PRECEDES` edges.
- **The model skipped some relations the plans state.** For example, no `CHOSEN_OVER`
  edges were created, so rejected options such as Shuang's Emu are missing. Shuang's steps
  are also not linked to "Approach A" by an edge.
- **Retrieval is keyword-based**, with no embeddings. A task phrased very differently from
  the plan titles can miss.
- **Entity merging is string-based.** For example, "SILVA 138" and "SILVA SSU r138" are
  not merged unless an alias is added to `ALIASES` in `build_graph.py`.
- **Three plans is a demonstration, not an evaluation.** The token ratios above are not
  yet a measured result.

## Next steps

1. Hand-label a small gold set to measure extraction precision and recall.
2. Add the remaining plans (Kushal: GWAS; Elowen: genome reproduction; Vinny: virome discovery).
3. Run the agent comparison on 5–10 pipeline tasks with reference answers, scoring token
   use, wall-clock time and pipeline accuracy (step/tool overlap and order).
4. Expose the graph to the agent as tools (for example `get_steps(task)`) and add
   embedding-based retrieval.
5. Link nodes to standard ontologies (EDAM, bio.tools).

## Repo contents

```text
.
├── README.md
├── index.html            # the live interactive graph (GitHub Pages)
├── requirements.txt      # networkx, pydantic, pyvis
├── schema.py             # node/edge types and rules
├── build_graph.py        # ③ extracted.json → graph.json / graph.graphml
├── query.py              # ④ task → ordered pipeline context
├── visualize.py          # ⑤ graph.json → graph.html
├── extract.py            # ② LLM extraction (already run; imported by query.py --answer)
├── token_demo.py         # token comparison (needs plan texts, not included)
├── data/
│   └── extracted.json    # 📥 peer-review input
└── docs/                 # images used in this README
```
