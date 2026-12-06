# ITAI 2376 Deep Learning: Final Exam Portfolio

**Student:** Krhystopher Killingsworth (GitHub: krhys-killingsworth)
**Course:** ITAI 2376 Deep Learning, Houston City College
**Presentation:** [`presentation/`](presentation/) holds the 10-slide deck (`Pf_KrhystopherKillingsworth_ITAI2376.pdf` and `.pptx`).

This repository collects the work I am proudest of from ITAI 2376, organised by assignment, with a short write-up for each.

## Repository map
| Folder | What is inside |
|---|---|
| [`01-A02-hf-vs-openai/`](01-A02-hf-vs-openai/) | A02 tool and framework comparison: Hugging Face Transformers vs the OpenAI API, with a runnable Colab demo notebook and measured results |
| [`02-A03-neural-network-zoo/`](02-A03-neural-network-zoo/) | A03 Neural Network Zoo: my "CNN Dragonfly" slide deck on convolutional neural networks |
| [`03-capstone-ai-agent/`](03-capstone-ai-agent/) | Final capstone: a Research Assistant Agent (ReAct + reflection, two search APIs, feedback learning, safety layer). Proposal, report and code overview; full code lives in its own repository |
| [`resources/`](resources/) | Annotated list of key articles and videos and why they matter |
| [`reflections/`](reflections/) | What I learned across the course |
| [`presentation/`](presentation/) | The portfolio presentation |

## Highlights
* **A02:** on 12 labelled reviews, a 67M-parameter DistilBERT ran locally at about 9 ms per review and scored 92%, while a hosted OpenAI model scored 100% at 1.76 s per review (network included) for $0.000226 in total. Twelve reviews is an illustration, not a benchmark.
* **A03:** weight sharing is the CNN's superpower: 1,728 weights in a 64-filter convolution layer, versus 150,528,000 in a fully connected layer over the same 224x224 colour image.
* **Capstone:** the agent learns which kinds of sources a user prefers from 0 to 1 ratings. Evaluated offline with a simulated user: 18 of 18 tests pass, 10 of 10 harmful prompts blocked, 10 of 10 tool outages handled.

## Capstone code
https://github.com/krhys-killingsworth/ai-agent-itai2376-research-assistant

## Attribution
All charts, diagrams and slides are my own work. Third-party articles, papers and videos are credited in [`resources/key-articles-and-videos.md`](resources/key-articles-and-videos.md) and in the references of each assignment. Capstone demo data is synthetic and must not be cited as real research.
