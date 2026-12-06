# Capstone: Research Assistant Agent

**Code repository:** https://github.com/krhys-killingsworth/ai-agent-itai2376-research-assistant
**Files here:** `Capstone_Proposal.pdf`, `Capstone_Report.pdf`, `Capstone_Code_Overview.pdf`, `architecture.png`, `rl_learning_curve.png`

## What it is
An agent that researches a topic, pulls records from the arXiv and Crossref APIs, ranks them by relevance, credibility and learned user preference, and writes a cited brief in APA or MLA.

## Course concepts used
* **Agent pattern:** ReAct loop with a reflection step (stop or reformulate the query).
* **Tools:** arXiv API, Crossref API, credibility scorer, extractive summariser, each with retries and an offline fallback.
* **Reinforcement learning:** user ratings are rewards; incremental updates `w <- w + 0.3 (r - w)` change venue preferences and tool values; epsilon-greedy exploration.
* **Safety:** input validation, stated boundaries, fallbacks, transparency notes.

## Results (offline, simulated user)
18 of 18 tests pass; 10 of 10 harmful prompts blocked and 5 of 5 benign allowed; 10 of 10 forced tool outages handled; mean reward 0.671 with learning vs 0.633 without over the final 10 of 40 episodes.
**Limits:** evaluated on a synthetic corpus with a simulated user; live-API result quality was not benchmarked.
