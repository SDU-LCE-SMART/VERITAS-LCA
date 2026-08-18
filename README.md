# VERITAS-LCA: Verifiable Extraction and Research Integrity Tool for Automated Synthesis in LCA

## Status

| Item | Value |
|---|---|
| Project state | Ongoing research and development |
| Collaborators | Mohammadhossein Narang, Benyamin Khoshnevisan |
| Contact person | mhna@igt.sdu.dk , bekh@igt.sdu.dk (If you are willing to use BETA version please contact us.)|
| Open-source plan | This repository will be made open source after the scientific papers are published. |

---

```mermaid
graph TD
    Vision(Accelerating Sustainability Research)
    Vision --> Discover(Automated Discovery)
    Vision --> Extract(High-Fidelity Extraction)
    Vision --> Verify(Computational Truth)
    
    Discover -.-> Speed(10x Faster Ingestion)
    Extract -.-> Precision(Table & Text Accuracy)
    Verify -.-> trust(Zero-Hallucination QA)
    
    style Vision fill:#2ecc71,color:#fff
    style Discover fill:#3498db,color:#fff
    style Extract fill:#e67e22,color:#fff
    style Verify fill:#9b59b6,color:#fff
```

## 1. Executive Summary: Redefining Environmental Analysis

VERITAS-LCA is an advanced, integrated research platform specifically engineered to address the significant complexities, meticulous data requirements, and intensive time investments inherent in comprehensive Life Cycle Assessment (LCA). 

As global sustainability goals become increasingly urgent, the need for rapid, accurate, and verifiable environmental assessments has never been greater. However, traditional LCA research remains a bottleneck, a painstaking, manual process of navigating academic silos, extracting fragmented data from unstructured documents, and synthesizing findings while maintaining an audit trail for every data point.

This platform redefines the LCA research paradigm. By leveraging a custom-orchestrated suite of state-of-the-art Artificial Intelligence models, VERITAS-LCA provides a seamless, end-to-end digital twin of the research process. It automates the drudgery of data collection and extraction, empowering researchers to redirect their expertise toward high-level model analysis, impact synthesization, and strategic decision-making.

At the heart of VERITAS-LCA is the principle of **computational verifiability**. Every insight generated, every data point extracted, and every answer synthesized by the platform is strictly grounded in the underlying source material. By providing granular provenance for its entire output, the platform eliminates the "black box" nature of traditional AI, ensuring that all research findings are transparent, auditable, and fully reproducible for peer review and industrial compliance.

---

## 2. The Core Challenge: The Data Processing Bottleneck

Life Cycle Assessment is the gold standard for evaluating the environmental impacts of products and systems across their entire life cycle. However, its effectiveness is often hampered by the immense effort required to gather and process the necessary data. 

A typical researcher's workflow is characterized by several critical friction points that this platform is built to solve.

### 2.1 The Information Discovery Barrier
Researchers spend a disproportionate amount of time navigating academic search engines (such as Scopus, OpenAlex, or Semantic Scholar). This involves:
- Crafting complex Boolean queries.
- Manually weeding out irrelevant results.
- Managing large bibliographies across disparate tools.
- Dealing with "search fatigue" which often leads to incomplete literature reviews.

### 2.2 The PDF Extraction Tax
Academic knowledge is locked within unstructured PDF documents. Manually identifying and copying key LCA parameters, such as functional units (FU), system boundaries, inventory data (LCI), and midpoint impact results, is a slow, error-prone task. 

This manual "extraction tax" significantly limits the scope of meta-analyses and comparative studies, making it difficult to keep pace with the rapidly growing body of environmental research.

### 2.3 The Provenance Crisis
In a rigorous research environment, every claim must be backed by a source. When working with dozens or hundreds of documents, maintaining an accurate link between a synthesized finding and the exact paragraph or table in a specific paper becomes a massive organizational challenge. 

This "provenance gap" makes it difficult for third parties to verify findings, undermining the credibility of the assessment.

### 2.4 Synthesis and Comparison Complexity
Aggregating data from multiple studies into a coherent comparative analysis is currently a manual spreadsheet-based task. Identifying differences in methodological choices (e.g., allocation rules, characterization models) across different studies requires reading and re-reading the same dense material multiple times to ensure parity.

