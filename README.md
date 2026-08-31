# Turbine Fault Triage Copilot

A RAG + agentic AI reference implementation, in one notebook, for wind farm operations and maintenance.

**Industry:** wind farm O&M. **Scenario:** Aeolus Grid Services, a fictional third-party operator running 240 turbines across three sites, needs to decide — in minutes, not hours — whether a turbine that just tripped on a gearbox bearing alarm can be safely reset to catch the evening price peak.

That decision depends on a fault code register, a service manual section, two technical bulletins scoped by firmware and serial number, a safety SOP, a warranty contract with a ten-day notification clock, an oil lab result, a vibration trend, a crane already committed to a different turbine, a bird-nesting permit restriction, and a grid outage scheduled for next week. The answer is knowable — it's just spread across eleven documents and six systems, and nobody has ten minutes to read them all before the decision is due.

## What's inside

The notebook is **completely self-contained**: every document, every row of data, the retriever, the tools, the agent, and the evaluation suite are defined in the cells themselves. Nothing to download, no file to read from disk, no API key required, and no dependency beyond the Python standard library. Run top to bottom.

**Architecture** (the same shape used across this series of copilot notebooks):

```
                    ┌──────────────────────────────────────────┐
   alarm / request  │              AGENT LOOP                  │
   ────────────────►│  plan → call tool → observe → repeat     │
                    │  system prompt carries the operating      │
                    │  rules and the output contract            │
                    └───────┬──────────────────────┬───────────┘
                            │                      │
              ┌─────────────▼──────────┐  ┌────────▼─────────────────────┐
              │   RAG: unstructured    │  │  TOOLS: structured systems   │
              │   11 docs, 59 chunks   │  │  10 read tools               │
              │   BM25 over sections   │  │  3 write tools (gated)       │
              └─────────────────────────┘  └───────────────────────────────┘
```

- **Retrieval** over 11 documents at a deliberate mix of authority levels — an external manufacturer rulebook, an internal procedure that adds local thresholds, a free-text human notes layer, and a post-incident review that supplies the "why does this deadline matter" context a lookup alone can't give.
- **Structured tools** covering fault codes, crane scheduling, warranty clocks, and vibration trends, with write actions gated separately from read actions.
- **An evaluation suite** to check the agent's answers against the ground truth baked into the scenario.

## Data

100% synthetic. The company, the turbines, the documents, the people, and the records are invented for this exercise — nothing drawn from any real organization's systems or files.

## Requirements

Python standard library plus whatever the notebook installs in its first cell. No external API key, no network access beyond package installation.
