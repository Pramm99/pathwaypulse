# PathwayPulse

**Resolving contradictory pathway enrichment in single-cell RNA-seq with retrieval-augmented LLMs and verified citations.**

![PathwayPulse verdict for GO:0072678 (T cell migration): the pathway reads as activated (NPS +0.33), with the genes that push it up, the ones that push it down and how each phase got there](docs/img/resultado-ruta.png)

<sub>The web app on the CIMUS data: verdict for *T cell migration* (GO:0072678), the genes behind it and how each phase reached it. The interface is in Spanish.</sub>

PathwayPulse takes the Gene Ontology (GO) enrichment results of a single-cell RNA-seq study and answers the question classic enrichment cannot: **is each pathway actually activated or inhibited?** For every gene–pathway pair it decides, from curated annotations and the biomedical literature, whether the gene **activates** or **inhibits** the pathway, has no effect, or remains unknown. Signs come from curated GO annotations when those are enough; otherwise an LLM reads the abstracts, and its answer only counts if it is backed by a verbatim quote checked against the source. The signs are then combined into a **Net Pathway Score** per pathway.

It was built for CIMUS (Center for Research in Molecular Medicine and Chronic Diseases, University of Santiago de Compostela) on Natural Killer (NK) cells from head and neck squamous cell carcinoma (larynx and pharynx). The cell type and tissue are configurable. It runs entirely on **free** models and APIs.

> Most of the documentation (architecture, ADRs, specs) is written in Spanish, the working language of the team.

## The problem

Enrichment tools only say whether a gene *belongs* to a pathway, not whether it pushes the pathway up or down. Take a pathway with 10 up-regulated and 12 down-regulated genes: classic tools report it as both "activated" and "suppressed". Sorting that out by hand means reading the literature gene by gene, which takes hours per pathway and is not feasible for hundreds of them.

## How it works

```
GO enrichment (up / down lists)
        │
        ▼
1 · Ingestion ── GO ontology + GAF annotations (whole subtree) → PMIDs → abstracts
        │         (Europe PMC, NCBI, GeneRIF, gene2pubmed + MeSH); immunoglobulins set aside;
        │         GO polarity triage accepts the pairs curated GO already resolves
        ▼
2 · Inference ── a free LLM reads each abstract and returns a sign (+1 / −1 / neutral) with a quote;
        │         code verifies the quote, applies a confidence threshold, cross-checks GO
        │         and decides UNKNOWN — never the model
        ▼
3 · Scoring ──── weighted vote per gene–pathway pair → contribution = sign × expression direction
        │         → Net Pathway Score (−1…+1) → activated / inhibited / mixed / insufficient
        │         (+ optional log2 fold-change sensitivity score)
        ▼
4 · Web app ──── run one pathway end to end, read the verdict in plain language,
                  override any gene with expert judgement, export to Excel
```

- **Grounded, not generated:** an LLM sign only counts if its supporting quote appears verbatim in the abstract and its confidence is high enough (or it matches the curated GO polarity). Conflicting evidence is flagged for expert review instead of averaged away ([ADR-003](decisions/adr-003-control-alucinaciones-unknown.md)).
- **Direction × sign:** an inhibitor that goes up *slows* the pathway down. The score multiplies each gene's functional sign by its expression direction, so feedback brakes show up explicitly. All genes weigh the same. If the study provides a log2 fold-change table, a second, weighted score flags the pathways whose reading depends on how much each gene changes ([scoring spec](specs/scoring-net-pathway-score.md)).
- **Zero cost:** Gemini 3.5 Flash-Lite as the main model and gpt-oss-120b (Groq) only as a fallback, chosen through a benchmark ([ADR-005](decisions/adr-005-eleccion-modelo-coste-cero.md)). No databases: local caches and a JSONL log of every model answer, so runs can be resumed and replayed without paying twice ([ADR-004](decisions/adr-004-persistencia-ficheros-locales.md)).
- **Desktop app:** a Windows installer bundles the web app and the pipeline. Users do not need Python or Node ([ADR-006](decisions/adr-006-programa-de-escritorio.md)).

## Results

Reference run on the full CIMUS dataset (2026-11-13):

| | |
|---|---|
| Input | 352 GO pathways, 224 genes, 3,172 gene–pathway pairs |
| Pathway readings | 132 activated · 29 inhibited · 45 mixed · 146 insufficient evidence |
| Model benchmark (100-case gold set) | Gemini 3.5 Flash-Lite: 84 % accuracy (95 % CI 76–91) · gpt-oss-120b: 85 % (78–92) |
| One pathway, cold start | 2.4–22 min, depending on Europe PMC; 9–20 s with warm caches |
| One pathway, by hand | ~2 h, measured with a CIMUS expert on GO:0072676 (18 genes) |