### 2.5 The Temporal Decay of Information
By the time a manual literature review is published, new studies have often been released that change the baseline. The manual extraction process is too slow to allow for "live" or "dynamic" literature reviews that update as new research is published.

---

## 3. The VERITAS-LCA Solution: Intelligent Automation

![Main Dashboard](img/MainDashboard.png)

The VERITAS-LCA platform addresses these challenges by replacing manual interventions with intelligent, high-fidelity automation. It acts as an "AI Research Associate," performing the heavy lifting of data processing while the human researcher maintains oversight.

### 3.1 Automated Research Orchestration
The platform features an **Agentic Orchestrator** that understands the user's high-level research intent. 
- **Task Routing:** It intelligently routes your requests to the appropriate specialized sub-systems.
- **Workflow State Management:** The orchestrator keeps track of which papers have been searched, which have been read, and which are ready for analysis.
- **Contextual Memory:** It remembers the goals of your current project, helping to filter results that match your specific LCA scope.

### 3.2 Unified Literature Search & Retrieval
VERITAS-LCA integrates with multiple academic search APIs through a unified interface.
- **Search once, find everywhere:** Query multiple databases (OpenAlex, Semantic Scholar, etc.) simultaneously.
- **Context-Aware Filtering:** The AI assists in filtering search results based on their relevance to specific LCA criteria.
- **Keyword Expansion:** Using its internal ontology, the system automatically expands common LCA terms.
- **Automated Metadata Harvesting:** The platform automatically captures and stores bibliographic metadata (authors, year, journal, DOI) for every retrieved study.

### 3.3 High-Fidelity Data Extraction Engine
Once a document is added to a project, the **Extraction Engine** performs a deep analysis of the PDF structure.

```mermaid
graph LR
    PDF[Raw PDF Document] --> P[Structural Parser]
    P --> S[Segmentation Engine]
    S --> T[Table Reconstructor]
    S --> TXT[Text Normalizer]
    T --> B[(Atomic Data Blocks)]
    TXT --> B
    M[Metadata Harvester] --> B
    B --> V[Vector Embedding]
    V --> DB[(Project Knowledge Base)]
    
    style PDF fill:#f9f,stroke:#333,stroke-width:2px
    style DB fill:#00ff00,stroke:#333,stroke-width:2px
```

- **Structural Recognition:** The engine identifies logical document components: headings, paragraphs, tables, figure captions, and metadata blocks.
- **Table Reconstruction:** Complex tables are reconstructed into queryable formats.
- **Precision OCR:** Handles complex fonts and layouts common in technical journals.
- **The Knowledge Base:** Every extracted component is stored as an atomic, addressable "block" in a project-specific knowledge base.

### 3.4 Grounded Q&A: The Verifiability Core
This is the platform's primary interface for data analysis. Users can query their entire project library using natural language.

```mermaid
sequenceDiagram
    participant User
    participant LLM as AI Synthesis Engine
    participant DB as Knowledge Base
    participant V as Verification Module

    User->>LLM: Natural Language Question
    LLM->>DB: Context Retrieval (Semantic Search)
    DB-->>LLM: Top-N Grounding Blocks
    LLM->>LLM: Draft Answer w/ Block IDs
    LLM->>V: Submit for Audit
    V->>DB: Verify Block Content & ID
    V-->>V: Ensure No Hallucinations
    V-->>LLM: Approved / Regenerate
    LLM-->>User: Final Answer with Verified Citations
```

- **Strict Grounding:** The AI synthesizer is strictly constrained. It can *only* answer using the information contained within the retrieved blocks.
- **Hallucination Prevention:** The system uses a "Verification Loop" where the final answer is checked against the source block IDs before being displayed.
- **Deep Provenance (Citations):** Every statement in a synthesized response is followed by a `[BLOCK_ID: uuid]` citation.

---

## 4. Detailed Platform Workflow: From Query to Insight

The platform guides you through a logical progression, transforming a broad research question into a collection of verified data points.

### 4.1 Phase 1: Knowledge Acquisition (Discovery)
You start by defining your scope in the **Literature Search** page. 

![Literature Search](img/LiteratureSearch.png)

