# Learning journey in ITAI 2376

## A02: choosing tools by workload
Comparing Hugging Face and the OpenAI API with real measurements taught me that "best model" is the wrong question. A small fine-tuned model won on speed and cost for a narrow task, a large hosted model won on handling tricky text with no training, and the right choice depends on volume, privacy and how much infrastructure I want to own. I also learned to state a result's limits: 12 reviews illustrate a trade-off but do not prove a winner.

## A03: one skeleton, many species
Turning a CNN into a dragonfly forced me to explain convolution, ReLU, pooling and weight sharing simply enough to draw them. The biggest lesson was that every network is neurons, weights and activations trained by backpropagation, and only the wiring changes. Modern systems mix the species, such as CNN backbones with attention.

## Capstone: building an agent end to end
The capstone joined the course concepts: a ReAct-style loop with reflection, tools with error handling, a reward signal from user feedback, and a safety layer. Evaluating early exposed a flat learning curve, which I fixed by separating objective credibility from learned preference. I also found a safety gap (a "make a keylogger" request slipped through) and closed it with a broader pattern and a test. Because the live APIs could not be benchmarked, I built an offline synthetic corpus and said clearly in the report what that does and does not prove.

## What I would do next
Benchmark the agent on live arXiv and Crossref results, add a model-based safety guard, and learn from richer feedback than a single rating.
