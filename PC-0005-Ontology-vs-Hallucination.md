# PC-0005: Ontology vs. Hallucination
**Volume I: The Architecture of Forgetting**

## I. Situation: The Hallucination Crisis
LLMs are inherently probabilistic, meaning they prioritize linguistic "smoothness" over factual accuracy. This leads to hallucinations that are indistinguishable from truth to the untrained eye.

## II. Complication: The Failure of Vector Search (RAG)
Simple Retrieval-Augmented Generation (RAG) is often insufficient because it retrieves "similar" text rather than "correct" facts. It lacks the structural constraints required for high-fidelity knowledge management.

## III. Answer: Grounding via Karatina Principles (2019)
Using the principles of **Authority Control** and **Classification** from my Bachelor of Information Science, I implement **Ontology Engineering**. By defining a deterministic schema (PADI), we force the AI to anchor its responses in a verified knowledge graph. We replace "guessing" with "referencing."
