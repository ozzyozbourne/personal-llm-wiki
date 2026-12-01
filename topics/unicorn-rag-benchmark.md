# UniCoRn benchmark for RAG

Grace Byun and coauthors evaluate reranking and context compression together. Reranking changes which retrieved passages come first, and compression reduces what the model has to read. UniCoRn checks whether these steps preserve the evidence needed to answer.

- **Unit:** Isolate compression failures without retrieval.
- **Integration:** Evaluate reranking and compression on a fixed retrieval pool covering 17 datasets, 10 domains, and five languages.
- **System:** Evaluate robustness in search agents that retrieve dynamically.

The authors compare 11 compression methods and train hard and soft compression models. Their metrics track preservation of answer-critical evidence and agreement between reranking and pruning. This complements [CogLoadBench](extraneous-cognitive-load-llms.md): together the notes highlight the value of removing distractions while checking that the answer evidence survives.

- [Paper](https://arxiv.org/abs/2611.35302)
- [Code](https://github.com/byunsj/unicorn)
- [Announcement](https://x.com/gracebyun0411/status/2127505049287033143)
