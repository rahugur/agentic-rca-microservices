# Agentic Root Cause Analysis for Microservices

An LLM agent that investigates production incidents like an on-call SRE — using tools to query traces, logs, metrics, and deployment history to identify root causes in a microservice system.

**Stack:** Llama 3.3 70B (via Groq free tier), ReAct-style agent with function calling, Google Colab CPU

**Dataset:** [TrainTicket benchmark](https://zenodo.org/records/7884800) — 10 real anomaly scenarios from a 40+ microservice train booking system, each with Jaeger traces, structured logs, Prometheus metrics, and dependency version change metadata.

---

## Approach

1. **Data Pipeline** — Download TrainTicket dataset, parse Jaeger traces into span trees, extract structured logs and Prometheus metrics, build an investigation database with 6 queryable tool APIs
2. **Agent Framework** — ReAct agent with 6 tools, system prompt engineered to distinguish root cause from symptom
3. **Evaluation** — Score predictions against ground truth, analyze tool usage patterns, compare against heuristic baselines

## Agent Architecture

```
Alert --> LLM Agent (Llama 3.3 70B) --> Tool Calls --> Observe --> Reason --> Verdict
              |                              |
              |  ReAct Loop (3-6 iterations)  |
              |                              |
              +-- get_recent_changes ---------+
              +-- list_traces (errors) -------+
              +-- get_trace (span tree) ------+
              +-- search_logs ----------------+
              +-- get_metrics ----------------+
              +-- get_dependencies -----------+
```

## Results                                                                                                  
                                                                                                              
  | Method | Service Accuracy |                                                                               
  |--------|-----------------|                                                                                
  | **Agent (Llama 3.3 70B)** | **90%** |                                                                     
  | Random baseline | 10% |                                                                                   
  | Most-errors heuristic | 0% |                                                                              
  | Slowest-service heuristic | 0% |                                                                          
                                                                                                              
  - **Overall Accuracy:** 90% (9/10 scenarios correct)                                                        
  - **Avg tool calls per investigation:** 4.1                                                                 
  - **Avg investigation time:** 28s                                                                           
  - **Total cost:** $0.00 (Groq free tier)                                                                    
                                                                                                              
  The agent correctly identifies root cause services even when errors manifest in downstream services (symptom
   vs. cause distinction), and correctly identifies benign version changes that cause no anomaly.             
                                                                                                              
### Error Analysis                                                                                          
  
  The single misclassified scenario (`ts-order-service_mongodb_4.4.15`) is labeled "no anomaly" in the ground 
  truth, but the raw dataset contains 2 error traces out of 86 total (2.3% error rate) and 2 WARN-level log
  entries. The agent followed its evidence correctly — it found a version change correlated with real errors and flagged it. This highlights a ground truth noise issue in the benchmark rather than a reasoning failure.

## Notebooks

| # | Notebook | Runtime | Description |
|---|----------|---------|-------------|
| 1 | `01_TrainTicket_Data_Pipeline.ipynb` | CPU, ~3 min | Download, parse traces/logs/metrics, build investigation DB |
| 2 | `02_TrainTicket_Agent_RCA.ipynb` | CPU, ~5 min | Agent framework, tool definitions, run all scenarios |
| 3 | `03_TrainTicket_Evaluation.ipynb` | CPU, ~1 min | Scoring, tool usage analysis, baseline comparison |

## How to Run

1. Open notebooks in [Google Colab](https://colab.research.google.com/)
2. CPU runtime is sufficient (no GPU needed)
3. Get a free [Groq API key](https://console.groq.com/) and add it to Colab Secrets as `GROQ_API_KEY`
4. Run notebooks in order: 1 → 2 → 3
