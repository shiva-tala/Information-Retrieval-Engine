An IR Engine includes the following major components: Text parser, Indexer and Retrieval System. And this has been done in 3 phases. The first phase is to build the first component, the Text parser which will be used by subsequent assignments. Java language as the implementation language.

Designing and implementing an Information Retrieval (IR) Engine's Indexer component is the aim of Phase 2. Together with dictionaries that link terms and documents to distinct IDs, this method generates both a Forward Index and an Inverted Index from a TREC-style document collection.

This phase 3 project uses the Vector Space Model (VSM) to create the query processing and retrieval part of an Information Retrieval (IR) system. The indexing engine developed in Phase 2 project is extended by the system, resulting in: -Forward Index (doc → {term, tf}) -Inverted Index (term → {doc, tf}) -Term/Doc dictionaries (from parser_output.txt) 
In phase 3, project focuses on processing user inquiries from topics.txt. Constructing tf-idf vectors for documents and queries. Computing cosine similarity scores. Ranking documents. Evaluating performance using Precision, Recall, P@5, P@10, MAP, based on main.qrels.