Details and caveats: [KPIs](docs/kpis.md), [benchmark spec](specs/benchmark-gold-set.md), [known limitations](docs/limitacion-pares-sin-abstract.md).

## Download

**[Download the Windows installer](https://github.com/Pramm99/pathwaypulse/releases/latest)** (`Instalar.PathwayPulse.exe`). It installs per user, needs no admin rights and does not need Python or Node. During installation it downloads the Gene Ontology files (internet connection required).

- The installer is not signed, so Windows SmartScreen may warn you: click *More info* → *Run anyway*.
- To run the LLM you need your own free API keys (Gemini and/or Groq). Add them in the app under ⚙ → *token-api*.
- The installer does not include any input data: you upload your own pathway Excel files in the app. The CIMUS files in [`codigo/datos_entrada/`](codigo/datos_entrada) show the expected format. The real CIMUS log2 fold-change table is not included.
- The interface is in Spanish.

## Quick start (from source)

Requirements: Python 3.12+ and, for the web app, Node.js 22.18+ (tested with Python 3.12–3.14 and Node 24).

```bash
cd codigo
pip install -r requirements.txt
cp .env.example .env              # add GEMINI_API_KEY, GROQ_API_KEY (free tiers) and NCBI_EMAIL

python fase1_ingesta/main.py      # Phase 1: ingestion (≈1 h cold for the full dataset, minutes with caches)
python -m fase2_inferencia ejecutar   # Phase 2: LLM inference (resumable if a free quota runs out)
python -m fase3_scoring           # Phase 3: Net Pathway Score → data/fase3_scoring.xlsx (seconds, offline)

python -m pytest                  # tests: offline, no API keys needed
```

Web app (run a single pathway end to end):

```bash
python fase4_frontend/api_puente.py                      # local bridge on http://127.0.0.1:8000
cd fase4_frontend && npm install && npm run dev          # UI on http://localhost:5173/
```

To build the Windows installer: `python empaquetado/construir.py` (needs `pip install pyinstaller`). See the [web app guide](codigo/fase4_frontend/instrucciones_uso_frontend.md).

**Another cell type or tissue:** edit `codigo/estudio.json` (cell type and its Cell Ontology term, cell class, tissue, the two pathway Excel files and, optionally, a log2 fold-change table), or point the `ESTUDIO_JSON` environment variable at another file. The pipeline only supports human genes, and accuracy has only been measured on NK cells.

## Repository layout

```
├── ARCHITECTURE.md        component diagram and data flow
├── decisions/             architecture decision records (ADR-001 … ADR-006)
├── specs/                 functional specs with acceptance criteria linked to tests
├── docs/                  KPIs, known limitations and the initial design alternatives
└── codigo/
    ├── fase1_ingesta/     Phase 1: GO, GAF, immunoglobulins, GO polarity triage, literature sources, abstracts
    ├── fase2_inferencia/  Phase 2: questions, prompt, LLM clients, answer log, validation
    ├── fase3_scoring/     Phase 3: sign per gene–pathway pair and Net Pathway Score
    ├── fase4_frontend/    Phase 4: React + Vite web app and local HTTP bridge
    ├── empaquetado/       Windows desktop app and installer
    ├── evaluacion/        gold set, labelling guide and model benchmark
    ├── tests/             pytest suite (offline; also runs the UI tests with node)
    ├── datos_entrada/     input data from CIMUS (GO enrichment of up / down genes)
    └── estudio.json       the study being analysed (cell type, tissue, input files)
```

## Team

Built as the CU-01 project of *Proyecto Integrador de Inteligencia Artificial II* (BSc in Artificial Intelligence, University of Santiago de Compostela, 2026), a real-world challenge proposed by CIMUS:

- **Iria Varela Palmás**: MLOps & NLP engineer
- **Luis Pérez Jiménez**: clinical liaison & ML engineer
- **Pablo Rey Mariño**: project manager & data analyst

## License

The code is released under the [MIT License](LICENSE). The input data in `codigo/datos_entrada/` was provided by CIMUS for this project and is not covered by the license. CIMUS's differential-expression (log2 fold-change) table is not published. Without it, the pipeline skips the sensitivity score.
