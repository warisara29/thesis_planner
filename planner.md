# 1-Year Master's Degree Project Plan
## Thai Criminal Law AI Assistant using PageIndex + Light Knowledge Graph

---

## Project Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Master's Thesis Project                          │
│                                                                     │
│   Title (English):                                                  │
│   "PageIndex with Lightweight Knowledge Graph for Thai Criminal     │
│    Law Retrieval-Augmented Generation System"                       │
│                                                                     │
│   Title (Thai):                                                     │
│   "ระบบค้นคืนข้อมูลกฎหมายอาญาไทยโดยใช้ PageIndex ร่วมกับ             │
│    Knowledge Graph แบบเบาสำหรับการสร้างคำตอบด้วย AI"                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Table of Contents

1. [Research Questions](#research-questions)
2. [1-Year Timeline Overview](#1-year-timeline-overview)
3. [Phase 1: Literature Review & Research Design](#phase-1-literature-review--research-design-month-1-2)
4. [Phase 2: Data Collection & Preparation](#phase-2-data-collection--preparation-month-3-4)
5. [Phase 3: System Development](#phase-3-system-development-month-5-8)
6. [Phase 4: Evaluation](#phase-4-evaluation-month-9-10)
7. [Phase 5: Thesis Writing](#phase-5-thesis-writing-month-10-12)
8. [Research Contributions](#research-contributions)
9. [Risk Management](#risk-management)
10. [Budget Estimate](#budget-estimate)
11. [Monthly Milestones Summary](#monthly-milestones-summary)

---

## Research Questions

```
RQ1: PageIndex + Light KG มีประสิทธิภาพในการค้นคืนข้อมูลกฎหมายอาญาไทย
     ดีกว่า PageIndex เพียงอย่างเดียวหรือไม่ อย่างไร?

RQ2: ระบบที่พัฒนาขึ้นสามารถตอบคำถามกฎหมายอาญาได้ถูกต้องและ
     อ้างอิงมาตราได้แม่นยำเพียงใด?

RQ3: ผู้ใช้งาน (นักกฎหมาย, นักศึกษา, ประชาชน) มีความพึงพอใจ
     ต่อระบบอย่างไร?
```

---

## 1-Year Timeline Overview

```
     2025                                              2026
     ├─────────────────────────────────────────────────────┤
     
     Month  1   2   3   4   5   6   7   8   9  10  11  12
            │   │   │   │   │   │   │   │   │   │   │   │
            ▼   ▼   ▼   ▼   ▼   ▼   ▼   ▼   ▼   ▼   ▼   ▼
     ┌─────────────┐
     │  Phase 1    │ Literature Review & Research Design
     │  Research   │ 
     └─────────────┘
             ┌─────────────┐
             │  Phase 2    │ Data Collection & Preparation
             │  Data       │
             └─────────────┘
                     ┌─────────────────────┐
                     │  Phase 3            │ System Development
                     │  Development        │
                     └─────────────────────┘
                                     ┌─────────────┐
                                     │  Phase 4    │ Evaluation
                                     │  Evaluation │
                                     └─────────────┘
                                             ┌─────────────────┐
                                             │  Phase 5        │ Thesis Writing
                                             │  Writing        │
                                             └─────────────────┘
                                                         ┌─────┐
                                                         │ P6  │ Defense
                                                         └─────┘
```

---

## Phase 1: Literature Review & Research Design (Month 1-2)

### Month 1: Literature Review

#### Week 1-2: RAG Systems

```
├── Traditional Vector RAG
│   ├── Embedding models (OpenAI, Sentence Transformers)
│   ├── Vector databases (Pinecone, Weaviate, Chroma)
│   └── Chunking strategies
│
├── Advanced RAG Techniques
│   ├── HyDE (Hypothetical Document Embeddings)
│   ├── Self-RAG
│   ├── CRAG (Corrective RAG)
│   └── Graph RAG (Microsoft)
│
└── PageIndex & Reasoning-based RAG
    ├── Original PageIndex paper/blog
    ├── Tree search algorithms
    └── AlphaGo inspiration
```

#### Week 3-4: Legal AI & Knowledge Graphs

```
├── Legal NLP
│   ├── Legal document understanding
│   ├── Thai NLP challenges
│   └── Legal question answering systems
│
├── Knowledge Graphs in Legal Domain
│   ├── Legal ontologies
│   ├── Case law knowledge graphs
│   └── Statute knowledge representation
│
└── Thai Legal AI (if available)
    ├── Related research in Thailand
    └── Existing systems (if any)
```

### Papers to Read (Recommended)

| Category | Papers |
|----------|--------|
| **RAG Foundations** | "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (Lewis et al., 2020) |
| **Advanced RAG** | "Self-RAG: Learning to Retrieve, Generate, and Critique" (Asai et al., 2023) |
| **Graph RAG** | "From Local to Global: A Graph RAG Approach" (Microsoft, 2024) |
| **Legal AI** | "LEGAL-BERT: The Muppets straight out of Law School" |
| **Thai NLP** | WangchanBERTa, Thai legal NLP papers |
| **Knowledge Graphs** | "Knowledge Graphs" (Hogan et al., 2021) |

### Month 2: Research Design

#### Week 5-6: Methodology Design

```
├── System Architecture Design
│   ├── PageIndex component
│   ├── Light KG component
│   └── Integration strategy
│
├── Evaluation Framework
│   ├── Metrics definition
│   ├── Baseline systems
│   └── Test dataset design
│
└── Research Ethics (if required)
    └── IRB approval for user study
```

#### Week 7-8: Proposal Writing & Defense

```
├── Write thesis proposal
├── Prepare presentation
└── Proposal defense
```

### Deliverables - Phase 1

- [ ] Literature review document (15-20 pages)
- [ ] Research proposal
- [ ] System architecture diagram
- [ ] Evaluation plan

---

## Phase 2: Data Collection & Preparation (Month 3-4)

### Month 3: Legal Document Collection

#### Week 9-10: Primary Sources

```
├── ประมวลกฎหมายอาญา (Criminal Code)
│   ├── Source: ราชกิจจานุเบกษา / สำนักงานคณะกรรมการกฤษฎีกา
│   ├── Format: PDF → Structured JSON
│   └── Sections: มาตรา 1-398
│
├── ประมวลกฎหมายวิธีพิจารณาความอาญา (Criminal Procedure Code)
│   └── Sections: มาตรา 1-258
│
└── Related Acts (select 3-5)
    ├── พ.ร.บ. ยาเสพติดให้โทษ (Narcotics Act)
    ├── พ.ร.บ. อาวุธปืน (Firearms Act)
    ├── พ.ร.บ. ว่าด้วยการกระทำความผิดเกี่ยวกับคอมพิวเตอร์ (Computer Crime Act)
    └── พ.ร.บ. ป้องกันและปราบปรามการค้ามนุษย์ (Anti-Trafficking Act)
```

#### Week 11-12: Secondary Sources

```
├── คำพิพากษาศาลฎีกา (Supreme Court Judgments)
│   ├── Source: Court database / Supreme Court website
│   ├── Selection: 200-500 significant judgments
│   └── Focus: Common offenses
│
└── Legal Textbooks (Optional - for validation)
    └── Use for accuracy verification
```

### Month 4: Data Processing & Test Dataset

#### Week 13-14: Document Parsing

```
├── PDF Parser Development
│   ├── Extract text with structure
│   ├── Identify sections (มาตรา)
│   ├── Handle Thai encoding
│   └── Quality validation
│
└── Data Cleaning
    ├── Remove noise
    ├── Normalize formatting
    └── Verify completeness
```

#### Week 15-16: Test Dataset Creation

```
├── Question-Answer Pairs
│   ├── 200-300 Q&A pairs
│   ├── Categories:
│   │   ├── Section lookup (มาตรา X คืออะไร)
│   │   ├── Offense queries (ความผิดฐาน X)
│   │   ├── Penalty inquiries (โทษของ X)
│   │   ├── Multi-hop (complex situations)
│   │   └── Judgment search (หาฎีกา)
│   └── Gold standard answers
│
└── Validation by Legal Expert
    ├── Find law professor/lawyer to review
    └── Ensure correctness of answers
```

### Test Dataset Structure

```json
{
  "id": "TC-001",
  "category": "offense_query",
  "question": "ลักทรัพย์ในเวลากลางคืนมีโทษอย่างไร",
  "gold_answer": {
    "sections": ["334", "335(1)"],
    "penalty": "จำคุกตั้งแต่ 1 ปี ถึง 5 ปี และปรับตั้งแต่ 20,000-100,000 บาท",
    "explanation": "ความผิดฐานลักทรัพย์ตามมาตรา 334 ที่มีเหตุฉกรรจ์..."
  },
  "difficulty": "medium",
  "requires_multi_hop": false
}
```

### Deliverables - Phase 2

- [ ] Parsed legal documents (JSON format)
- [ ] Test dataset (200-300 Q&A pairs)
- [ ] Data documentation
- [ ] Expert validation report

---

## Phase 3: System Development (Month 5-8)

### Month 5: PageIndex Implementation

#### Week 17-18: Core PageIndex

```
├── Tree Builder for Thai Legal Documents
│   ├── Parse document structure
│   ├── Create hierarchical nodes
│   └── Generate summaries (Thai)
│
└── Tree Search Engine
    ├── LLM-based navigation
    ├── Node selection logic
    └── Content retrieval
```

#### Week 19-20: PageIndex Optimization

```
├── Thai Language Handling
│   ├── Thai tokenization
│   ├── Summary generation in Thai
│   └── Query understanding
│
└── Legal-specific Adaptations
    ├── Section numbering patterns
    ├── Cross-reference handling
    └── Amendment tracking
```

### Month 6: Light KG Implementation

#### Week 21-22: KG Schema & Entity Extraction

```
├── Define Legal KG Schema
│   ├── Entity types (Section, Offense, Penalty, etc.)
│   ├── Relation types
│   └── Indexes
│
└── Entity Extraction Pipeline
    ├── Extract from tree summaries
    ├── LLM-based extraction
    └── Validation
```

#### Week 23-24: KG Building & Indexing

```
├── Build Knowledge Graph
│   ├── Populate entities
│   ├── Create relations
│   └── Build indexes
│
└── Integration with PageIndex
    ├── Query routing
    ├── KG-enhanced retrieval
    └── Hybrid search
```

### Month 7: Query Engine & Answer Generation

#### Week 25-26: Query Engine

```
├── Query Classification
│   ├── Intent detection
│   ├── Entity extraction from query
│   └── Query routing logic
│
└── Hybrid Retrieval
    ├── KG lookup
    ├── Tree search with hints
    └── Result fusion
```

#### Week 27-28: Answer Generation

```
├── Response Generation
│   ├── Context assembly
│   ├── LLM prompt engineering
│   └── Citation extraction
│
└── Quality Assurance
    ├── Hallucination prevention
    ├── Citation verification
    └── Thai language quality
```

### Month 8: API & Basic UI

#### Week 29-30: Backend API

```
├── FastAPI / NestJS Backend
│   ├── Query endpoint
│   ├── Citation endpoint
│   └── Admin endpoints
│
└── Caching & Optimization
    ├── Response caching
    ├── Query optimization
    └── Error handling
```

#### Week 31-32: Frontend Interface

```
├── Next.js Chat Interface
│   ├── Chat UI
│   ├── Citation display
│   └── Section viewer
│
└── Basic Features
    ├── Query history
    ├── Feedback collection
    └── Responsive design
```

### System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Frontend (Next.js)                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │  Chat UI     │  │  Citation    │  │  Section     │              │
│  │              │  │  Display     │  │  Viewer      │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
                              │ REST API
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Backend (FastAPI/NestJS)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │  Query       │  │  Answer      │  │  Cache       │              │
│  │  Router      │  │  Generator   │  │  Layer       │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   PageIndex     │ │   Light KG      │ │   LLM API       │
│   Trees         │ │   (JSON/SQLite) │ │   (OpenAI)      │
│   (JSON files)  │ │                 │ │                 │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

### Deliverables - Phase 3

- [ ] Working PageIndex system
- [ ] Light KG with Thai criminal law data
- [ ] Hybrid query engine
- [ ] REST API
- [ ] Basic chat interface
- [ ] Source code documentation

---

## Phase 4: Evaluation (Month 9-10)

### Month 9: Automated Evaluation

#### Week 33-34: Baseline Systems Setup

```
├── Baseline 1: PageIndex Only
│   └── Same system without KG
│
├── Baseline 2: Traditional Vector RAG
│   ├── Use embedding model (e.g., multilingual-e5)
│   ├── Vector store (Chroma/FAISS)
│   └── Standard chunking (512 tokens)
│
└── Baseline 3: Simple Keyword Search
    └── BM25 / Elasticsearch
```

#### Week 35-36: Automated Metrics

```
├── Retrieval Metrics
│   ├── Precision@K
│   ├── Recall@K
│   ├── MRR (Mean Reciprocal Rank)
│   └── NDCG
│
├── Answer Quality Metrics
│   ├── BLEU / ROUGE
│   ├── BERTScore
│   ├── Citation Accuracy
│   └── Factual Correctness (LLM-as-judge)
│
└── Efficiency Metrics
    ├── Response time
    ├── LLM API calls
    └── Cost per query
```

### Evaluation Framework Code

```python
class EvaluationFramework:
    def __init__(self):
        self.systems = {
            "pageindex_only": PageIndexSystem(),
            "pageindex_kg": PageIndexKGSystem(),  # Proposed
            "vector_rag": VectorRAGSystem(),
            "bm25": BM25System()
        }
        self.test_dataset = load_test_dataset()
    
    def evaluate_all(self):
        results = {}
        
        for system_name, system in self.systems.items():
            results[system_name] = {
                "retrieval": self.evaluate_retrieval(system),
                "answer_quality": self.evaluate_answers(system),
                "efficiency": self.evaluate_efficiency(system)
            }
        
        return results
    
    def evaluate_retrieval(self, system):
        metrics = {
            "precision_at_1": [],
            "precision_at_3": [],
            "recall_at_5": [],
            "mrr": [],
            "citation_accuracy": []
        }
        
        for item in self.test_dataset:
            result = system.query(item["question"])
            
            # Calculate metrics
            retrieved_sections = result["citations"]
            gold_sections = item["gold_answer"]["sections"]
            
            metrics["precision_at_1"].append(
                precision_at_k(retrieved_sections, gold_sections, k=1)
            )
            metrics["citation_accuracy"].append(
                calculate_citation_accuracy(retrieved_sections, gold_sections)
            )
            # ... more metrics
        
        return {k: np.mean(v) for k, v in metrics.items()}
```

### Month 10: User Study

#### Week 37-38: User Study Design & Recruitment

```
├── Participant Groups
│   ├── Group A: Legal Professionals (5-10 people)
│   │   └── Lawyers, prosecutors, judges
│   │
│   ├── Group B: Law Students (10-15 people)
│   │   └── 3rd-4th year law students
│   │
│   └── Group C: General Public (10-15 people)
│       └── Citizens interested in law
│
├── Study Design
│   ├── Within-subjects comparison
│   ├── Randomized system order
│   └── Think-aloud protocol
│
└── IRB Approval (if required)
```

#### Week 39-40: Conduct User Study

```
├── Task-based Evaluation
│   ├── Task 1: Find relevant sections
│   ├── Task 2: Analyze case situation
│   ├── Task 3: Find related judgments
│   └── Task 4: Compare penalties
│
├── Questionnaires
│   ├── System Usability Scale (SUS)
│   ├── Trust in AI Scale
│   ├── Task Load Index (NASA-TLX)
│   └── Custom satisfaction survey
│
└── Interviews
    ├── Semi-structured interviews
    └── Collect qualitative feedback
```

### User Study Questionnaire Sample

```
แบบสอบถามความพึงพอใจต่อระบบ AI ช่วยค้นหากฎหมายอาญา
(Satisfaction Survey for Criminal Law AI Assistant)

ส่วนที่ 1: ข้อมูลทั่วไป (General Information)
- อายุ (Age): ___
- อาชีพ (Occupation): ___
- ประสบการณ์ด้านกฎหมาย (Legal Experience): ___

ส่วนที่ 2: ความพึงพอใจต่อระบบ (System Satisfaction) (1-5)
1. ระบบให้คำตอบที่ถูกต้องแม่นยำ (Accuracy)              [ ]
2. ระบบอ้างอิงมาตราได้ถูกต้อง (Citation Accuracy)      [ ]
3. ความเร็วในการตอบคำถาม (Response Speed)             [ ]
4. ความง่ายในการใช้งาน (Ease of Use)                  [ ]
5. ความน่าเชื่อถือของคำตอบ (Trustworthiness)           [ ]
6. ประโยชน์โดยรวมของระบบ (Overall Usefulness)         [ ]

ส่วนที่ 3: คำถามปลายเปิด (Open-ended Questions)
- จุดเด่นของระบบคืออะไร? (What are the system's strengths?)
- ต้องการให้ปรับปรุงอะไรบ้าง? (What improvements would you suggest?)
- จะแนะนำระบบนี้ให้ผู้อื่นหรือไม่? เพราะเหตุใด? (Would you recommend this system? Why?)
```

### Expected Results Table

| Metric | PageIndex Only | PageIndex + KG | Vector RAG | BM25 |
|--------|----------------|----------------|------------|------|
| Precision@1 | 0.75 | **0.88** | 0.65 | 0.55 |
| Citation Accuracy | 0.80 | **0.92** | 0.70 | 0.60 |
| Response Time | 8.5s | **3.2s** | 2.1s | 0.5s |
| LLM Calls/Query | 4.2 | **1.8** | 1.5 | 1.0 |
| User Satisfaction | 3.8 | **4.3** | 3.5 | 2.8 |

### Deliverables - Phase 4

- [ ] Evaluation results report
- [ ] Statistical analysis
- [ ] User study data
- [ ] Comparison charts and tables

---

## Phase 5: Thesis Writing (Month 10-12)

### Month 10-11: Draft Writing

#### Week 39-44: Write Thesis Chapters

```
Chapter 1: Introduction (5-8 pages)
├── Background & Motivation
├── Problem Statement
├── Research Questions
├── Objectives
├── Scope & Limitations
└── Thesis Organization

Chapter 2: Literature Review (20-30 pages)
├── Retrieval-Augmented Generation
│   ├── Traditional RAG
│   ├── Advanced RAG Techniques
│   └── PageIndex & Tree-based RAG
├── Knowledge Graphs in NLP
│   ├── Knowledge Graph Fundamentals
│   └── KG-enhanced RAG
├── Legal AI Systems
│   ├── Legal NLP
│   └── Thai Legal AI
└── Related Work Summary

Chapter 3: Methodology (25-35 pages)
├── System Architecture
├── PageIndex for Thai Legal Documents
│   ├── Document Parsing
│   ├── Tree Construction
│   └── Tree Search Algorithm
├── Light Knowledge Graph
│   ├── Schema Design
│   ├── Entity Extraction
│   └── Relation Extraction
├── Hybrid Query Engine
├── Implementation Details
└── Evaluation Methodology

Chapter 4: Experiments & Results (20-30 pages)
├── Experimental Setup
│   ├── Dataset Description
│   ├── Baseline Systems
│   └── Evaluation Metrics
├── Automated Evaluation Results
│   ├── Retrieval Performance
│   ├── Answer Quality
│   └── Efficiency Analysis
├── User Study Results
│   ├── Quantitative Results
│   └── Qualitative Feedback
└── Discussion

Chapter 5: Conclusion (5-8 pages)
├── Summary of Contributions
├── Answers to Research Questions
├── Limitations
├── Future Work
└── Concluding Remarks

References (100+ citations)

Appendices
├── A: Test Dataset Sample
├── B: User Study Materials
├── C: System Screenshots
└── D: Source Code Highlights
```

### Month 12: Revision & Defense

#### Week 45-46: Revision

```
├── Advisor feedback
├── Language editing
├── Format checking
└── Final proofreading
```

#### Week 47-48: Defense Preparation

```
├── Prepare presentation (30-40 slides)
├── Anticipate questions
├── Practice presentation
└── Final defense
```

### Deliverables - Phase 5

- [ ] Complete thesis document (80-120 pages)
- [ ] Defense presentation
- [ ] Demo video
- [ ] Published source code (GitHub)

---

## Research Contributions

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Research Contributions                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. Novel Hybrid Architecture                                       │
│     └── First to combine PageIndex with Light KG for legal domain  │
│                                                                     │
│  2. Thai Legal AI Resource                                          │
│     ├── Parsed Thai Criminal Code dataset                          │
│     ├── Legal Knowledge Graph schema                               │
│     └── Thai legal Q&A test dataset                                │
│                                                                     │
│  3. Empirical Evaluation                                            │
│     ├── Comprehensive comparison with baselines                    │
│     └── User study with legal professionals                        │
│                                                                     │
│  4. Practical System                                                │
│     └── Working prototype for Thai criminal law assistance         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Risk Management

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| LLM API costs exceed budget | Medium | High | Use GPT-4o-mini for development, cache results |
| Legal expert review unavailable | Medium | Medium | Contact early, have backup experts |
| Thai NLP quality issues | Medium | Medium | Fine-tune prompts, test extensively |
| User recruitment difficulties | Low | Medium | Start recruitment early, provide incentives |
| Time overrun | Medium | High | Buffer time in each phase |

---

## Budget Estimate

| Item | Cost (THB) |
|------|------------|
| OpenAI API (Development) | 15,000 - 25,000 |
| OpenAI API (Evaluation) | 10,000 - 15,000 |
| Cloud hosting (optional) | 5,000 - 10,000 |
| User study incentives | 5,000 - 10,000 |
| Miscellaneous | 5,000 |
| **Total** | **40,000 - 65,000** |

---

## Monthly Milestones Summary

| Month | Phase | Key Deliverables |
|-------|-------|------------------|
| 1 | Literature Review | Reading list completed, notes |
| 2 | Research Design | Proposal, architecture design |
| 3 | Data Collection | Legal documents collected |
| 4 | Data Preparation | Parsed data, test dataset |
| 5 | Development | PageIndex working |
| 6 | Development | Light KG integrated |
| 7 | Development | Query engine complete |
| 8 | Development | API & UI ready |
| 9 | Evaluation | Automated evaluation done |
| 10 | Evaluation + Writing | User study, draft chapters 1-3 |
| 11 | Writing | Draft chapters 4-5 |
| 12 | Revision + Defense | Final thesis, defense |

---

## Technical Stack

| Component | Technology | Reason |
|-----------|------------|--------|
| **Backend** | FastAPI / NestJS | Familiar with NestJS |
| **LLM** | GPT-4o / Claude | Thai language capability |
| **Storage** | PostgreSQL + JSON | Store structured data and trees |
| **Cache** | Redis | Cache frequent responses |
| **Frontend** | Next.js | Familiar technology |
| **Search** | Elasticsearch (optional) | Full-text search for judgments |

---

## Project Structure

```
thai-criminal-law-ai/
│
├── data/
│   ├── raw/
│   │   ├── criminal_code.pdf
│   │   ├── criminal_procedure.pdf
│   │   ├── narcotics_act.pdf
│   │   └── judgments/
│   │
│   ├── processed/
│   │   ├── criminal_code_tree.json
│   │   ├── criminal_procedure_tree.json
│   │   └── knowledge_graph.json
│   │
│   └── indexes/
│       ├── section_index.json
│       ├── offense_index.json
│       └── keyword_index.json
│
├── src/
│   ├── parsers/
│   │   ├── pdf_parser.py
│   │   ├── section_extractor.py
│   │   └── judgment_parser.py
│   │
│   ├── indexing/
│   │   ├── tree_builder.py
│   │   ├── kg_builder.py
│   │   └── summary_generator.py
│   │
│   ├── query/
│   │   ├── query_classifier.py
│   │   ├── kg_retriever.py
│   │   ├── tree_searcher.py
│   │   └── answer_generator.py
│   │
│   └── api/
│       ├── main.py
│       └── routes/
│           ├── query.py
│           └── admin.py
│
├── evaluation/
│   ├── test_dataset.json
│   ├── baselines/
│   │   ├── vector_rag.py
│   │   └── bm25.py
│   ├── metrics.py
│   └── run_evaluation.py
│
├── frontend/
│   └── next-app/
│
├── thesis/
│   ├── chapters/
│   ├── figures/
│   └── references.bib
│
├── tests/
├── notebooks/
├── docker-compose.yml
├── requirements.txt
└── README.md
```

---

## Comparison: PageIndex vs PageIndex + Light KG

### Performance Comparison

| Metric | PageIndex Only | PageIndex + Light KG |
|--------|----------------|----------------------|
| **Setup Time** | 1-2 days | 1-2 weeks |
| **Maintenance** | Low | Medium |
| **Query Speed** | Slower | Faster |
| **Accuracy** | Good | Very Good |
| **Citation Quality** | Good | Very Good |
| **Multi-hop Questions** | Medium | Very Good |
| **Cost per Query** | Higher | Lower |
| **Complexity** | Low | Medium |

### Query Type Performance

| Query Type | PageIndex | PageIndex + KG | Winner |
|------------|-----------|----------------|--------|
| Direct Section Lookup | Good | Excellent | KG |
| Offense-based Query | Good | Excellent | KG |
| Penalty Inquiry | Good | Excellent | KG |
| Multi-hop Reasoning | Medium | Very Good | KG |
| Judgment Search | Medium | Very Good | KG |
| Conceptual Questions | Good | Good | Tie |

---

## Contact & Resources

- **PageIndex Official**: https://vectify.ai
- **PageIndex Documentation**: https://docs.pageindex.ai
- **Thai Legal Resources**: สำนักงานคณะกรรมการกฤษฎีกา (Office of the Council of State)

---

*Document created for Master's Degree Project Planning*
*Last updated: January 2025*

---

## โครงสร้างวิทยานิพนธ์

### บทที่ 1: บทนำ

#### 1.1 ที่มาและความสำคัญของปัญหา

ปัจจุบันเทคโนโลยีปัญญาประดิษฐ์ (Artificial Intelligence: AI) มีการพัฒนาอย่างก้าวกระโดด โดยเฉพาะอย่างยิ่งโมเดลภาษาขนาดใหญ่ (Large Language Model: LLM) เช่น GPT-4 (OpenAI, 2023) และ Claude (Anthropic, 2024) ที่สามารถเข้าใจและสร้างข้อความภาษาธรรมชาติได้อย่างมีประสิทธิภาพ ส่งผลให้เกิดการนำ AI มาประยุกต์ใช้ในหลากหลายสาขา รวมถึงสาขากฎหมาย ซึ่งสอดคล้องกับรายงานของ Stanford Institute for Human-Centered Artificial Intelligence (HAI) ในปี 2024 ที่ระบุว่าการนำ AI มาใช้ในงานด้านกฎหมายเติบโตขึ้นกว่า 40% เมื่อเทียบกับปี 2022 ครอบคลุมทั้งการค้นหาข้อมูลกฎหมาย การวิเคราะห์สัญญา และการให้คำปรึกษาเบื้องต้น

ในประเทศไทย ประมวลกฎหมายอาญาถือเป็นกฎหมายพื้นฐานที่มีความสำคัญอย่างยิ่งต่อระบบยุติธรรม ประกอบด้วยมาตราจำนวน 398 มาตรา ครอบคลุมฐานความผิดและบทลงโทษในหลากหลายประเภท ซึ่งมีความซับซ้อนและเชื่อมโยงระหว่างมาตราต่างๆ เป็นจำนวนมาก จากรายงานสถิติคดีของสำนักงานศาลยุติธรรมในปี 2566 พบว่ามีคดีอาญาเข้าสู่กระบวนการพิจารณามากกว่า 500,000 คดีต่อปี สะท้อนให้เห็นถึงความต้องการในการเข้าถึงข้อมูลกฎหมายอาญาของประชาชนทั่วไป ทนายความ และนักศึกษากฎหมาย อย่างไรก็ตาม การค้นหาข้อมูลกฎหมายอาญาในปัจจุบันยังคงมีข้อจำกัดหลายประการ ไม่ว่าจะเป็นการค้นหาด้วยคำสำคัญ (Keyword Search) ที่ไม่สามารถเข้าใจบริบทของคำถามได้ หรือการใช้ระบบฐานข้อมูลที่ต้องอาศัยความรู้เฉพาะทางในการสืบค้น ทำให้ประชาชนทั่วไปเข้าถึงข้อมูลกฎหมายได้ยาก

เทคนิค Retrieval-Augmented Generation (RAG) เป็นแนวทางที่ได้รับความนิยมอย่างแพร่หลายในการนำ LLM มาใช้ร่วมกับแหล่งข้อมูลอ้างอิง โดย Lewis et al. (2020) ได้นำเสนอแนวคิดนี้เป็นครั้งแรก ซึ่งช่วยลดปัญหาการสร้างข้อมูลเท็จ (Hallucination) ของ LLM ได้อย่างมีประสิทธิภาพ อย่างไรก็ตาม ระบบ RAG แบบดั้งเดิมที่ใช้ Vector Search ยังคงมีข้อจำกัดในการจัดการกับเอกสารที่มีโครงสร้างซับซ้อน เช่น เอกสารกฎหมาย เนื่องจากการแบ่งเอกสารเป็นส่วนย่อย (Chunking) อาจทำให้สูญเสียบริบทและความสัมพันธ์ระหว่างมาตรา ซึ่งสอดคล้องกับงานวิจัยของ Barnett et al. (2024) ที่พบว่าระบบ RAG แบบดั้งเดิมมีความแม่นยำในการตอบคำถามที่ต้องอาศัยข้อมูลจากหลายส่วนของเอกสาร (Multi-hop Questions) เพียง 45-55% เท่านั้น

PageIndex เป็นเทคนิคการค้นคืนข้อมูลแบบใหม่ที่ใช้โครงสร้างต้นไม้ (Tree Structure) ร่วมกับ LLM ในการนำทาง (Navigate) ไปยังข้อมูลที่ต้องการ โดยได้รับแรงบันดาลใจจากอัลกอริทึมการค้นหาแบบต้นไม้ของ AlphaGo (Silver et al., 2016) ซึ่ง PageIndex สามารถจัดการกับเอกสารที่มีโครงสร้างลำดับชั้น (Hierarchical Structure) ได้ดีกว่า Vector Search อย่างไรก็ตาม PageIndex ยังคงมีข้อจำกัดในการจัดการกับคำถามที่ต้องอาศัยความสัมพันธ์ระหว่างเอนทิตี (Entity) ต่างๆ เช่น ความสัมพันธ์ระหว่างฐานความผิดกับบทลงโทษ หรือความเชื่อมโยงระหว่างมาตราที่เกี่ยวข้อง ในขณะที่ Knowledge Graph (KG) เป็นโครงสร้างข้อมูลที่สามารถแสดงความสัมพันธ์ระหว่างเอนทิตีได้อย่างชัดเจน ซึ่ง Microsoft (2024) ได้นำเสนอแนวคิด Graph RAG ที่ผสมผสาน Knowledge Graph เข้ากับระบบ RAG และแสดงให้เห็นว่าสามารถปรับปรุงคุณภาพของคำตอบได้อย่างมีนัยสำคัญ

ด้วยเหตุผลดังกล่าว ผู้วิจัยจึงมีความสนใจในการพัฒนาระบบค้นคืนข้อมูลกฎหมายอาญาไทยโดยใช้ PageIndex ร่วมกับ Knowledge Graph แบบเบา (Light Knowledge Graph) เพื่อผสมผสานจุดเด่นของทั้งสองเทคนิคเข้าด้วยกัน กล่าวคือ ใช้ PageIndex ในการนำทางโครงสร้างเอกสารกฎหมายที่มีลำดับชั้น และใช้ Light Knowledge Graph ในการจัดเก็บและค้นคืนความสัมพันธ์ระหว่างมาตรา ฐานความผิด และบทลงโทษ โดยระบบที่พัฒนาขึ้นจะสามารถตอบคำถามเกี่ยวกับกฎหมายอาญาไทยได้อย่างถูกต้อง พร้อมอ้างอิงมาตราที่เกี่ยวข้อง ซึ่งจะเป็นประโยชน์ต่อนักกฎหมาย นักศึกษากฎหมาย และประชาชนทั่วไปในการเข้าถึงข้อมูลกฎหมายอาญาได้สะดวกและแม่นยำยิ่งขึ้น

#### 1.2 วัตถุประสงค์ของการวิจัย

1.2.1 เพื่อพัฒนาระบบค้นคืนข้อมูลกฎหมายอาญาไทยโดยใช้ PageIndex ร่วมกับ Light Knowledge Graph สำหรับการสร้างคำตอบด้วย AI (Retrieval-Augmented Generation)

1.2.2 เพื่อเปรียบเทียบประสิทธิภาพของระบบที่พัฒนาขึ้นกับระบบ Baseline ได้แก่ PageIndex เพียงอย่างเดียว, Traditional Vector RAG และ BM25 ในด้านความแม่นยำของการค้นคืน คุณภาพของคำตอบ และประสิทธิภาพด้านเวลาและต้นทุน

1.2.3 เพื่อประเมินความพึงพอใจของผู้ใช้งาน ได้แก่ นักกฎหมาย นักศึกษากฎหมาย และประชาชนทั่วไป ที่มีต่อระบบที่พัฒนาขึ้น

#### 1.3 ขอบเขตงานวิจัย

1.3.1 งานวิจัยนี้ใช้ข้อมูลจากประมวลกฎหมายอาญา (มาตรา 1–398), ประมวลกฎหมายวิธีพิจารณาความอาญา (มาตรา 1–258) และพระราชบัญญัติที่เกี่ยวข้อง 3–5 ฉบับ ได้แก่ พ.ร.บ. ยาเสพติดให้โทษ, พ.ร.บ. อาวุธปืน, พ.ร.บ. ว่าด้วยการกระทำความผิดเกี่ยวกับคอมพิวเตอร์ และ พ.ร.บ. ป้องกันและปราบปรามการค้ามนุษย์ โดยอ้างอิงจากแหล่งข้อมูลของสำนักงานคณะกรรมการกฤษฎีกา

1.3.2 งานวิจัยนี้พัฒนาระบบต้นแบบ (Prototype) ในรูปแบบ Web Application ที่ประกอบด้วย Backend API (FastAPI) และ Frontend Interface (Next.js) สำหรับการสนทนาถาม-ตอบเกี่ยวกับกฎหมายอาญาไทย

1.3.3 งานวิจัยนี้ทำการประเมินผลโดยใช้ชุดข้อมูลทดสอบจำนวน 200–300 คู่คำถาม-คำตอบ ที่ผ่านการตรวจสอบความถูกต้องโดยผู้เชี่ยวชาญด้านกฎหมาย ร่วมกับการศึกษาผู้ใช้ (User Study) จำนวน 25–40 คน

1.3.4 ระบบที่พัฒนาขึ้นเป็นเพียงเครื่องมือช่วยค้นหาข้อมูลกฎหมายเบื้องต้นเท่านั้น ไม่สามารถใช้แทนการให้คำปรึกษาทางกฎหมายจากทนายความหรือผู้เชี่ยวชาญได้

#### 1.4 ประโยชน์ที่คาดว่าจะได้รับ

1.4.1 เพื่อที่จะได้ระบบต้นแบบสำหรับค้นหาและตอบคำถามกฎหมายอาญาไทยด้วย AI ที่มีความแม่นยำในการอ้างอิงมาตราและให้คำตอบที่ถูกต้อง

1.4.2 เพื่อที่จะได้องค์ความรู้เกี่ยวกับการประยุกต์ใช้ PageIndex ร่วมกับ Light Knowledge Graph ในโดเมนกฎหมายไทย ซึ่งเป็นสถาปัตยกรรมแบบไฮบริดที่ยังไม่เคยมีงานวิจัยใดนำเสนอมาก่อน

1.4.3 เพื่อที่จะได้ชุดข้อมูลทดสอบ (Test Dataset) และ Knowledge Graph Schema สำหรับกฎหมายอาญาไทย ซึ่งสามารถนำไปใช้เป็นทรัพยากรสำหรับงานวิจัยด้าน Legal AI ในภาษาไทยต่อไปในอนาคต

1.4.4 เพื่อที่จะทำให้ประชาชนทั่วไป นักศึกษากฎหมาย และนักกฎหมาย สามารถเข้าถึงข้อมูลกฎหมายอาญาได้สะดวกและรวดเร็วยิ่งขึ้นผ่านระบบสนทนาอัจฉริยะ

### บทที่ 2: วรรณกรรมและงานวิจัยที่เกี่ยวข้อง

#### 2.1 Retrieval-Augmented Generation (RAG)

##### 2.1.1 แนวคิดพื้นฐานของ RAG

Retrieval-Augmented Generation (RAG) เป็นเทคนิคที่ถูกนำเสนอโดย Lewis et al. (2020) ในงานวิจัยเรื่อง "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" ซึ่งเป็นแนวทางในการแก้ปัญหาข้อจำกัดของโมเดลภาษาขนาดใหญ่ (Large Language Model: LLM) ที่มักสร้างข้อมูลที่ไม่ถูกต้องหรือที่เรียกว่า Hallucination โดยหลักการของ RAG คือการนำข้อมูลจากแหล่งความรู้ภายนอก (External Knowledge Source) มาเสริมให้กับ LLM ในขั้นตอนการสร้างคำตอบ ทำให้คำตอบที่ได้มีความถูกต้องและสามารถตรวจสอบแหล่งอ้างอิงได้ กระบวนการทำงานของ RAG ประกอบด้วย 3 ขั้นตอนหลัก ได้แก่ (1) การรับคำถามจากผู้ใช้ (Query) (2) การค้นคืนเอกสารที่เกี่ยวข้องจากฐานข้อมูล (Retrieval) และ (3) การนำเอกสารที่ค้นคืนได้มาประกอบกับคำถามเพื่อให้ LLM สร้างคำตอบ (Generation) ซึ่งแนวทางนี้ได้รับการยอมรับอย่างกว้างขวางและเป็นพื้นฐานของระบบถาม-ตอบอัจฉริยะในปัจจุบัน

##### 2.1.2 RAG แบบดั้งเดิม (Traditional Vector RAG)

ระบบ RAG แบบดั้งเดิมใช้เทคนิค Vector Search เป็นหลักในขั้นตอนการค้นคืนข้อมูล โดยมีองค์ประกอบสำคัญ 3 ส่วน ได้แก่ (1) Embedding Model ซึ่งทำหน้าที่แปลงข้อความเป็นเวกเตอร์ตัวเลข (Vector Representation) เช่น OpenAI Embeddings (Neelakantan et al., 2022) และ Sentence Transformers (Reimers & Gurevych, 2019) (2) Vector Database ซึ่งเป็นฐานข้อมูลสำหรับจัดเก็บและค้นหาเวกเตอร์ เช่น Pinecone, Weaviate, Chroma และ FAISS (Johnson et al., 2019) และ (3) Chunking Strategy ซึ่งเป็นวิธีการแบ่งเอกสารขนาดใหญ่ให้เป็นส่วนย่อยที่เหมาะสมสำหรับการ Embedding อย่างไรก็ตาม ระบบ RAG แบบดั้งเดิมมีข้อจำกัดสำคัญหลายประการ ได้แก่ การสูญเสียบริบทจากการแบ่งเอกสาร (Context Loss) ความไม่แม่นยำในการค้นคืนเมื่อคำถามมีความซับซ้อน และไม่สามารถจัดการกับความสัมพันธ์ระหว่างส่วนต่างๆ ของเอกสารได้ดี

##### 2.1.3 เทคนิค RAG ขั้นสูง (Advanced RAG Techniques)

เพื่อแก้ไขข้อจำกัดของ RAG แบบดั้งเดิม นักวิจัยได้พัฒนาเทคนิค RAG ขั้นสูงหลายแนวทาง ได้แก่ HyDE (Hypothetical Document Embeddings) ที่นำเสนอโดย Gao et al. (2023) ซึ่งใช้ LLM สร้างเอกสารสมมติจากคำถามก่อนนำไปค้นหา เพื่อให้ได้เวกเตอร์ที่ใกล้เคียงกับเอกสารจริงมากขึ้น Self-RAG ที่นำเสนอโดย Asai et al. (2023) ซึ่งให้ LLM ประเมินตนเองว่าต้องการค้นคืนข้อมูลเพิ่มเติมหรือไม่ และตรวจสอบคุณภาพของคำตอบที่สร้างขึ้น CRAG (Corrective RAG) ที่นำเสนอโดย Yan et al. (2024) ซึ่งเพิ่มขั้นตอนการตรวจสอบและแก้ไขเอกสารที่ค้นคืนได้ก่อนนำไปสร้างคำตอบ นอกจากนี้ยังมีเทคนิค Agentic RAG ที่ใช้ AI Agent ในการวางแผนและดำเนินการค้นคืนข้อมูลแบบหลายขั้นตอน (Multi-step Retrieval) ซึ่งเทคนิคเหล่านี้ล้วนมุ่งเน้นการปรับปรุงคุณภาพของการค้นคืนและการสร้างคำตอบให้ดียิ่งขึ้น

#### 2.2 PageIndex และการค้นคืนข้อมูลแบบ Tree-based

##### 2.2.1 แนวคิดของ PageIndex

PageIndex เป็นเทคนิคการค้นคืนข้อมูลที่พัฒนาโดย Vectify AI ซึ่งใช้แนวทางที่แตกต่างจาก Vector Search โดยสิ้นเชิง แทนที่จะแปลงเอกสารเป็นเวกเตอร์และค้นหาด้วยความคล้ายคลึง (Similarity Search) PageIndex จะสร้างโครงสร้างต้นไม้ (Tree Structure) จากเอกสาร โดยแต่ละโหนด (Node) ของต้นไม้จะมีข้อมูลสรุป (Summary) ของเนื้อหาในส่วนย่อยที่อยู่ภายใต้โหนดนั้น จากนั้นเมื่อได้รับคำถามจากผู้ใช้ ระบบจะใช้ LLM ในการนำทาง (Navigate) จากโหนดรากของต้นไม้ลงไปยังโหนดใบ (Leaf Node) ที่มีข้อมูลที่ตรงกับคำถามมากที่สุด ซึ่งกระบวนการนี้คล้ายกับการที่มนุษย์เปิดสารบัญของหนังสือเพื่อค้นหาหัวข้อที่ต้องการ แล้วจึงเปิดไปยังหน้าที่เกี่ยวข้อง

##### 2.2.2 อัลกอริทึมการค้นหาแบบต้นไม้

อัลกอริทึมการค้นหาของ PageIndex ได้รับแรงบันดาลใจจาก Monte Carlo Tree Search (MCTS) ที่ใช้ใน AlphaGo (Silver et al., 2016) ซึ่งเป็นระบบ AI ที่สามารถเอาชนะแชมป์โลกหมากล้อม (Go) ได้ โดย MCTS เป็นอัลกอริทึมที่ใช้การสำรวจ (Exploration) และการใช้ประโยชน์ (Exploitation) อย่างสมดุลในการค้นหาเส้นทางที่ดีที่สุดในโครงสร้างต้นไม้ เมื่อนำมาประยุกต์ใช้กับ PageIndex อัลกอริทึมจะทำงานดังนี้ (1) เริ่มต้นที่โหนดราก (Root Node) ซึ่งมีข้อมูลสรุปของเอกสารทั้งหมด (2) LLM ประเมินโหนดลูก (Child Nodes) แต่ละโหนดว่ามีความเกี่ยวข้องกับคำถามมากน้อยเพียงใด (3) เลือกโหนดที่เกี่ยวข้องมากที่สุดและลงลึกไปยังระดับถัดไป (4) ทำซ้ำจนถึงโหนดใบที่มีเนื้อหาจริง ข้อดีของแนวทางนี้คือสามารถค้นหาข้อมูลในเอกสารขนาดใหญ่ได้อย่างมีประสิทธิภาพ โดยไม่ต้องสแกนทุกส่วนของเอกสาร

##### 2.2.3 ข้อดีและข้อจำกัดของ PageIndex

PageIndex มีข้อดีหลายประการเมื่อเปรียบเทียบกับ Vector Search ได้แก่ (1) รักษาโครงสร้างลำดับชั้นของเอกสารได้ ซึ่งเหมาะสมอย่างยิ่งกับเอกสารกฎหมายที่มีการจัดหมวดหมู่เป็นภาค หมวด และมาตรา (2) ไม่มีปัญหาเรื่องการสูญเสียบริบทจากการแบ่งเอกสาร (3) สามารถอธิบายเส้นทางการค้นหา (Reasoning Path) ได้ อย่างไรก็ตาม PageIndex ยังมีข้อจำกัด ได้แก่ (1) ต้องเรียกใช้ LLM หลายครั้งในการนำทางแต่ละระดับของต้นไม้ ทำให้มีต้นทุนและเวลาที่สูงกว่า (2) ไม่สามารถจัดการกับความสัมพันธ์ข้ามสาขา (Cross-branch Relationships) ได้ดี เช่น กรณีที่มาตราหนึ่งอ้างถึงมาตราอื่นในหมวดที่ต่างกัน (3) ไม่มีข้อมูลเชิงความสัมพันธ์ (Relational Information) ระหว่างเอนทิตี

#### 2.3 Knowledge Graph (KG)

##### 2.3.1 แนวคิดพื้นฐานของ Knowledge Graph

Knowledge Graph (KG) เป็นโครงสร้างข้อมูลที่ใช้แสดงความสัมพันธ์ระหว่างเอนทิตี (Entity) ในรูปแบบกราฟ โดย Hogan et al. (2021) ได้ให้คำนิยามของ Knowledge Graph ว่าเป็นกราฟที่ประกอบด้วยโหนด (Node) ซึ่งแทนเอนทิตี และเส้นเชื่อม (Edge) ซึ่งแทนความสัมพันธ์ (Relation) ระหว่างเอนทิตี โดยข้อมูลถูกจัดเก็บในรูปแบบ Triple คือ (Subject, Predicate, Object) เช่น (มาตรา 334, กำหนดความผิดฐาน, ลักทรัพย์) หรือ (ลักทรัพย์, มีโทษ, จำคุกไม่เกิน 3 ปี) Knowledge Graph ถูกนำมาใช้อย่างแพร่หลายในหลายสาขา ตัวอย่างที่สำคัญ ได้แก่ Google Knowledge Graph ที่ใช้เสริมผลการค้นหาของ Google Search, Wikidata ที่เป็นฐานความรู้เปิดขนาดใหญ่ และ ConceptNet ที่เป็น Knowledge Graph สำหรับ Commonsense Knowledge

##### 2.3.2 Graph RAG

Microsoft (2024) ได้นำเสนอแนวคิด Graph RAG ในงานวิจัยเรื่อง "From Local to Global: A Graph RAG Approach to Query-Focused Summarization" ซึ่งเป็นการผสมผสาน Knowledge Graph เข้ากับระบบ RAG เพื่อปรับปรุงคุณภาพของการค้นคืนและการสร้างคำตอบ Graph RAG ทำงานโดยการสร้าง Knowledge Graph จากเอกสารทั้งหมดก่อน จากนั้นใช้อัลกอริทึม Community Detection เพื่อจัดกลุ่มเอนทิตีที่เกี่ยวข้องกัน และสร้างสรุป (Summary) สำหรับแต่ละกลุ่ม เมื่อได้รับคำถาม ระบบจะค้นหาทั้งในระดับ Local (เอนทิตีและความสัมพันธ์ที่เกี่ยวข้องโดยตรง) และระดับ Global (สรุปของกลุ่มเอนทิตี) ผลการทดลองแสดงให้เห็นว่า Graph RAG สามารถตอบคำถามที่ต้องการข้อมูลภาพรวม (Global Questions) ได้ดีกว่า RAG แบบดั้งเดิมอย่างมีนัยสำคัญ อย่างไรก็ตาม Graph RAG มีข้อจำกัดคือต้องใช้ทรัพยากรในการสร้าง Knowledge Graph จำนวนมาก และมีความซับซ้อนในการดูแลรักษา

##### 2.3.3 Light Knowledge Graph

Light Knowledge Graph เป็นแนวทางการสร้าง Knowledge Graph แบบเรียบง่ายที่มุ่งเน้นความเป็นไปได้ในทางปฏิบัติ (Practicality) โดยลดความซับซ้อนของ Schema และใช้รูปแบบการจัดเก็บที่เรียบง่าย เช่น JSON หรือ SQLite แทนการใช้ระบบฐานข้อมูลกราฟขนาดใหญ่ เช่น Neo4j แนวทางนี้เหมาะสมสำหรับโดเมนเฉพาะทางที่มีขอบเขตของเอนทิตีและความสัมพันธ์ที่ชัดเจน เช่น โดเมนกฎหมาย ซึ่งเอนทิตีหลัก ได้แก่ มาตรา (Section) ฐานความผิด (Offense) บทลงโทษ (Penalty) และเงื่อนไข (Condition) ข้อดีของ Light Knowledge Graph คือ (1) ใช้เวลาในการสร้างและดูแลรักษาน้อยกว่า (2) สามารถค้นหาได้รวดเร็วเนื่องจากขนาดเล็ก (3) เข้าใจและแก้ไขได้ง่าย ซึ่งเหมาะสมกับงานวิจัยที่ต้องการพิสูจน์แนวคิด (Proof of Concept)

#### 2.4 ระบบ AI ด้านกฎหมาย (Legal AI)

##### 2.4.1 Legal NLP

การประมวลผลภาษาธรรมชาติด้านกฎหมาย (Legal Natural Language Processing: Legal NLP) เป็นสาขาย่อยของ NLP ที่มุ่งเน้นการพัฒนาเทคนิคสำหรับการวิเคราะห์และทำความเข้าใจเอกสารกฎหมาย ซึ่งมีความท้าทายเฉพาะตัวหลายประการ ได้แก่ ภาษากฎหมายมีความเป็นทางการสูงและใช้ศัพท์เฉพาะทาง ประโยคมักมีความยาวและซับซ้อน และมีการอ้างอิงข้ามเอกสารเป็นจำนวนมาก งานวิจัยที่สำคัญในสาขานี้ ได้แก่ LEGAL-BERT (Chalkidis et al., 2020) ซึ่งเป็นโมเดลภาษาที่ถูก Pre-train ด้วยเอกสารกฎหมายโดยเฉพาะ ทำให้มีความเข้าใจภาษากฎหมายได้ดีกว่าโมเดลทั่วไป นอกจากนี้ยังมีงานวิจัยด้าน Legal Question Answering (Zhong et al., 2020) ที่พัฒนาระบบตอบคำถามกฎหมายอัตโนมัติ และ Legal Document Summarization (Shukla et al., 2022) ที่พัฒนาระบบสรุปเอกสารกฎหมาย

##### 2.4.2 Knowledge Graph ในโดเมนกฎหมาย

การนำ Knowledge Graph มาประยุกต์ใช้ในโดเมนกฎหมายได้รับความสนใจเพิ่มขึ้นในช่วงหลายปีที่ผ่านมา โดยมีงานวิจัยที่สำคัญหลายชิ้น ได้แก่ Legal Ontology ที่พัฒนาโครงสร้างความรู้สำหรับกฎหมาย เช่น LKIF (Legal Knowledge Interchange Format) ที่นำเสนอโดย Hoekstra et al. (2007) ซึ่งกำหนดโครงสร้างมาตรฐานสำหรับการแลกเปลี่ยนความรู้ทางกฎหมาย และ Case Law Knowledge Graph ที่สร้างกราฟความรู้จากคำพิพากษา เพื่อให้สามารถค้นหาคดีที่เกี่ยวข้องและวิเคราะห์แนวทางการตัดสินได้ นอกจากนี้ยังมีงานวิจัยด้าน Statute Knowledge Representation ที่มุ่งเน้นการแสดงความรู้จากตัวบทกฎหมายในรูปแบบ Knowledge Graph ซึ่งสามารถจับความสัมพันธ์ระหว่างมาตรา เงื่อนไข และผลทางกฎหมายได้อย่างชัดเจน

##### 2.4.3 Thai NLP และความท้าทาย

การประมวลผลภาษาธรรมชาติภาษาไทย (Thai NLP) มีความท้าทายเฉพาะตัวที่แตกต่างจากภาษาอังกฤษ ได้แก่ (1) การตัดคำ (Word Segmentation) เนื่องจากภาษาไทยไม่มีช่องว่างระหว่างคำ (2) ความกำกวมของคำ (Ambiguity) ที่คำเดียวอาจมีหลายความหมายขึ้นอยู่กับบริบท (3) ทรัพยากร NLP ที่มีจำกัดเมื่อเทียบกับภาษาอังกฤษ งานวิจัยที่สำคัญด้าน Thai NLP ได้แก่ WangchanBERTa (Lowphansirikul et al., 2021) ซึ่งเป็นโมเดลภาษาไทยที่ถูก Pre-train ด้วยข้อมูลภาษาไทยขนาดใหญ่ และ PyThaiNLP ซึ่งเป็นไลบรารีสำหรับการประมวลผลภาษาไทย สำหรับ Thai NLP ในโดเมนกฎหมาย ยังมีงานวิจัยค่อนข้างจำกัด โดยส่วนใหญ่เน้นไปที่การจำแนกประเภทเอกสารกฎหมาย (Legal Document Classification) และการสกัดข้อมูลจากคำพิพากษา (Judgment Information Extraction)

##### 2.4.4 งานวิจัย Thai Legal AI ที่เกี่ยวข้อง

งานวิจัยด้าน Legal AI ในประเทศไทยยังมีจำนวนจำกัดเมื่อเทียบกับต่างประเทศ อย่างไรก็ตามมีงานวิจัยที่เกี่ยวข้องหลายชิ้น ได้แก่ ระบบค้นหากฎหมายภาษาไทยที่ใช้ Keyword Search และ Full-text Search ซึ่งเป็นแนวทางดั้งเดิมที่ยังคงถูกใช้งานอยู่ในปัจจุบัน ระบบจำแนกประเภทคำพิพากษาศาลฎีกาที่ใช้เทคนิค Machine Learning และงานวิจัยด้านการสกัดข้อมูลจากเอกสารกฎหมายไทย อย่างไรก็ตาม ยังไม่มีงานวิจัยใดที่นำเสนอระบบถาม-ตอบกฎหมายอาญาไทยที่ใช้เทคนิค RAG ร่วมกับ Knowledge Graph หรือ PageIndex ซึ่งเป็นช่องว่างที่งานวิจัยนี้มุ่งเติมเต็ม

#### 2.5 สรุปและช่องว่างของงานวิจัย (Research Gap)

จากการทบทวนวรรณกรรมและงานวิจัยที่เกี่ยวข้อง สามารถสรุปช่องว่างของงานวิจัยได้ดังนี้ (1) ระบบ RAG แบบดั้งเดิมที่ใช้ Vector Search มีข้อจำกัดในการจัดการกับเอกสารกฎหมายที่มีโครงสร้างซับซ้อน (2) PageIndex สามารถรักษาโครงสร้างของเอกสารได้ดี แต่ขาดความสามารถในการจัดการความสัมพันธ์ระหว่างเอนทิตี (3) Knowledge Graph สามารถจัดเก็บความสัมพันธ์ได้ดี แต่ยังไม่มีการนำมาผสมผสานกับ PageIndex สำหรับโดเมนกฎหมาย (4) งานวิจัยด้าน Thai Legal AI ยังมีจำนวนจำกัด โดยเฉพาะระบบถาม-ตอบที่ใช้ RAG

ดังนั้นงานวิจัยนี้จึงนำเสนอสถาปัตยกรรมแบบไฮบริดที่ผสมผสาน PageIndex เข้ากับ Light Knowledge Graph เพื่อใช้ประโยชน์จากจุดเด่นของทั้งสองเทคนิค โดย PageIndex จะรับผิดชอบการค้นคืนข้อมูลจากเอกสารที่มีโครงสร้างลำดับชั้น และ Light Knowledge Graph จะรับผิดชอบการจัดเก็บและค้นคืนความสัมพันธ์ระหว่างเอนทิตีทางกฎหมาย ซึ่งเป็นแนวทางที่ยังไม่เคยมีงานวิจัยใดนำเสนอมาก่อน

| งานวิจัย | เทคนิค | โดเมน | ภาษา | KG | PageIndex |
|----------|--------|-------|------|-----|-----------|
| Lewis et al. (2020) | RAG | ทั่วไป | อังกฤษ | ✗ | ✗ |
| Asai et al. (2023) | Self-RAG | ทั่วไป | อังกฤษ | ✗ | ✗ |
| Microsoft (2024) | Graph RAG | ทั่วไป | อังกฤษ | ✓ | ✗ |
| Chalkidis et al. (2020) | LEGAL-BERT | กฎหมาย | อังกฤษ | ✗ | ✗ |
| Vectify AI | PageIndex | ทั่วไป | อังกฤษ | ✗ | ✓ |
| **งานวิจัยนี้** | **PageIndex + Light KG** | **กฎหมายอาญา** | **ไทย** | **✓** | **✓** |