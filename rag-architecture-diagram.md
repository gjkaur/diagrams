# RAG Systems Architecture Diagram

```mermaid
flowchart TB
    subgraph naiveRAG [Naive RAG]
        direction TB
        NQ[User Query]
        NR[Retrieval Layer]
        NG[Generation Layer]
        NO[Response]
        NQ --> NR
        NR --> NG
        NG --> NO
    end

    subgraph graphRAG [Graph RAG]
        direction TB
        GQ[User Query]
        GE[Entity Extraction]
        GT[Graph Traversal]
        GR[Reasoning Layer]
        GG[Generation Layer]
        GO[Response]
        GQ --> GE
        GE --> GT
        GT --> GR
        GR --> GG
        GG --> GO
    end

    subgraph hybridRAG [Hybrid RAG]
        direction TB
        HQ[User Query]
        HS[Sparse Retrieval]
        HD[Dense Retrieval]
        HF[Fusion Rerank]
        HG[Generation Layer]
        HO[Response]
        HQ --> HS
        HQ --> HD
        HS --> HF
        HD --> HF
        HF --> HG
        HG --> HO
    end

    subgraph contextualRAG [Contextual RAG]
        direction TB
        CQ[User Query]
        CR[Retrieval Layer]
        CE[Context Enrichment]
        CR2[Reasoning Layer]
        CG[Generation Layer]
        CO[Response]
        CQ --> CR
        CR --> CE
        CE --> CR2
        CR2 --> CG
        CG --> CO
    end

    subgraph adaptiveRAG [Adaptive RAG]
        direction TB
        AQ[User Query]
        AR[Query Router]
        AS[Simple Retrieval]
        AC[Complex Multi-Step Retrieval]
        AR2[Reasoning Layer]
        AG[Generation Layer]
        AO[Response]
        AQ --> AR
        AR --> AS
        AR --> AC
        AS --> AR2
        AC --> AR2
        AR2 --> AG
        AG --> AO
    end

    subgraph agenticRAG [Agentic RAG]
        direction TB
        XQ[User Query]
        XO[Agent Orchestrator]
        XT[Tool Layer]
        XR[Reasoning Loop]
        XG[Generation Layer]
        XX[Response]
        XQ --> XO
        XO --> XT
        XT --> XR
        XR --> XO
        XR --> XG
        XG --> XX
    end
```
