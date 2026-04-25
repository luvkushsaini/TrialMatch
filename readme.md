# TrialMatch – Knowledge Graph-Powered Clinical Trial Recommendation Engine

## Overview
TrialMatch leverages **Neo4j knowledge graphs** and **semantic similarity** to match patients with the most relevant clinical trials from unstructured trial records. By combining graph-based reasoning with NLP, it delivers explainable, scalable recommendations that support data-driven clinical decision-making.

## Problem Statement
Identifying the right clinical trial for a patient is a time-intensive, error-prone process when done manually. TrialMatch automates this by structuring trial data into a knowledge graph and surfacing the most relevant matches using similarity metrics — making the process faster, transparent, and auditable.

## Key Features
- **Knowledge Graph Construction** – Builds a structured Neo4j graph from raw, unstructured clinical trial records
- **Explainable Recommendations** – Uses Jaccard & cosine similarity via Neo4j GDS for transparent, interpretable matching
- **Scalable Architecture** – Graph-based design handles growing trial datasets without performance degradation
- **Interactive Visualization** – HTML-based graph explorer for intuitive relationship discovery

## Tech Stack
| Layer | Technology |
|---|---|
| Graph Database | Neo4j |
| Graph Algorithms | Neo4j GDS (Jaccard, Cosine Similarity) |
| NLP & Embeddings | Python, NLP pipeline |
| Data Processing | Pandas, custom preprocessing scripts |
| Visualization | Interactive HTML graph |

## Impact
- Reduces manual trial-matching effort through automated graph traversal
- Improves recommendation transparency with explainable similarity scores
- Scalable to large trial registries (e.g., ClinicalTrials.gov datasets)

## Setup

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run pipeline in sequence
python CreateRelationship.py   # Build graph relationships
python SimilarEntities.py      # Compute entity similarities  
python ingest.py               # Ingest trial data into Neo4j
python model.py                # Generate recommendations
```

## Architecture
Raw Clinical Trial Data
↓
Data Preprocessing
↓
Neo4j Knowledge Graph
↓
GDS Similarity Engine (Jaccard + Cosine)
↓
Ranked Trial Recommendations

## Visualizations

### Knowledge Graph
![Clinical Trials Knowledge Graph](https://github.com/PriyamJChakrabarty/KG-ClinicalTrialRecommendor/blob/master/img/graph.png?raw=true)

### Recommendation Output
![Recommendation Results](https://github.com/PriyamJChakrabarty/KG-ClinicalTrialRecommendor/blob/master/img/results.png?raw=true)

## Future Scope
- Integration with live ClinicalTrials.gov API for real-time data
- Patient profile embeddings for personalized matching
- LLM-powered natural language query interface