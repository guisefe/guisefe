# Guilherme Senis

**Data & AI Engineer · Python, SQL, Azure and Databricks**

I build data pipelines and tools that let people ask questions about business data. My consulting work has included industrial data platforms and public-sector analytics. I also develop software for healthcare teams.

[LinkedIn](https://www.linkedin.com/in/guilhermesenis/) · Bauru, Brazil · Open to remote work

## Three engineering problems I worked on

### [PitchFlow](https://github.com/guisefe/pitchflow) · When does a goal count?

A replay of the 2022 World Cup final initially showed 7–5. The feed included the penalty shootout. Filtering by period preserved penalties during play and restored the 3–3 match score. The pipeline uses Redpanda, Spark Structured Streaming and Delta Lake.

[Silver transformation](https://github.com/guisefe/pitchflow/blob/main/streaming/silver.py) · [Replay design and limits](https://github.com/guisefe/pitchflow/blob/main/docs/PROJECT.md)

### [Banco Ágil](https://github.com/guisefe/banco-agil-agent) · Did the assistant understand the whole request?

I measured intent and extracted fields together. The local interpreter improved from **30 to 43 complete matches across the same 50 synthetic development cases**. Seven paraphrases still failed. This run used local rules only. Performance on unseen requests and live models remains unmeasured.

[Evaluation method and both reports](https://github.com/guisefe/banco-agil-agent/tree/main/evaluation)

### [SELIC pipeline](https://github.com/guisefe/beanalytic-case) · From daily observations to monthly data

An Airflow pipeline turns Brazilian Central Bank data into monthly indicators. The documented 2020–2024 run covers **1,255 observations and 60 monthly aggregates**. Raw data is retained so the transformation can be rerun independently.

[Aggregation](https://github.com/guisefe/beanalytic-case/blob/main/gold/aggregate.py) · [Tests](https://github.com/guisefe/beanalytic-case/blob/main/tests/test_pipeline.py)

## More work

- [Text2SQL Agent](https://github.com/guisefe/text2sql-agent) translates Portuguese questions into single-table queries for a demo ERP. FastAPI validates model proposals before execution.
- [AI Knowledge Platform](https://github.com/guisefe/ai-knowledge-platform) implements authenticated uploads, ownership checks and document versioning in PostgreSQL. Retrieval and cited answers are in development.
