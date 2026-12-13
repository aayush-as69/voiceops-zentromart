# VoiceOps Documentation

Technical documentation for the VoiceOps — ZentroMart AI Customer Support Assistant.

## Documentation map

The main reference is the project [README](../README.md). Its sections cover the topics below.

| Topic | Where |
|---|---|
| Architecture and request flow | [README: Architecture](../README.md#architecture) |
| Local setup, dataset and environment | [README: Getting started](../README.md#getting-started), [Configuration](../README.md#configuration) |
| Web app and HTTP endpoints | [README: Running the app](../README.md#running-the-app), [HTTP API](../README.md#http-api) |
| Batch audio and Gnani STT/TTS | [README: Batch audio processing](../README.md#batch-audio-processing), [sample_audio/README.md](../sample_audio/README.md) |
| Tests, evaluation and CI | [README: Testing and evaluation](../README.md#testing-and-evaluation) |
| Recorded results | [README: Reference results](../README.md#reference-results), [report.pdf](../report.pdf) |
| Deployment | [README: Deployment](../README.md#deployment) |
| Security and limitations | [README: Security and data handling](../README.md#security-and-data-handling), [Limitations](../README.md#limitations) |
| Demo video | [DEMO_RECORDING_GUIDE.md](DEMO_RECORDING_GUIDE.md) |

## Architecture

```text
Browser / batch audio
        │
        ▼
    FastAPI app
        │
        ├── Text turn ───────────────┐
        │                            ▼
        └── Audio → Gnani STT → Support agent
                                     │
                         ┌───────────┼───────────┐
                         ▼           ▼           ▼
                      Retrieval    Policy      Tools
                         │           │           │
                         └───────────┼───────────┘
                                     ▼
                              LLM generation
                                     │
                         ┌───────────┴───────────┐
                         ▼                       ▼
                    Text reply              Gnani TTS
                                                 │
                                                 ▼
                                           Audio reply
```

The retrieval layer is currently lexical TF-IDF/cosine similarity. It is not a dense neural embedding/vector database implementation. Evaluation numbers must therefore be described as retrieval/evidence metrics for the configured corpus, not as proof of general-world factual accuracy.

## Source-of-truth rule

The repository code, tests and current dataset validator are authoritative. Evaluation figures in documentation must be regenerated after agent, retrieval, prompt, tool or dataset changes.

Credentials, the course dataset and private recordings must never be committed.