1. **Query Definition:** Enter your research topic (e.g., "Life cycle assessment of microalgae biodiesel").
2. **API Dispatch:** The system queries OpenAlex and other providers.
3. **Relevance Scoring:** The platform ranks results based on their focus on core LCA methodology.
4. **Selection:** You choose which papers to ingest for deeper analysis.

### 4.2 Phase 2: Building the Digital Corpus (Ingestion)
Once documents are uploaded, the **Extraction Engine** goes to work. 

1. **Document Loading:** PDF files are parsed into raw data streams.
2. **Normalization:** Variations in terminology are resolved.
3. **Block Creation:** The text is segmented into logical "blocks" (Paragraphs, Tables, Metadata).
4. **Embedding:** Each block is converted into a vector for high-speed semantic retrieval.
5. **Database Storage:** The blocks and their metadata are stored in a persistent PostgreSQL database.

### 4.3 Phase 3: Interaction and Synthesization (Analysis)
In the **Study Q&A** section, the researcher interacts with the collected data.

1. **Natural Language Query:** Ask questions about specific parameters.
2. **Retrieve:** The system finds the most relevant blocks across all documents.
3. **Synthesize:** The LLM generates a coherent response based *only* on those blocks.
4. **Verify:** The system ensures the citations match the text.
5. **Inspect:** Click on any citation to see the original document section in high resolution.

---

## 5. Technology Stack: Built for Scientific Rigor

VERITAS-LCA uses a multi-layered stack designed to handle large-scale data processing while maintaining high response speeds and strict research integrity.

```mermaid
graph TD
    UI[Streamlit Frontend] <--> API[FastAPI Orchestrator]
    API <--> DB[(PostgreSQL + pgvector)]
    API <--> LLM[Local LLM Server - Ollama/vLLM]
    API <--> EXT[PDF Extraction Engine]
    API <--> SCH[Academic Search Adapters]
    
    subgraph "Infrastructure Layer"
        OS[Linux/Docker]
        VOL[Data Volumes]
    end
    
    API --- OS
    DB --- VOL
```

### 5.1 Frontend: User Experience and Interaction
- **Streamlit:** Our user interface is built for data-hungry researchers. It provides a clean, reactive environment for complex data exploration.
- **Custom Components:** We use specialized components for PDF visualization and citation-to-text mapping.

### 5.2 Backend: Orchestration and Logic
- **Python (FastAPI):** Enables high-performance asynchronous orchestration.
- **SQLAlchemy:** Manages the relational complex between projects, users, and millions of data blocks.
- **Pydantic:** Ensures strict data validation for every internal API call.

### 5.3 Database: Data Persistence
- **Postgres with pgvector:** Not only stores relational data but also performs high-speed vector searches for semantic block retrieval.

### 5.4 AI Inference: The Synthesis Engine
- **Local LLM Server (Ollama):** We prioritize data sovereignty. By using local inference servers, we ensure that your research intellectual property stays on your machine.
- **Structured Prompts:** We use complex, version-controlled prompt templates to ensure consistent, grounded behavior across different models.

---

## 6. Detailed Methodology: How the AI "Thinks"

One of the unique features of VERITAS-LCA is its transparent methodology. We do not use "off-the-shelf" chat interfaces. Instead, we use a custom-engineered pipeline.

### 6.1 The Retrieval Augmented Generation (RAG) Pipeline
When you ask a question, the platform performs the following sub-steps:
1. **Query Decomposition:** The system breaks your question into retrieval-friendly search terms.
2. **Semantic Retrieval:** It searches the database for the top-N most similar blocks.
3. **Keyword Boost:** It applies a secondary filter to ensure blocks containing critical LCA terms (like "Inventory" or "Allocation") are prioritized.
4. **Context Injection:** The top blocks are formatted into a structured "Grounding Context" for the LLM.
5. **Constraint Enforcement:** The model is given a system prompt that explicitly forbids the use of general knowledge.

### 6.2 Table Interpretation Logic
Extracting data from tables is notoriously difficult for AI. VERITAS-LCA uses a "Hybrid Table Model":
- **Structural Reconstruction:** We preserve the coordinates and relationships of cells.
- **Markdown Serialization:** We convert tables into specialized markdown that LLMs understand better than raw text.
- **Meta-Data Attribution:** Data within tables is linked to surrounding text headings to provide full context.

