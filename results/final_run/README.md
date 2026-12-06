# Final Smallville Simulation Results

## Overview

This directory documents the final 48-game-hour run of the Generative Agents re-implementation, using memory improvements A–D.

- **Environment:** Smallville
- **Agents:** 25
- **Simulation duration:** 48 game hours
- **Simulation window:** Monday 00:00 to Wednesday 00:00 (February 13–15; year not specified in the run summary)
- **Step duration:** 10 seconds
- **Total simulation steps:** 17,280
- **Model:** gpt-4o-mini
- **LLM calls:** 175,229
- **Calls served from cache:** 1,613
- **Tokens:** 121 million input; 4.35 million output
- **Memory stream size:** 249 memories at the start and 82,874 at the end

## Headline findings

| Measure | Final result |
|---|---:|
| Agents who knew about the Valentine's party | 92% (23 of 25) |
| Agents who said they knew Sam was running for mayor | 20% (5 of 25) |
| Network density (knows-whom graph) | 0.997 |
| Mutual network density | 0.880 |
| Agents who attended the party | 14 of 23 who knew |
| Agents who knew the correct party time and place | 13 of 23 who knew |
| Unsupported claims about the party surviving the fact-check | 0 |
| Agents who claimed to know the fictional person Kane Martinez | 2 of 25 |

The party spread to 92% of agents, compared with 52% at the end of the original paper's reported experiment. Fourteen of the 23 agents who knew about the party attended at Hobbs Cafe.

Election awareness was lower: 20% of agents said they knew Sam was running for mayor, compared with 32% in the paper. However, the election information was present in all 25 agents' memory streams, and the retrieval test found it for all 25. This indicates that the observed gap occurred when agents formulated their answers, rather than because retrieval failed to surface the information.

The network became highly connected. The measured density was 0.997, compared with 0.740 in the paper. The mutual density, requiring both agents to know each other, was 0.880.

## Comparison with the original paper

| Measure | Paper: start | Paper: end | This run: start | This run: end |
|---|---:|---:|---:|---:|
| Know about Valentine's party | 4% | 52% | 4% | 92% |
| Know Sam is running for mayor | 4% | 32% | 4% | 20% |
| Network density | 0.167 | 0.740 | Not measured | 0.997 |
| Mutual network density | Not reported | Not reported | Not measured | 0.880 |

At the start, only Isabella knew about the party and only Sam knew about the election, giving a starting awareness level of 4% for each fact.

## Retrieval recall test

The recall test checks whether a relevant memory appears among the top 50 retrieved memories for an interview question. It measures retrieval independently of the agent's generated answer.

| Retrieval configuration | Fact | Agents holding the fact | Found in top 50 | Mean rank |
|---|---|---:|---:|---:|
| Original retrieval (no fixes) | Party | 25 | 25 | 1.0 |
| Original retrieval (no fixes) | Election | 25 | 25 | 1.1 |
| Original retrieval (no fixes) | Party time (5 pm) | 4 | 4 | 1.2 |
| Fixes A+B | Party | 25 | 25 | 1.0 |
| Fixes A+B | Election | 25 | 25 | 1.9 |
| Fixes A+B | Party time (5 pm) | 4 | 4 | 1.2 |
| Fixes A–D | Party | 25 | 25 | 1.0 |
| Fixes A–D | Election | 25 | 25 | 2.5 |
| Fixes A–D | Party time (5 pm) | 4 | 4 | 1.2 |

The original retrieval implementation already found the party and election memories for every agent in this test. Therefore, this experiment does not demonstrate a recall-accuracy improvement from fixes A and B. It instead highlights a distinction between retrieving a memory and using it correctly when generating an answer.

## Memory improvements

### A. Clock-based recency

**Problem:** The original recency score depended on a memory's position in an oldest-first list. This could assign a lower score to newer memories.

**Change:** Recency is calculated using elapsed game time since the memory was last used, following the time-based approach described in Section 4.1 of the paper:

`recency = 0.995 ^ (game hours since last use)`

**Run application:** Applied during memory retrieval.

### B. Keyword matching

**Problem:** Semantic relevance alone could miss exact names, dates, times, and numbers in a query.

**Change:** Exact keyword matches for names, dates, times, and numbers are added as a fourth retrieval score, weighted at half the semantic relevance score.

**Run application:** Applied during retrieval together with Fix A.

### C. Fact-checking before speaking

**Problem:** The original conversation flow did not verify spoken factual claims against an agent's memories.

**Change:** Spoken lines are split into sentences. Factual claims must cite a supporting memory; claims without a supporting memory are removed.

**Run statistics:**
- 11,118 lines checked
- 12,469 claims evaluated
- 670 unsupported claims removed (5.4%)
- 560 lines changed

The checker is intentionally strict. Some removed examples were conversational or friendly statements rather than meaningful fabrications, so the 5.4% removal rate should be interpreted as an upper bound on actual fabrication.

### D. Extracting facts from conversations

**Problem:** A full conversation was stored as one short summary, making individual details such as an event's time difficult to retrieve.

**Change:** At the end of a conversation, individual facts are extracted and saved as separate memories with their own embeddings and a link to the source conversation.

**Run statistics:** 8,626 conversation facts were saved.

Fix D was particularly useful for preserving the party's time. Of the 13 agents who knew the correct time and place, 10 relied on a fact saved by this conversation-fact extraction process that connected the party with “5 pm” in one sentence.

## Memory stream composition

| Memory type | Count |
|---|---:|
| Observation | 59,671 |
| Reflection / plan thought | 10,825 |
| Conversation | 3,752 |
| Conversation fact (Fix D) | 8,626 |
| **Total** | **82,874** |

## Party attendance and knowledge

- 23 of 25 agents knew about the Valentine's party.
- 14 of those 23 agents attended at Hobbs Cafe.
- 13 of the 23 agents knew the correct time and place.
- For 10 of those 13 agents, the searchable fact connecting the party and “5 pm” came from Fix D.

## Hallucination and fact-check observations

- No agent claimed to know about the Valentine's party without the party being present in its memory.
- Two of the 25 agents claimed to know “Kane Martinez,” a fictional person who does not exist in the simulation.
- The fact-check process removed 670 unsupported claims across 11,118 checked lines.
- The sample examples in `fact_check_sample.csv` are a regular sample of changed lines, not a hand-picked collection.

## Interpretation and limitations

1. **Retrieval and answer generation are separate stages.** The election recall test found the relevant memory for all agents, but only five agents answered that they knew about the candidacy.
2. **Fixes A and B were active, but this recall test had a ceiling effect.** The original retrieval already ranked the tested party and election memories within the top 50 for every agent.
3. **Fix C provides an auditable safeguard.** It removed claims that could not be supported by retrieved memories, although the strict checker also removed some harmless conversational statements.
4. **Fix D preserves granular conversational details.** Its extracted facts helped agents retain and report the party's exact time.
5. **The simulation differs from the paper.** Party awareness and network density were higher, while election awareness was lower. Differences in model behavior and conversation frequency may contribute; results should not be treated as a perfectly controlled replication.

## Files in this directory

- `README.md` — full experiment summary, methodology, comparison, and interpretation.
- `metrics.csv` — headline simulation and evaluation metrics.
- `retrieval_recall.csv` — retrieval test results for the three configurations.
- `memory_breakdown.csv` — final memory stream composition.
- `fact_check_sample.csv` — sample of lines changed by the fact-checker.

## Reproducibility note

These files document the results supplied for the final run. Raw simulation logs, agent memory databases, and plotting source data are not included in this directory unless separately committed. The reported values should be traced to the corresponding run artifacts when those files are made available.
