# HrudayAI
HrudayAI## HridayAI – Pretrained SLM and Hybrid RAG Module

Our project includes a medical question-answering and decision-support module using a pretrained Small Language Model and Hybrid Retrieval-Augmented Generation.

The main objective of this module is to provide physicians with relevant medical information and understandable explanations supported by trusted medical literature.

We are not training a language model from scratch. Instead, we plan to use a pretrained Small Language Model and connect it with our own medical knowledge base through RAG.

### 1. Medical Knowledge Collection

First, we collect medical documents from trusted sources such as PubMed, American Heart Association, European Society of Cardiology and PhysioNet.

We focus on cardiology-related topics such as ECG abnormalities, myocardial infarction, arrhythmias, hypertension and cardiovascular risk factors.

### 2. Document Processing

The collected documents are mainly in PDF format. We use Python and PyMuPDF to extract text from these documents.

After extraction, we perform text preprocessing to remove unnecessary formatting and clean the content while preserving important medical terms.

### 3. Text Chunking

After preprocessing, we divide large documents into smaller sections called chunks.

We use a text-splitting method through LlamaIndex. We also maintain a small overlap between consecutive chunks so that important context is not lost.

Each chunk is stored with metadata such as document title, page number and source information.

### 4. Embedding Generation

Next, we convert each text chunk into a numerical vector using an embedding model from Sentence Transformers.

These vectors represent the semantic meaning of the text and allow the system to retrieve information based on meaning rather than only exact keywords.

### 5. Vector Database

We store these vectors along with their original text and metadata in Qdrant.

When a physician asks a question, the question is also converted into a vector. Qdrant compares it with the stored vectors and retrieves semantically similar medical passages.

### 6. Hybrid Retrieval

Our system uses three retrieval approaches.

First, Qdrant performs semantic vector search to find information based on meaning.

Second, OpenSearch performs keyword-based retrieval using the BM25 ranking algorithm. This is useful for exact medical terminology and abbreviations.

Third, Neo4j stores medical concepts and their relationships in the form of a knowledge graph. It helps retrieve related medical entities and their connections.

By combining these approaches, we aim to improve the relevance and coverage of retrieved information.

### 7. Result Fusion and Reranking

The results obtained from different retrieval systems are combined using Reciprocal Rank Fusion.

After combining the results, a reranking method can be applied to prioritize the most relevant passages.

The selected passages are then provided to the language model.

### 8. Pretrained Small Language Model

We use a pretrained Small Language Model to understand the physician's question and generate a natural-language response.

The model receives the question along with relevant medical information retrieved by the Hybrid RAG system.

We use context-based prompting to instruct the model to answer using the supplied information, provide references and clearly mention when sufficient evidence is unavailable.

### 9. Response Verification

Finally, we perform citation and evidence verification.

We check whether the referenced documents and page numbers exist and whether the important generated claims are supported by the retrieved passages.

The final response is displayed to the physician with supporting references.

### 10. Integration

We plan to integrate this module with the other HridayAI components.

The ECG analysis module uses a 1D CNN, and the cardiovascular risk prediction module uses XGBoost.

The backend uses FastAPI to connect the modules, while React provides the physician interface.

Overall, our aim is to develop an evidence-supported clinical decision-support system that helps physicians access relevant medical knowledge and understand the model outputs more effectively. The final clinical decision remains with the physician.