### 6.3 Handling Ambiguity and Conflict
If two studies provide conflicting data, the platform is designed to report both. Instead of trying to "guess" the correct value, the agent will present the data side-by-side, allowing the researcher to evaluate the differences.

---

## 7. Platform Philosophy: Verifiability Over Efficiency

In the age of "Black Box" AI, VERITAS-LCA takes a different path. Our design philosophy is built on three unbreakable pillars that ensure scientific integrity.

### 7.1 Pillar 1: Truth is in the Text
The AI in our system is a tool for summarization and retrieval. We purposefully exclude the model's internal general knowledge from the analysis. If it's not in the paper, it's not in the answer.

### 7.2 Pillar 2: Every Claim has a Home
We have implemented a "No Citation, No Statement" policy. This ensures that every sentence you read in an answer is a direct reflection of your source material.

### 7.3 Pillar 3: The Human is the Final Authority
The platform provides the extraction and synthesis to save time, but the researcher remains the final judge. We make "checking the facts" easier than it has ever been.

---

## 8. Frequently Asked Questions (FAQ)

### 8.1 Does the platform support all PDF formats?
It is optimized for academic journals. While it can handle most technical PDFs, documents with extremely complex multi-column layouts or handwritten notes may have lower extraction fidelity.

### 8.2 Can I use my own LLM?
Yes. The platform is designed to be model-agnostic. You can configure it to point to any OpenAI-compatible API, including local servers running Ollama or VLLM.

### 8.3 Where is my data stored?
By default, all your data stays on your local machine. The Postgres database and all index files are stored in the project directory, ensuring complete privacy for sensitive or unpublished research.

### 8.4 How does it handle "Hallucinations"?
We use a multi-stage validation process. First, we use strict grounding prompts. Second, we perform a "Citation Match" check where we ensure the AI actually pulled information from the blocks it claims to have used.

---

## 9. Research Use Cases

### 9.1 Comparative Technological Assessments
Perfect for comparing the environmental impact of emerging technologies (e.g., solid-state batteries vs. lithium-ion) where data is scattered across hundreds of recent papers.

### 9.2 Database Enrichment
Use the extraction engine to gather data for your own life cycle inventory (LCI) databases. The platform can extract inventory values (inputs/outputs) and their units with high precision.

### 9.3 Policy and Compliance Research
Rapidly analyze industrial sustainability reports to check for compliance with emerging regulations like the EU's Corporate Sustainability Reporting Directive (CSRD).

---

## 10. Technical Roadmap and Future Directions

The VERITAS-LCA platform is a living project. We are continuously expanding its capabilities:
- **LCA Software Integration:** Export extracted inventory data directly into common LCA tools.
- **Automatic Sensitivity Analysis Extraction:** Identify and extract how authors handled uncertainty.
- **Cross-Study Visualization:** Automatically generate comparative charts.
- **Methodological Harmonization:** Tools to help researchers "equalize" data from different studies.
- **Collaborative Project Hubs:** Enable teams of researchers to work together.

---

## 11. Project History and Vision

VERITAS-LCA was born out of the frustration of researchers who found themselves spending 90% of their time on data collection and only 10% on actual analysis. 

```mermaid
pie title "Traditional Research Effort"
    "Manual Search" : 30
    "PDF Data Extraction" : 50
    "Cross-Study Comparison" : 10
    "Actual Impact Analysis" : 10
```

```mermaid
pie title "VERITAS-LCA Research Effort"
    "Agent-Assisted Discovery" : 10
    "Automated Extraction" : 5
    "Synthesized Analysis" : 25
    "Strategic Decision Making" : 60
```

Our mission is to reverse that ratio. We believe that by democratizing high-fidelity AI tools, we can accelerate the transition to a sustainable global economy by providing the reliable, transparent data that policymakers and engineers need.

---

**© 2026 VERITAS-LCA Project Group. All Rights Reserved.**
**This README serves as the primary non-technical documentation for the VERITAS-LCA platform.**
**For technical setup and installation, please contact to collabrators.**

---
